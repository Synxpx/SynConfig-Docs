# Sync — liberação de inventário

Atualizado em 03/12/2026

## Visão geral

O Sync (`https://ar.syngularid.com.br`, chamado de "Sync" na operação) é onde cada equipamento usado por um AGR precisa estar cadastrado e **habilitado**. Quando o AGR tenta acessar o sistema a partir de uma máquina nova, o sistema cria um pedido de equipamento com o hardware daquela máquina. Alguém com perfil de **Auditor** precisa ligar o botão "Habilitado" desse pedido. Antes do SynConfig, isso era feito à mão.

**Tipo de integração:** não oficial. O Sync não oferece API para integração; o servidor usa a mesma API interna (`/api`) da interface web, com uma sessão de Auditor aberta por login com certificado A3.

O servidor do SynConfig faz essa liberação sozinho, usando uma **sessão de Auditor** que ele mantém aberta. Este guia explica como essa sessão nasce, como ela é mantida e como o servidor decide qual pedido pertence a qual máquina.

O Sync não tem documentação pública da API. Os endereços abaixo foram levantados do próprio aplicativo web (Angular) e conferidos em produção.

O fluxo tem 4 etapas:

1. **Carregar a sessão de Auditor** — uma pessoa entra no sistema com o certificado A3 de Auditor e entrega o token ao servidor.
2. **Manter a sessão viva** — o servidor renova o token sozinho.
3. **Casar a máquina com o pedido** — o servidor compara o hardware da máquina com o hardware do pedido.
4. **Liberar** — o servidor liga o "Habilitado" do pedido.

## Por que o login não é feito pelo servidor

O login no Sync é por certificado digital. A chamada de login (`POST /api/auth/certificate`) exige, além da assinatura do desafio, um campo `equipment_security_token`. Esse valor só é produzido pelo **módulo nativo** da extensão de certificados (`com.syngular.syncextension`), que existe só para Windows. Os pacotes para Linux citados pelo fornecedor respondem 404.

Por isso o login acontece numa máquina Windows, com o token A3 de Auditor conectado. Tudo o que vem depois do login é uma chamada comum com `Authorization: Bearer <token>`, e isso o servidor consegue fazer.

## Etapa 1 — Carregar a sessão de Auditor

⚠ Só sessão de perfil `auditor` ou `ca_auditor` libera equipamento. Token de outro perfil (por exemplo, Suporte) é aceito pelo servidor, mas com aviso, e a liberação não funciona.

1. Numa máquina Windows com a extensão de certificados e o token A3 de **Auditor**, entre em `https://ar.syngularid.com.br`;
2. Abra as ferramentas do desenvolvedor do navegador (**F12**) e vá à aba **Console**;
3. Digite o comando abaixo. Ele copia o token da sessão para a área de transferência:

   ```js
   copy(JSON.parse(localStorage.current_token).access_token)
   ```

4. No painel do SynConfig, na seção **Liberação**, cole o token em **Carregar sessão** e confirme;
5. **Feche a aba do Sync.** Se a aba continuar aberta, o próprio navegador renova a sessão e invalida a cópia que o servidor recebeu.

O painel chama:

`POST https://synconfig.taildc1e0c.ts.net/api/ar/sessao`

| Cabeçalho | Valor |
|---|---|
| `x-api-key` | Token de **administrador**. Quem carrega a sessão passa a poder habilitar equipamento, então o token de escrita das máquinas não serve. |
| `x-usuario` | Nome de quem está carregando (vai para o log administrativo) |

Corpo:

```json
{ "access_token": "eyJ0eXAi..." }
```

| Parâmetro | Obrigatório | Descrição |
|---|---|---|
| `access_token` | Sim | Token copiado do navegador. Também é aceito o JSON inteiro do `localStorage`. |
| `token_ttl` | Não | Validade em minutos. Ignorado quando o próprio token traz o vencimento (`exp`). |

Antes de guardar, o servidor testa o token chamando `GET /api/auth/personaldata` no Sync. Token recusado não é guardado.

O token é gravado no banco (tabela `ar_sessao`) cifrado com `segredo.py`, a mesma cifra das senhas do Movidesk, e só é decifrado no momento de chamar o Sync. Nenhuma rota da API devolve o token: `GET /api/ar/sessao` e `GET /api/ar/estado` informam só se a sessão existe, o usuário, o perfil e o tempo restante.

