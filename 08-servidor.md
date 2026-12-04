# Servidor

Atualizado em 03/12/2026

Neste artigo você vai aprender a operar o servidor: acessar, publicar a API, o painel e o assinador, conferir o backup e recuperar o acesso quando as máquinas ficam sem servidor.

## O equipamento

| Item | Valor |
|---|---|
| Sistema | Ubuntu Server 24.04 |
| Hardware | Desktop dedicado (Intel Core i5, 16 GB de RAM, disco rígido) |
| Rede local | IP por DHCP (já mudou várias vezes; não fixe em script) |
| Tailscale | Nó `synconfig`, IP fixo do tailnet `100.109.214.105` |
| Banco | PostgreSQL 16 no host, banco `synconfig_sql` |
| Contêineres | Docker, política `restart: unless-stopped` (sobem sozinhos ao ligar) |

O servidor é provisório. A migração para a AWS da Singular está planejada (Estratégia 4, combinada com a BRy em 23/10/2026).

## Acesso

```
ssh -i ~/.ssh/synconfig_server nc@100.109.214.105
```

O Tailscale SSH pode pedir uma confirmação no navegador na primeira conexão do dia. A chave privada fica só nas máquinas da equipe de T.I.

## Pastas importantes

| Caminho | Conteúdo |
|---|---|
| `/opt/synconfig/app/` | Código da API (copiado para dentro do contêiner na publicação) |
| `/opt/synconfig/cfg/` | Configurações e segredos (montado como `/cfg`): `config.json` (configuração remota), `extra.env` (variáveis extras), `drive.json`, `docnuvem.json`, `segredo.key`, `backup_senha.txt` |
| `/opt/synconfig/files/` | Manifesto `latest.json` e arquivos de `/download` |
| `/home/nc/synconfig-panel/` | Código do painel (repositório git próprio) |
| `/home/nc/synconfig-kms/` | Assinador: `docker-compose.yml`, `cofre/`, `assinador/` |
| `/logs/` (no contêiner) | `requests.log` e `audit.log` |

## Publicar a API

```
./servidor/publicar_api.sh
```

Rodado da máquina de desenvolvimento, na raiz do repositório. A publicação é **blue-green deployment**: o servidor tem dois contêineres possíveis (`synconfig-api` na 8080 e `synconfig-api-b` na 8081) e eles se revezam.

1. Valida a sintaxe dos arquivos Python localmente;
2. Envia `main.py` e os módulos para o servidor;
3. Sobe o contêiner novo na porta livre, com as variáveis de `/opt/synconfig/cfg/extra.env`;
4. Confere se o novo responde. **Se não responder, nada é trocado** e o antigo segue no ar;
5. Move o Funnel (e os caminhos `/apisyn`) para a porta nova e recolhe o antigo.

Medido: 74 requisições durante uma troca, todas com resposta 200.

Depois de publicar, faça commit. O repositório e o servidor precisam ter o mesmo código.

Para trocar a imagem (por exemplo, com pacote Python novo): `SYNCONFIG_IMAGEM=<repo:tag> ./servidor/publicar_api.sh`.

### Variáveis extras

Valores que não podem ficar no código (tokens de terceiros, flags de configuração) ficam em `/opt/synconfig/cfg/extra.env`, no formato `NOME=valor`. Para alterar sem abrir o arquivo à mão:

```
python servidor/definir_variavel_extra.py NOME valor
./servidor/publicar_api.sh
```

| Variável | Para quê |
|---|---|
| `CLICKUP_TOKEN`, `CLICKUP_TOKENS_RT` | ClickUp |
| `AGENDA_APELIDOS` | Pares de e-mail da agenda que não casam por nome |
| `MOVIDESK_MODO`, `MOVIDESK_MINUTOS_MINIMO`, `MOVIDESK_SOLICITANTE_SEM_AGENDA` | Movidesk |
| `SYNC_CONSULTAS`, `SYNC_INDICE_EQUIPAMENTOS` | Flags de configuração do Sync |
| `AGENTE_TOKEN_MODO` | `aprender`, `exigir` ou `desligado` (token por máquina) |
| `CONVERSOR_TOKEN` | Rota de conversão com token na URL |
| `SYNNUVEM_*` | BRy Hub e PSC |

### Configuração remota

`/opt/synconfig/cfg/config.json`, lido pelos agentes em `GET /api/config`. Alterar com `GET` + juntar + `PUT /api/config` (token de administrador), sem apagar as chaves existentes. Chaves principais:

