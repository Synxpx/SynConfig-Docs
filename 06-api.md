# API do servidor

Atualizado em 03/12/2026

## Visão geral

A API é escrita em Python (FastAPI) e roda com 4 workers (uvicorn) no contêiner `synconfig-api`. O código fica em `servidor/api/main.py`, com módulos separados para Docnuvem (`docnuvem.py`), Movidesk (`movidesk.py`), métricas (`desempenho.py`), tempo real (`realtime.py`), cifra de segredos (`segredo.py`) e nota fiscal (`nota_fiscal.py`).

| Ambiente | URL base |
|---|---|
| Produção | `https://synconfig.taildc1e0c.ts.net` |
| Caminho alternativo | `https://synconfig.taildc1e0c.ts.net:8443/apisyn` |

A documentação gerada automaticamente pelo FastAPI (OpenAPI) fica em `/docs`.

## Autenticação

Toda chamada protegida leva o cabeçalho `x-api-key`. Existem cinco chaves, com alcances diferentes:

| Nível | Variável no servidor | Quem usa | Alcance |
|---|---|---|---|
| Escrita | `API_KEY_WRITE` | SynConfig e agente (vai dentro do executável) | Registrar a própria máquina, enviar estado, buscar e responder comandos, enviar documento para assinatura. **Não lê dados de outras máquinas.** |
| Leitura | `API_KEY_READ` | Painel | Consultar inventário, filas, log |
| Gerenciamento | `API_KEY_MANAGE` | Painel | Ações remotas, apagar máquina, liberar inventário, gerar Controles |
| Administrador | `API_KEY_ADMIN`, `API_KEY_ADMIN2` | Worker de assinatura, scripts de publicação, equipe de T.I. | Tudo, inclusive publicar versão, alterar configuração remota, comando arbitrário e carregar a sessão de Auditor |

Cada nível acima aceita as chaves dos níveis mais altos, com uma exceção deliberada: **a chave de escrita nunca lê dados do painel**. Ela está dentro do `SynConfig.exe`, que é público, e com ela qualquer pessoa leria a frota inteira.

| Resposta | Significado |
|---|---|
| 401 | Chave ausente ou desconhecida |
| 403 | Chave válida, mas sem alcance para a rota |

### Cabeçalhos adicionais

| Cabeçalho | Uso |
|---|---|
| `x-usuario` | Nome de quem opera o painel. Vai para o log administrativo. |
| `x-agente-token` | Token próprio de cada máquina, nas rotas de comando do agente. Ver [Segurança](10-seguranca.md). |
| `x-senha-hash` | SHA-256 da senha de execução, só na desconfiguração. Vai em cabeçalho para não aparecer em log de URL. |

## Exemplo: estado de todas as máquinas

```
curl -H "x-api-key: <TOKEN_LEITURA>" https://synconfig.taildc1e0c.ts.net/api/status
```

Resposta (resumida):

```json
[
  {
    "maquina_id": "1VLC324",
    "hostname": "DESKTOP-ABC1234",
    "agente_versao": "2.0.246",
    "online": true,
    "ultima_atividade": "2026-12-03T11:20:05Z",
    "conforme": true,
    "compliance": { "firewall": "ok", "bitlocker": "On", "auditoria": "ok", "...": "..." },
    "vigia_em": "2026-12-03T11:12:40Z",
    "diagnostico_offline": null
  }
]
```

## Exemplo: enviar uma ação a uma máquina

`POST /api/maquinas/{maquina_id}/comando` (gerenciamento; ações administrativas exigem administrador)

```json
{ "tipo": "forcar_ciclo" }
```

```json
{
  "tipo": "executar_cmd",
  "params": { "comando": "Get-Service SyngularID.Agent", "shell": "powershell", "timeout_seg": 120 }
}
```

