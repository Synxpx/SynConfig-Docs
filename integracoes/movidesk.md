# Movidesk

Atualizado em 03/12/2026

## Visão geral

Cada configuração pode gerar um chamado no Movidesk, aberto e concluído **em nome do Responsável Técnico** da configuração, com o tempo apontado. O técnico não precisa abrir o Movidesk.

**Tipo de integração:** não oficial. O Movidesk tem API pública, mas a integração usa a interface web, pelo motivo abaixo. Mudanças na interface do Movidesk podem interromper a integração sem aviso.

A integração usa a própria interface web do Movidesk (login com e-mail e senha do Responsável Técnico), porque a ação e o tempo precisam sair no nome dele. O módulo é `servidor/api/movidesk.py`.

## Etapa 1 — Pergunta na máquina

Logo antes da etapa "Criando usuários", o SynConfig pergunta:

> Deseja abrir um chamado no Movidesk para esta configuração?

A resposta vai para o servidor (`POST /api/configuracao/{id}/movidesk`). Com **Sim**, o chamado é aberto na hora. Se a resposta não chegar (máquina sem rede naquele momento), a pergunta é repetida no fim da configuração.

## Etapa 2 — Abertura

O servidor abre o chamado logado como o Responsável Técnico:

| Campo | Valor |
|---|---|
| Solicitante | Quem agendou a configuração (lido da agenda). Sem agendamento: `faleconosco@certifica.com.br` ("Certifica"). |
| Responsável | O Responsável Técnico |
| Texto | `Iniciando a configuração da máquina` / `NOME DA AGR:` / `AR:` / `PA:` (posto do AGR no cadastro do Sync, ou "-") |

## Etapa 3 — Conclusão

O chamado fica aguardando até a liberação do inventário. Depois dela, o servidor conclui com:

- `Finalizada a configuração da máquina e feito o acesso no Sync para registro do inventário`;
- tempo apontado igual à duração real da configuração, com mínimo de 30 minutos (`MOVIDESK_MINUTOS_MINIMO`).

Em AR EXTERNA (sem liberação), o texto é só `Finalizada a configuração da máquina`.

## Senha de cada Responsável Técnico

A senha do Movidesk de cada Responsável Técnico fica no servidor, cifrada:

| Item | Valor |
|---|---|
| Tabela | `movidesk_credenciais` (`rt_chave`, `email`, `senha_cifrada`, `ultimo_ok`, `ultimo_erro`) |
| Cifra | `servidor/api/segredo.py`: HMAC-SHA256 com chaves derivadas (HKDF), cifra em fluxo e autenticação (encrypt-then-MAC) |
| Chave mestra | `/opt/synconfig/cfg/segredo.key`, gerada uma vez, ou variável `MOVIDESK_CRED_KEY` |
| Cadastro | Painel, seção APIs, cartão "Movidesk — senha por Responsável Técnico" |

A cifra protege o banco e os backups. Não protege contra quem tem acesso ao servidor, porque a chave mora lá.

Rotas: `GET /api/movidesk/credenciais` (lista sem senha), `POST` (grava e testa o login), `DELETE /api/movidesk/credenciais/{rt}`.

⚠ O Movidesk permite uma sessão por usuário. O teste de login derruba a sessão do Responsável Técnico no navegador.

## Estados do chamado na configuração

| Estado | Significado |
|---|---|
| `abrir` | Aguardando abertura |
| `aguardando_liberacao` | Aberto, esperando a liberação do inventário |
| `fechar` | Pronto para concluir |
| `sem_credencial` | O Responsável Técnico não tem senha cadastrada. Fica parado; os outros Responsáveis Técnicos seguem. Quando a senha é cadastrada, continua de onde parou. |
| `senha_recusada` | A senha do Responsável Técnico foi recusada. A trava é por Responsável Técnico. |

## Modo de operação

Variável `MOVIDESK_MODO` no `extra.env`: `ligado` (produção), `teste` (usa uma conta padrão) ou desligado.

## Leitura de chamado (Auditoria Pré-Operacional)

`GET /api/auditoria/chamado/{numero}` lê a página de impressão do chamado (`/Ticket/Print/<id interno>`) e extrai AR, responsável legal, endereço, leitor biométrico e webcam. A leitura fica 10 minutos em cache, porque cada leitura é um login.