| Chave | Efeito |
|---|---|
| `agente_intervalo_min` | Intervalo do ciclo de conformidade (padrão 30, mínimo 5) |
| `agente_ws` | Liga o WebSocket para todas as máquinas |
| `agente_ws_maquinas` | Lista de máquinas com WebSocket, para testes |
| `comando_intervalo_seg` / `comando_intervalo_lento_seg` | Sondagem sem WebSocket / com WebSocket |

## Publicar o painel

O painel não usa blue-green deployment; a troca causa uma interrupção curta.

```
cd /home/nc/synconfig-panel
docker compose build synconfig-panel
docker compose up -d synconfig-panel
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:3000
```

Antes de construir, valide com `npm run build`. O `Dockerfile` usa `npm ci`, que exige `package.json` e `package-lock.json` idênticos: não gere o lock no Windows.

## Publicar o assinador

```
./servidor/publicar_assinador.sh
```

O script usa `--build` de propósito: a imagem embute `painel.py`, `trabalhador.py` e `iniciar.sh`, e um `docker cp` seguido de `up -d` volta a versão antiga. Nunca apague os volumes `kms_dados` e `kms_config`. Ver [Assinatura](integracoes/assinatura.md).

## Backup do banco

| Rotina | Quando | Resultado |
|---|---|---|
| `~/backup-synconfig.sh` | 07:00 e 18:00 | `.dump` local + cópia cifrada no Google Drive (pasta `BACKUPS BANCO SYNCONFIG`, 14 mais recentes) |
| `~/backup_postgres.sh` | 02:00 | `.sql.gz` local, 7 dias |

A rotina principal:

1. Gera o dump com `pg_dump`;
2. Prova que ele restaura (`pg_restore --list`, mínimo de 5 tabelas). Um `pg_dump` que termina sem erro não garante arquivo inteiro;
3. Cifra com `openssl aes-256-cbc -pbkdf2 -iter 200000` e confere decifrando;
4. Envia ao Drive e confere o tamanho lá.

A senha da cifra fica em `/opt/synconfig/cfg/backup_senha.txt` e **também precisa estar guardada fora do servidor**. Sem ela, a cópia do Drive não serve.

### Restaurar

```
openssl enc -d -aes-256-cbc -pbkdf2 -iter 200000 -in X.enc -out X.dump \
  -pass file:/opt/synconfig/cfg/backup_senha.txt
pg_restore --list X.dump | grep -c "TABLE DATA"
pg_restore -d synconfig_sql --clean --if-exists X.dump
```

Restauração simulada a partir do Drive feita e aprovada em 17/08/2026.

## Quando as máquinas ficam sem servidor

O procedimento completo está no repositório, em `servidor/QUANDO_A_FROTA_FICA_SEM_SERVIDOR.md`. Resumo:

1. **O nó está de pé?** `tailscale status --json --peers=false` precisa mostrar `"BackendState": "Running"` e `"Online": true`. Se não, vá ao passo 4 do procedimento.
2. **Execute o health check do Funnel manualmente:** `bash /home/nc/vigia_funnel.sh` e veja `/home/nc/vigia_funnel.log`. O script diagnostica, repara e confere. É o mesmo script que o cron roda a cada 5 minutos; ele só repara na segunda falha seguida.
3. **Teste de fora, nos dois IPs do Funnel.** Testar pelo nome de dentro do servidor dá 200 falso (o nome resolve pelo tailnet).

   ```
   for ip in 209.177.145.97 209.177.145.192; do
     curl -s -o /dev/null -w "$ip %{http_code}\n" --max-time 20 \
       --resolve synconfig.taildc1e0c.ts.net:443:$ip \
       https://synconfig.taildc1e0c.ts.net/health
   done
   ```

4. Se o nó estiver online e o endereço público não responder, religue a porta do Funnel apontando para a API **ativa** (8080 ou 8081; descubra pelo `docker ps`).

Os agentes guardam o que não conseguiram enviar e tentam de novo. Uma queda de servidor não faz a máquina perder conformidade: as correções são locais.

## Monitoramento do host

| Script | Frequência | O que faz |
|---|---|---|
| `estado_host.sh` | 1 min | Grava o estado do Tailscale, do Funnel e dos contêineres num arquivo que a API lê. Assim o painel mostra o que aconteceu durante uma queda assim que o acesso volta. |
| `caixa-preta.sh` | 1 min | Registra carga, memória e temperatura, para investigar travamentos do servidor |
| `vigia_funnel.sh` | 5 min | Health check do Funnel, com reparo automático |

## Ligar depois de queda de energia

Os contêineres sobem sozinhos. Em disco rígido, o boot completo leva cerca de 5 minutos. Recomendado: na BIOS, ativar "Restore on AC Power Loss" para o servidor ligar sozinho quando a energia voltar.
