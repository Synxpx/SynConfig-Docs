# Arquitetura

Atualizado em 03/12/2026

Neste artigo você vai ver onde cada parte do sistema roda, como elas se comunicam e quais endereços e portas são usados.

## Desenho geral

```
 Máquina da AR                                Servidor (Ubuntu, Docker)
 ┌───────────────────────────┐                ┌──────────────────────────────────────┐
 │ SynConfig.exe             │  HTTPS         │ Tailscale Funnel                     │
 │  (janela Tauri + motor    │ ─────────────> │  synconfig.taildc1e0c.ts.net         │
 │   .NET embutido)          │                │        │                             │
 │                           │                │        v                             │
 │ Serviço SyngularID.Agent  │  HTTPS + WS    │ API (FastAPI, 4 workers)  ── Redis   │
 │  (C:\Program Files\       │ <────────────> │   │       │       │                  │
 │   SyngularID\Agent)       │                │   │       │       └── Gotenberg      │
 │                           │                │   │       └── Assinador (synconfig-kms)
 │ Watchdog (Agendador)      │  HTTPS         │   └── PostgreSQL 16 (no host)        │
 └───────────────────────────┘                │ Painel (TanStack Start, porta 3000)  │
                                              └──────────────────────────────────────┘
                                                 │  saídas para terceiros:
                                                 │  Sync, Docnuvem, Google Drive,
                                                 │  ClickUp, Movidesk, BRy
```

## Na máquina do AGR

### SynConfig

Um executável único, `SynConfig.exe`, assinado digitalmente.

| Camada | Tecnologia | Papel |
|---|---|---|
| Janela | Tauri 2 (Rust) + WebView2 do Windows | Tela, campos, progresso, avisos. HTML, CSS e JavaScript sem framework. |
| Motor | .NET 8 (`SyngularID.exe`) | Faz o trabalho: contas, políticas, drivers, BitLocker, prints, documentos, registro no servidor. |

O motor vai embutido dentro do `SynConfig.exe` e é extraído para a pasta temporária na execução. O aplicativo exige administrador (manifesto `requireAdministrator`) e pede a senha de execução antes de configurar.

Ao abrir, o SynConfig consulta o manifesto `latest.json`. Se houver versão nova, baixa, confere se o tamanho bate com o declarado no manifesto e se o arquivo é um executável, troca o executável e reabre. O endereço do manifesto pode ser trocado sem recompilar, pelo arquivo `%ProgramFiles%\SyngularID\update_url.txt`, que só administrador consegue gravar.

### Agente

É o mesmo motor .NET, instalado como serviço:

| Item | Valor |
|---|---|
| Executável | `C:\Program Files\SyngularID\Agent\SyngularAgent.exe` |
| Serviço | `SyngularID.Agent`, conta LocalSystem, início automático, reinício automático em falha |
| Log | `C:\Program Files\SyngularID\Agent\log_execucao.txt` |
| Dados locais | `C:\ProgramData\SyngularID\` (`maquina.json`, pré-autorizações, marcas de controle) |
| Token próprio | `C:\Program Files\SyngularID\Agent\agente.token` (acesso só de SYSTEM e Administradores) |

Além do serviço, existe um watchdog: a tarefa agendada `SyngularID Watchdog`. Ela roda a cada 10 minutos, fora do processo do agente, envia um heartbeat ao servidor e reinicia ou reinstala o serviço se ele tiver parado. Com isso o painel consegue separar "máquina desligada" de "agente parado".

## No servidor

| Contêiner | Imagem | Porta | Papel |
|---|---|---|---|
| `synconfig-api` ou `synconfig-api-b` | `synconfig-api-img` | 8080 ou 8081 (rede do host) | API. Os dois nomes se alternam a cada publicação (blue-green deployment). |
| `synconfig-panel` | `synconfig-panel` | 3000 | Painel web. |
| `synconfig-redis` | `redis:7-alpine` | interna | Avisos em tempo real entre os workers da API, cache de consultas, métricas de desempenho. |
| `synconfig-gotenberg` | `gotenberg/gotenberg:8` | 127.0.0.1:3010 | Conversão de DOCX e HTML para PDF. Não é exposto. |
| `synconfig-kms` | `synconfig-kms:4.0.7` | 6080 (local), 6081 | Assinador do Controle de Serviço com o módulo da BRy. |

O PostgreSQL 16 roda direto no host (não em contêiner), banco `synconfig_sql`.

Configurações e segredos ficam fora das imagens, em `/opt/synconfig/cfg/` (montado na API como `/cfg`). Ver [Segurança](10-seguranca.md).

## Endereços públicos

O servidor não tem IP público nem domínio próprio. Ele é publicado pelo **Tailscale Funnel**, que dá um endereço HTTPS fixo com certificado automático. As máquinas dos AGRs acessam pela internet comum; não é preciso instalar Tailscale nelas.

| Endereço | Aponta para | Uso |
|---|---|---|
| `https://synconfig.taildc1e0c.ts.net` | API (8080) | Agentes, SynConfig, manifesto de atualização |
| `https://synconfig.taildc1e0c.ts.net:8443` | Painel (3000) | Painel web |
| `https://synconfig.taildc1e0c.ts.net:8443/apisyn` | API (8080) | Caminho alternativo da API |
| `https://synconfig.taildc1e0c.ts.net:10000` | Assinador (6081) | Tela de pré-autorização dos Responsáveis Técnicos |
| `https://synconfig.taildc1e0c.ts.net:10000/apisyn` | API (8080) | Caminho alternativo da API |

Os executáveis não são baixados do servidor. Eles ficam no GitHub (`Synxpx/synconfig-releases`), que entrega na velocidade da rede da AR. O servidor guarda só o manifesto que diz qual versão vale e de onde baixar. Ver [Publicação de versão](09-publicacao.md).

## Como o agente recebe ordens

O agente não abre porta na máquina. Ele é sempre quem inicia a conexão.

1. O agente mantém uma conexão WebSocket aberta com `wss://synconfig.taildc1e0c.ts.net/api/agente/ws`.
2. Quando alguém pede uma ação no painel, a API grava o comando no banco e manda pelo WebSocket só um aviso: "confira seus comandos".
3. O agente busca os comandos pendentes por HTTP (`GET /api/agente/comandos/{maquina_id}`), executa e devolve o resultado (`POST /api/agente/comandos/{cid}/resultado`).
4. Se o WebSocket cair (proxy da AR, rede instável), o agente continua buscando por sondagem a cada 60 segundos.

O WebSocket leva só o aviso, nunca o comando. Assim o caminho que executa ações é um só, com ou sem WebSocket.

## Ciclos que rodam sozinhos

| Onde | Quando | O quê |
|---|---|---|
| Agente | a cada 30 min | Confere e corrige a conformidade, envia o estado (`POST /api/heartbeat`) |
| Agente | 1 vez por dia | Lista os programas instalados e periféricos |
| Agente | a cada 60 s | Executa a atualização automática de programas de terceiros (ver [Agente](04-agente.md)) |
| Watchdog | a cada 10 min | Heartbeat da máquina; reinicia o serviço do agente |
| API | a cada 5 min | Alertas, limpeza de registros antigos, validação de desinstalações, renovação da sessão do Sync |
| API | contínuo | Fila de assinatura, envio ao Docnuvem e ao Drive, ciclo do Movidesk |
| Host | 07:00 e 18:00 | Backup do banco com cópia cifrada no Google Drive |
| Host | 02:00 | Backup local do banco |
| Host | a cada 5 min | `vigia_funnel.sh`: health check do Funnel, com reconexão automática |

Os laços da API rodam em um worker só por vez. Os quatro workers disputam uma trava do PostgreSQL (`pg_try_advisory_lock`) e só quem pega a trava executa aquela volta.