Resposta:

```json
{ "ok": true, "usuario": "NOME DO AUDITOR", "perfil": "auditor", "aviso": null }
```

```json
{ "ok": true, "usuario": "NOME", "perfil": "support",
  "aviso": "o perfil 'support' NAO libera equipamento; use o token do Auditor" }
```

## Etapa 2 — Manter a sessão viva

A sessão do Sync dura cerca de 60 minutos. O relógio no canto da tela do sistema chama `GET /api/auth/refresh`, que devolve um token novo sem assinar nada. O servidor faz a mesma chamada:

- o ciclo de manutenção da API roda a cada 5 minutos;
- quando faltam menos de 15 minutos para vencer (`AR_RENOVAR_ANTES_MIN`), renova;
- guarda o token novo (o `refresh` troca o token; o anterior deixa de valer).

Por isso o PIN do token A3 nunca fica guardado em lugar nenhum: a sessão é estendida, não refeita.

Consultar o estado:

`GET https://synconfig.taildc1e0c.ts.net/api/ar/sessao`

```json
{
  "tem_sessao": true,
  "viva": true,
  "recusada": false,
  "minutos_restantes": 41.5,
  "usuario": "NOME DO AUDITOR",
  "perfil": "auditor",
  "perfil_libera": true,
  "ultimo_erro": null
}
```

| Campo | Descrição |
|---|---|
| `viva` | Sessão dentro do prazo e não recusada. É este campo que o painel usa, não o relógio. |
| `recusada` | O Sync recusou a sessão. Acontece quando alguém usa o mesmo login no navegador e a sessão é trocada do lado deles. É preciso carregar de novo. |
| `minutos_restantes` | Tempo até vencer. Uma sessão recusada pode continuar "no prazo" e não funcionar. |

Renovar na hora, pelo painel: `POST /api/ar/sessao/renovar`.

### Quando a sessão morre

Se a sessão vencer ou for recusada, as consultas e liberações respondem que "a sessão de Auditor não está carregada". Não há outro jeito de voltar: repetir a Etapa 1.

## Etapa 3 — Casar a máquina com o pedido

O servidor lê os pedidos pendentes:

`GET https://ar.syngularid.com.br/api/equipments?unvalidated=true&rows=200&page=1`

Cada pedido traz o hardware da máquina que o gerou, codificado pelo próprio sistema. O servidor decodifica e compara com o hardware que o agente reportou daquela máquina (tabela `hardware_ident`).

| Chave | Usada para casar? | Por quê |
|---|---|---|
| Serial do equipamento (gabinete ou placa) | Sim | Único por máquina |
| MAC das placas de rede | Sim | Único por placa |
| Serial do disco | Sim | Único por disco |
| ID do processador | **Não** | Não é número de série: é a assinatura do modelo. Todos os processadores iguais do mesmo lote têm o mesmo valor. |
| Campo `name` do pedido | **Não** | É um rótulo que o AGR digita ("PC Matheus", um MAC, o nome dele). O hostname real fica dentro do hardware codificado. |

Regras de segurança:

- **Chaves ambíguas são descartadas.** Um serial genérico (por exemplo, "To be filled by O.E.M." ou "Default string") que aparece em máquinas sem relação no cadastro não vale como chave.
- **Só pedidos das nossas ARs.** Pedido de outra AR nunca é liberado, mesmo que o hardware case.
- **Vários pedidos para a mesma máquina são aceitos** quando batem entre si (a máquina que atende mais de uma AR tem um pedido em cada uma). Se não baterem entre si, a liberação é recusada.
- **O hardware comparado é sempre o do nosso banco**, nunca o que vem no corpo da chamada. Assim, mesmo quem tiver o token de escrita das máquinas não consegue apontar a liberação para outro equipamento.
- **Filtro vazio não é enviado.** Na API deles, `registration_authority_id=` vazio devolve o cadastro inteiro (mais de 47 mil equipamentos) como se fosse sucesso. O servidor recusa a chamada antes de enviá-la.

## Etapa 4 — Liberar

