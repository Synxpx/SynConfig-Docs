# ClickUp

Atualizado em 03/12/2026

## Visão geral

Cada solicitação de configuração chega no ClickUp (workspace CBSY) como uma tarefa com o nome do AGR no título e subtarefas. Duas delas interessam ao SynConfig:

**Tipo de integração:** API oficial do ClickUp (REST v2), autenticada por token.

| Subtarefa | De quem |
|---|---|
| "Realizar configuração da máquina" (ou "Realizar nova configuração") | T.I. — o SynConfig conclui |
| "Validar inventário liberado pelo T.I" | Setor de auditoria — o SynConfig nunca mexe no status desta |

O SynConfig faz três coisas no ClickUp:

1. **No início da configuração**, procura a tarefa do AGR. Se não achar, avisa o técnico.
2. **Depois que o inventário está liberado** no Sync, oferece concluir a subtarefa de configuração.
3. **Ao concluir**, deixa como responsável só o Responsável Técnico da configuração e comenta mencionando quem agendou.

O token do ClickUp nunca vai no executável. Ele fica no servidor, em `/opt/synconfig/cfg/extra.env` (`CLICKUP_TOKEN`), e todas as chamadas ao ClickUp saem do servidor.

## Etapa 1 — Achar a tarefa do AGR

`GET https://synconfig.taildc1e0c.ts.net/api/clickup/tarefa-do-agr?agr=<NOME COMPLETO>`

O título da tarefa não é só o nome. Formatos reais:

```
1/3 SÃO JOAO NEPOMUCENO - MG - CENTRO / CAMILA INES DA SILVA / AR OTIMIZA
Milena Gomes Silva / CATAGUASES / MG - CENTRO (PA PREMIUM) / SOLUCAOID
1/1 - FLAVIA FELIX DE MEDEIROS
5/5 LORENA PINTO NASCIMENTO
DANIEL BRENO ... e MARIA EDUARDA ...
```

Regras de casamento:

| Regra | Motivo |
|---|---|
| O título é quebrado em segmentos por `/`, ` - ` e ` e ` | O nome do AGR é um dos segmentos |
| O contador `N/N` do começo é removido | "5/5 LORENA..." virava o segmento "5 LORENA..." |
| Compara segmento inteiro, sem acento e sem caixa | "Contém" faria "LUCIANA" casar com "LUCIANA DOS SANTOS PEREIRA" |
| Nome parcial é aceito como prefixo com pelo menos 3 palavras | O nosso cadastro às vezes tem o nome mais curto ("WAGNER DE MIRANDA" × "WAGNER DE MIRANDA RIBEIRO") |
| Busca no workspace inteiro, com paginação | A tarefa pode estar em qualquer espaço |
| Considera a data da tarefa | A máquina pode ter sido configurada antes de a tarefa existir |

A resposta diz `casou_por`: `"nome completo"` ou `"nome parcial"`.

A lista de tarefas fica em cache por 30 minutos no Redis (`synconfig:clickup:tarefas`) e é aquecida quando a API sobe. Uma busca leva cerca de 0,05 s; sem o cache levava 14 s. Se a cópia tiver mais de 60 s e o nome não for achado, o servidor relê antes de responder "não achou", para que uma tarefa recém-criada seja encontrada.

## Etapa 2 — Quando oferecer a conclusão

A subtarefa só pode ser concluída quando o equipamento **estiver** habilitado no Sync, não importa por quem. Casos:

| Caso | O que acontece |
|---|---|
| Liberado pela janela da máquina | A máquina oferece concluir na hora |
| Equipamento já estava habilitado (por exemplo, pedido feito por outro AGR antes) | A máquina oferece concluir mesmo sem ter liberado nada |
| Liberado pelo painel | O servidor conclui sozinho, em segundo plano. O AGR é lido do próprio pedido liberado (`required_at`), não de quem clicou. |

Rota: `POST /api/clickup/concluir`. Antes de concluir, o servidor confere de novo, no Sync, se o equipamento está habilitado.

## Etapa 3 — Responsável e menção

Ao concluir a subtarefa de configuração:

- **Responsável:** fica só o Responsável Técnico selecionado na configuração (`maquinas.rt_nome`). O corpo enviado remove os outros e adiciona o Responsável Técnico só se ele ainda não estiver lá. Remover e adicionar a mesma pessoa no mesmo pedido deixava a subtarefa sem responsável.
- **Comentário:** menciona quem agendou a configuração. Quem agendou vem dos convidados do evento `CONFIGURAÇÃO DE MÁQUINA (<AGR>)` da agenda de configurações. Apelidos que não casam por nome ficam em `AGENDA_APELIDOS` no `extra.env`.

Menção no ClickUp não é texto. `@Fulano` escrito no comentário sai como texto e não notifica. O formato usado é o bloco:

```json
{ "type": "tag", "user": { "id": 123456, "username": "..." }, "text": "@Nome" }
```

Cada Responsável Técnico pode ter o próprio token, para que o comentário saia em nome dele (`CLICKUP_TOKENS_RT="NOME DO RT=pk_...;OUTRO=pk_..."` no `extra.env`). Sem token próprio, usa o padrão. Concluir e trocar responsável sempre usam o token padrão.

Sem par confiável para quem agendou, o comentário não marca ninguém, a subtarefa é concluída mesmo assim e a máquina mostra uma janela pedindo a marcação à mão.

## Situações conhecidas

- O DNS do contêiner às vezes falha ("Temporary failure in name resolution"). Cada página da busca tem 3 tentativas com espera crescente.
- `subtasks=true` na busca por time derruba a API do ClickUp com erro 500 (`ITEMV2_003`). Não usar.
- Máquina **BACKUP CV** não procura nem conclui tarefa: não há titular nem agendamento.

Scripts de apoio em `servidor/`: `clickup_situacao.py` (cruza solicitações com o inventário, só leitura), `clickup_concluir.py`, `clickup_avisar.py` (simula por padrão; `--enviar` para valer).
