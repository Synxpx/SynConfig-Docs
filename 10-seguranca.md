# Segurança

Atualizado em 03/12/2026

Neste artigo você vai ver como o sistema controla quem pode fazer o quê e onde ficam os segredos.

## Princípios

- **Lista fixa de ações.** O painel não envia comando livre às máquinas, exceto pelas ações de administrador (`executar_cmd`, console), que exigem o token mais alto e ficam registradas.
- **Segredo fora do código.** Senhas e tokens de terceiros ficam no servidor, em `/opt/synconfig/cfg/`, nunca no repositório.
- **Cada chave com o menor alcance possível.** A chave que vai dentro do executável não lê dados de outras máquinas e não publica nada.
- **Tudo registrado.** Ações do painel e erros da API vão para o log administrativo, com usuário, IP e parâmetros.

## Chaves de acesso à API

| Chave | Onde existe | Pode |
|---|---|---|
| Escrita | Dentro do `SynConfig.exe` e do agente | Só o que diz respeito à própria máquina |
| Leitura | Servidor do painel | Consultar |
| Gerenciamento | Servidor do painel | Ações remotas da lista fixa, liberar inventário, apagar máquina |
| Administrador (2) | Worker de assinatura, equipe de T.I. | Tudo |

As chaves ficam nas variáveis de ambiente do contêiner da API e nunca são devolvidas por nenhuma rota. O navegador do painel não recebe nenhuma delas: ele fala com o servidor do painel, que fala com a API. Para o canal em tempo real, o navegador recebe um token próprio de 5 minutos (`POST /api/realtime/token`).

## Token por máquina

Como a chave de escrita é a mesma em todas as máquinas, alguém que a extraísse do executável poderia tentar se passar por outra máquina. Para os comandos remotos, cada máquina tem um token próprio:

1. Na primeira vez, o agente pede `POST /api/agente/token` e recebe um token aleatório;
2. O agente guarda em `C:\Program Files\SyngularID\Agent\agente.token`, com acesso só de SYSTEM e Administradores;
3. O servidor guarda só o hash (SHA-256) na tabela `agente_tokens`;
4. Buscar e responder comandos exige o cabeçalho `x-agente-token`.

Modo atual (`AGENTE_TOKEN_MODO`): `exigir` — máquina que tem token só é atendida com ele. Se um agente for reinstalado e perder o token, o painel apaga o registro (`DELETE /api/agente/token/{maquina_id}`) e o agente pede outro.

## Liberação de inventário

A rota de liberação aceita a chave das máquinas, mas só para liberar a própria máquina, e o hardware comparado vem do banco, não do pedido. Liberar um equipamento pelo id exige chave de gerenciamento. Carregar a sessão de Auditor exige chave de administrador. Ver [Sync](integracoes/sync.md).

## Senha de execução

O SynConfig e a desconfiguração pedem uma senha de execução. Só o hash fica nos executáveis. A desconfiguração remota envia o hash em cabeçalho (`x-senha-hash`) para não aparecer em log de URL, e quem confere é o agente.

## Onde ficam os segredos

| Segredo | Local | Proteção |
|---|---|---|
| Chaves da API | Variáveis de ambiente do contêiner | Só no servidor |
| Token do ClickUp, configuração do Movidesk, Sync, BRy | `/opt/synconfig/cfg/extra.env` | Arquivo no servidor |
| Login do Docnuvem | `/opt/synconfig/cfg/docnuvem.json` | Dono root, modo 600 |
| Credencial do Drive do servidor | `/opt/synconfig/cfg/drive.json` | Fora da pasta pública |
| Senhas do Movidesk dos Responsáveis Técnicos, PIN do Certificado de Atributo | Banco, cifrados com `segredo.py` | Chave mestra em `/opt/synconfig/cfg/segredo.key` |
| Token da sessão de Auditor do Sync (`access_token`) | Banco (tabela `ar_sessao`), cifrado com `segredo.py` | Mesma chave mestra; renovado a cada ~45 min; o PIN do A3 nunca é guardado |
| Senha da cifra do backup | `/opt/synconfig/cfg/backup_senha.txt` | Modo 600; cópia obrigatória fora do servidor |
| Certificado de assinatura de código | `signing\SyngularID_CodeSign.pfx` | Só na máquina de build |
| Logins da página de pré-autorização dos Responsáveis Técnicos | `~/synconfig-kms/cofre/usuarios.json` | Só hash PBKDF2-SHA256 |

A chave mestra do `segredo.py` protege o banco e os backups. Quem tem acesso ao servidor tem acesso à chave.

## Na máquina do AGR

| Controle | Como |
|---|---|
| Executáveis assinados | Certificado próprio, instalado na raiz confiável pela configuração |
| Endereço do manifesto | Só administrador pode trocar (`%ProgramFiles%\SyngularID\update_url.txt`) |
| Subcomando desconhecido | Recusado. Um erro de digitação não dispara uma configuração. |
| Pré-autorização de programas | Hash SHA-256 conferido a cada abertura; pasta do programa sem permissão de escrita para usuários comuns no modo administrador |
| Atualização automática | Só executa instalador com assinatura válida do fornecedor cadastrado, uma vez por arquivo |
| Documentos sensíveis | Chave do BitLocker e senha do AnyDesk nunca passam por conversor público |

## Log administrativo

Tabela `auditoria`, exibida na seção **Auditoria** do painel. Colunas: `quando`, `usuario`, `ip`, `acao`, `alvo`, `detalhe`, `metodo`, `rota`, `user_agent`, `ip_proxy`, `token_tipo`, `origem`, `params`.

Ficam fora do log administrativo (continuam no `requests.log`): a consulta periódica dos agentes, o console interativo, o long polling do worker de assinatura e as chamadas da extensão de atendimento pelo WhatsApp.

Retenção de logs e evidências combinada com a BRy: 90 dias.