`POST https://synconfig.taildc1e0c.ts.net/api/ar/liberar`

Corpo:

```json
{ "maquina_id": "1VLC324", "simular": false }
```

| Parâmetro | Obrigatório | Descrição |
|---|---|---|
| `maquina_id` | Sim, ou `equipamento_id` | Identificador da máquina no SynConfig. É o que a própria máquina usa. |
| `equipamento_id` | Não | Id do pedido no Sync, para liberar à mão. Exige token de gerenciamento; o token das máquinas é recusado. |
| `simular` | Não | `true` faz o casamento e diz o que seria liberado, sem liberar |

O servidor liga o "Habilitado" com:

`PUT https://ar.syngularid.com.br/api/equipments/{id}`

O corpo é o **objeto inteiro** do equipamento, com `enabled: true`, igual ao que a tela do sistema faz. Enviar só `{"enabled": true}` poderia apagar outros campos do registro.

Respostas de recusa:

| HTTP | Motivo |
|---|---|
| 409 | O hardware da máquina ainda não foi reportado, ou o hardware enviado contradiz o do banco |
| 404 | Nenhum pedido pendente casa com a máquina (o texto diz se é porque o AGR ainda não tentou acessar ou porque o hardware não bate) |
| 502 | O Sync não respondeu ou recusou a chamada |
| 503 | Não foi possível confirmar a AR dos pedidos; nada foi liberado |

## Quando a liberação é oferecida

No fim da configuração, o SynConfig pergunta se deve liberar o inventário. A janela aparece **na sessão do AGR**, depois da troca de usuário, porque o pedido só existe depois que o AGR acessa o Sync a partir da máquina. Ela fica vigiando por até 3 horas e consulta o servidor (`GET /api/ar/pendente-desta-maquina`) até o pedido aparecer.

Se o AGR só acessar no dia seguinte, a liberação pode ser feita pelo painel. Liberar pelo painel também conclui a subtarefa do ClickUp (ver [ClickUp](clickup.md)).

## Outras consultas

| Rota do SynConfig | O que faz |
|---|---|
| `GET /api/ar/estado` | Situação geral: sessão, pendentes de todas as máquinas, flags de configuração |
| `GET /api/ar/equipamentos` | Pedidos pendentes resumidos (hostname real, MACs, seriais, AR, posto) |
| `GET /api/ar/equipamento-liberado?maquina_id=` | Se o equipamento desta máquina já está habilitado |
| `GET /api/ar/agrs` e `GET /api/ar/agr-por-nome?nome=` | Cadastro de AGRs (nome completo, posto, AR). Usado para sugerir o nome na tela do SynConfig e para preencher o posto no chamado do Movidesk. |
| `GET /api/ar/inventario` | Inventário de equipamentos de uma AR |

Endpoints do Sync usados:

| Chamada | Uso |
|---|---|
| `GET /api/auth/personaldata` | Conferir o token e ler nome e perfil |
| `GET /api/auth/refresh` | Renovar a sessão |
| `GET /api/equipments` | Listar pedidos (`unvalidated=true` = pendentes; `registration_authority_id`, `enabled`, `rows`, `page`) |
| `PUT /api/equipments/{id}` | Habilitar |
| `GET /api/registration-authorities` | Lista das ARs, para filtrar as nossas |

## Consumo de rede e flags de configuração

Em set/2026 foi medido um consumo de 145 GB por dia baixando do Sync. Cerca de 104 GB vinham de um índice com o cadastro inteiro de equipamentos; a lista de pendentes custa cerca de 223 kB por leitura. Hoje as consultas pedem resposta compactada (gzip, cerca de 5,6 vezes menor) e são feitas por AR.

Duas flags, em `/opt/synconfig/cfg/extra.env`:

| Variável | Efeito com valor `0` |
|---|---|
| `SYNC_CONSULTAS` | Para **toda** chamada ao Sync, inclusive a renovação da sessão. A sessão vence e não volta sozinha. |
| `SYNC_INDICE_EQUIPAMENTOS` | Para só o índice completo de equipamentos. A liberação continua funcionando. |

Para religar depois de `SYNC_CONSULTAS=0`: tirar a linha do `extra.env`, publicar a API e **carregar uma sessão de Auditor nova** (Etapa 1).