| Parâmetro | Obrigatório | Descrição |
|---|---|---|
| `tipo` | Sim | Uma das ações da lista fixa. Ver [Agente](04-agente.md#ações-remotas). |
| `params` | Depende da ação | Parâmetros da ação |

Resposta: `{ "ok": true, "id": 5432, "tipo": "forcar_ciclo", "maquina_id": "1VLC324" }`. O resultado aparece em `GET /api/comandos?maquina_id=...` quando o agente terminar.

## Rotas

Organizadas por assunto. Coluna **Nível**: E = escrita, L = leitura, G = gerenciamento, A = administrador, — = pública. "E/G" aceita a máquina ou o painel.

### Públicas

| Método | Rota | Descrição |
|---|---|---|
| GET | `/health` | Verificação de vida |
| GET | `/latest.json` | Manifesto de versão do SynConfig e do agente |
| GET | `/download/{nome}` | Arquivos de reserva (por exemplo, o módulo da extensão) |

### Máquinas e inventário

| Método | Rota | Nível | Descrição |
|---|---|---|---|
| POST | `/api/registro` | E | Registro da máquina no fim da configuração |
| GET | `/api/maquinas/existentes` | E | A máquina já tem registro? (antes de configurar) |
| POST | `/api/maquinas/juntar-agr` | E | Acrescenta um AGR a uma máquina já registrada |
| GET | `/api/maquinas` | L | Inventário |
| GET | `/api/maquinas/{id}` | L | Detalhe |
| PATCH | `/api/maquinas/{id}` | G | Corrigir dados do registro |
| DELETE | `/api/maquinas/{id}` | G | Apagar. `?desinstalar=true` remove o agente; `?desconfigurar=true` desfaz a configuração (exige `x-senha-hash`). |
| GET | `/api/maquinas/{id}/bitlocker` | L | Chave de recuperação |
| GET | `/api/maquinas/{id}/software` | L | Programas instalados |
| GET | `/api/maquinas/{id}/perifericos` | L | Leitor biométrico e câmera |
| GET/POST | `/api/maquinas/{id}/perifericos/manual` | qualquer / E/G | Modelo e serial digitados do leitor |
| GET | `/api/maquinas/{id}/quedas` | L | Histórico de quedas de comunicação |
| GET | `/api/status` | L | Estado de todas as máquinas |
| DELETE | `/api/status/{maquina_id}` | G | Apaga um estado sem registro correspondente |
| GET | `/api/divergencias` | L | Inventário × agentes, classificado |
| GET | `/api/hardware/trocas` | L | Trocas de peça e formatações detectadas |
| POST | `/api/hardware/trocas/{id}/reconhecer` | G | Marca a troca como vista |
| GET | `/api/export/maquinas.csv` | L | Planilha do inventário (separador `;`, abre no Excel) |
| GET | `/api/relatorio` | L | Resumo por AR e por agente |
| GET | `/api/perifericos/resumo` | L | Totais de leitores e câmeras, homologados ou não |

### Agente

| Método | Rota | Nível | Descrição |
|---|---|---|---|
| WS | `/api/agente/ws?maquina_id=` | E | Canal de aviso de comandos |
| POST | `/api/heartbeat` | E | Estado de conformidade |
| POST | `/api/agente/vigia` | E | Heartbeat do watchdog |
| POST | `/api/agente/token` | E | Emite o token da máquina (uma vez; 409 se já existir) |
| DELETE | `/api/agente/token/{maquina_id}` | G | Apaga o token (agente reinstalado) |
| GET | `/api/agente/tokens/adocao` | L | Quantas máquinas ativas já têm token |
| GET | `/api/agente/comandos/{maquina_id}` | E | Comandos pendentes |
| POST | `/api/agente/comandos/{id}/resultado` | E | Resultado de um comando |
| GET | `/api/vigia/orfas` | L | Máquinas ligadas com o agente sem heartbeat |
| GET | `/api/config` | E | Configuração remota |
| PUT | `/api/config` | A | Altera a configuração remota |

### Comandos e console

| Método | Rota | Nível | Descrição |
|---|---|---|---|
| POST | `/api/maquinas/{maquina_id}/comando` | G/A | Enfileira uma ação |
| GET | `/api/comandos` | L | Histórico de comandos |
| DELETE | `/api/comandos/{id}` | G | Cancela comando ainda não pego |
| POST | `/api/comandos/massa` | G | Mesma ação em várias máquinas (lote) |
| GET | `/api/comandos/lotes` e `/api/comandos/lote/{id}` | L | Lotes e resultado agrupado por saída idêntica |
| POST | `/api/comandos/lote/{id}/continuar` e `/cancelar` | G | Controle do lote |
| POST | `/api/console` | G | Abre console interativo (gera comando `console_sessao`) |
| POST/GET | `/api/console/{sid}/entrada` e `/saida` | G | Teclado e tela do console |

### Configurações

| Método | Rota | Nível | Descrição |
|---|---|---|---|
| POST | `/api/configuracao/inicio` | E | Início de uma configuração |
| POST | `/api/configuracao/{id}/etapas` | E | Tempo de cada etapa |
| POST | `/api/configuracao/{id}/fim` | E | Fim (`codigo` 0 = concluída) |
| GET/POST | `/api/configuracao/{id}/movidesk` | E | Pergunta e resposta do chamado |
| GET | `/api/configuracoes` | L | Configurações recentes (`situacao=falhou`) |
| GET | `/api/configuracoes/tempos` | L | Média e mediana de cada etapa |

### Assinatura e documentos

| Método | Rota | Nível | Descrição |
|---|---|---|---|
| POST | `/api/assinatura/enviar` | E | Envia PDF para a fila |
| GET | `/api/assinatura/fila` | L | Situação do assinador, da fila e da geração de PDF |
| POST | `/api/assinatura/fila/pausar` e `/retomar` | G | Pausa e retoma |
| GET | `/api/assinatura/pendentes` | A | O worker busca o que assinar |
| GET | `/api/assinatura/aguardar` | A | O worker aguarda novos itens (long polling) |
| POST | `/api/assinatura/estado` | A | O worker informa se consegue assinar e até quando |
| POST | `/api/assinatura/{id}/resultado` | A | O worker devolve o PDF assinado |
| GET | `/api/assinatura/{id}/arquivo` | L | Baixa o assinado |
| GET | `/api/assinatura/{id}/arquivo-maquina` | E | A máquina baixa o próprio Controle assinado |
| GET | `/api/assinatura/{id}/docnuvem-maquina` | E | A máquina pergunta se o Controle chegou ao Docnuvem |
| GET | `/api/assinatura/{id}/pasta` | L | Confere se a pasta tem uma única via assinada |
| GET | `/api/assinatura/drive-pendentes` e `/docnuvem-pendentes` | L | Assinados que não chegaram ao destino |
| POST | `/api/assinatura/docnuvem-reenfileirar` | G | Devolve à fila do Docnuvem |
| POST | `/api/assinatura/{id}/drive-dispensar` e `/drive-reativar` | G | Dispensa a pasta do Drive |
| GET | `/api/responsaveis-tecnicos` | L | Responsáveis Técnicos que podem assinar |
| GET | `/api/rt/situacao` | qualquer | Situação da pré-autorização do Responsável Técnico |
| POST | `/api/converter/forms/{rota}` | E | Conversão de PDF (ver [Conversor](integracoes/conversor-pdf.md)) |

### Software e limpeza

| Método | Rota | Nível | Descrição |
|---|---|---|---|
| GET | `/api/software/eventos` | L | Instalações e remoções detectadas, agrupadas por visita |
| POST | `/api/software/gerar-controles` | G | Gera Controles de vários lotes |
| POST | `/api/software/eventos/{id}/descartar` | G | Tira da fila sem documento (atualização automática, engano) |
| POST | `/api/software/lotes/{lote}/documentado` | G | Marca como documentado à mão |
| GET | `/api/limpeza/pendentes` | L | Limpezas sem Controle |
| POST | `/api/limpeza/gerar-controles` | G | Gera os Controles de limpeza |

### Docnuvem e Drive

| Método | Rota | Nível | Descrição |
|---|---|---|---|
| GET/PUT | `/api/docnuvem/pastas` | L / A | Cadastro AR → pasta do Docnuvem |
| GET | `/api/docnuvem/explorar` | A | Navega numa pasta do Docnuvem |
| GET | `/api/docnuvem/evidencias` | L | Fila de evidências |
| POST | `/api/docnuvem/evidencias/publicar` | A | Anexa as pastas da fila |
| POST | `/api/docnuvem/evidencias/reenfileirar` | G | Devolve à fila |
| POST | `/api/docnuvem/evidencias/{id}/desfazer` | A | Desfaz um envio |
| POST | `/api/maquinas/{id}/docnuvem-evidencias` | E | A máquina pede o envio das evidências |
| GET | `/api/maquinas/{id}/evidencias` | L | Lista arquivos do Drive |
| GET | `/api/maquinas/{id}/evidencias/{arquivo}` | L | Baixa ou mostra miniatura |
| GET/POST | `/api/maquinas/{id}/fotos-equipamento` | qualquer / G | Fotos do equipamento |
| POST | `/api/maquinas/{id}/drive-pasta` | G | Cria a pasta no Drive |

### Sync, ClickUp e pendências

| Método | Rota | Nível | Descrição |
|---|---|---|---|
| GET/POST | `/api/ar/sessao` | G / A | Estado e carga da sessão de Auditor |
| POST | `/api/ar/sessao/renovar` | G | Renova agora |
| GET | `/api/ar/estado` | G | Cartão da liberação no painel |
| GET | `/api/ar/equipamentos` | G | Pedidos pendentes ou todos |
| GET | `/api/ar/inventario` | G | Inventário da AR |
| GET | `/api/ar/agrs` e `/api/ar/agr-por-nome` | E/G | Cadastro de AGRs |
| GET | `/api/ar/pendente-desta-maquina` | E/G | Já há pedido desta máquina? |
| GET | `/api/ar/equipamento-liberado` | E/G | O equipamento já está habilitado? |
| POST | `/api/ar/liberar` | E/G | Libera (ver [Sync](integracoes/sync.md)) |
| GET | `/api/clickup/tarefa-do-agr` | E | Tarefa do AGR |
| GET | `/api/clickup/subtarefa-de-configuracao` | E/G | Subtarefa de configuração |
| POST | `/api/clickup/concluir` | E/G | Conclui a subtarefa |
| GET | `/api/pendencias` | G | Máquinas com liberação ou subtarefa pendente |
| GET | `/api/pendencias/maquina/{valor}` | G | Pendências de uma máquina, ao vivo |

### Movidesk e Auditoria de TI

| Método | Rota | Nível | Descrição |
|---|---|---|---|
| GET/POST | `/api/movidesk/credenciais` | L / G | Senhas dos Responsáveis Técnicos (nunca devolve a senha) |
| DELETE | `/api/movidesk/credenciais/{rt}` | G | Remove |
| POST | `/api/movidesk/teste` | A | Abre e fecha um chamado de teste |
| GET | `/api/auditoria/chamado/{numero}` | E | Dados do chamado para a Auditoria Pré-Operacional |
| GET | `/api/auditoria/ars` | L | Lista oficial de ARs |
| GET/POST | `/api/auditoria/ar/{ar}/exe` | L / A | Instalador do agente da PKI de cada AR |
| POST | `/api/auditoria/job` | A | Instala o agente da PKI em várias máquinas |
| GET | `/api/auditoria/job/{id}` | L | Situação por máquina |
| POST | `/api/auditoria/notificar` | G | Avisa o AGR (e-mail ou WhatsApp) da máquina não coletada |

### Log, servidor e tempo real

| Método | Rota | Nível | Descrição |
|---|---|---|---|
| GET | `/api/auditoria` | L | Log administrativo (`usuario`, `acao`, `limit`, `rotina`) |
| GET | `/api/integracoes` | L | Estado das integrações |
| GET | `/api/servidor/desempenho` | L | Consumo atual e projeção |
| GET | `/api/servidor/desempenho/rotas` | L | Rotas mais caras (p50, p95, máximo) |
| GET | `/api/servidor/desempenho/historico?dias=` | L | Resumo diário (até 45 dias) |
| POST | `/api/realtime/token` | L | Token de 5 minutos para o navegador abrir o canal |
| WS | `/api/realtime/ws` | token | Canal de atualizações do painel |
| PUT | `/api/files/{nome}` | A | Publica arquivo (manifesto) |

### Certificado em Nuvem (em implantação)

| Método | Rota | Nível | Descrição |
|---|---|---|---|
| POST | `/api/synnuvem/atributo/iniciar` | G | Cria o Certificado de Atributo do Responsável Técnico e devolve o link do QR Code |
| POST | `/api/synnuvem/atributo/{rt}/token` | G | Emite ou renova o token do Responsável Técnico |
| GET | `/api/synnuvem/atributo` | A | Estado dos Responsáveis Técnicos (CPF mascarado, sem PIN nem token) |
| DELETE | `/api/synnuvem/atributo/{rt}` | G | Remove o Responsável Técnico |
| POST | `/api/synnuvem/assinar-teste` | A | Assina um PDF de teste pelo Hub |
| GET | `/api/synnuvem/callbacks` | A | Últimos retornos do PSC |

## Limites e comportamento

- Requisição de escrita (POST, PUT, DELETE, PATCH) feita pelo painel é gravada no log administrativo, com usuário, IP e parâmetros.
- Toda requisição, inclusive as do agente, é registrada em `/logs/requests.log` com tempo de resposta.
- As rotas de leitura mais usadas têm cache curto (de 20 s a 5 min) no Redis.
