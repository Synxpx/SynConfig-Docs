# Docnuvem

Atualizado em 03/12/2026

## Visão geral

O Docnuvem (`https://certificaminas.docnuvem.com.br`) é o sistema de gestão documental onde as ARs guardam as evidências cobradas na auditoria. O SynConfig grava nele dois tipos de documento:

**Tipo de integração:** não oficial. O Docnuvem não tem API pública; a integração reproduz as requisições da interface web. Mudanças do lado do Docnuvem podem interromper a integração sem aviso, por isso todo envio é conferido listando a pasta depois.

| O quê | Onde |
|---|---|
| Controle de Serviço assinado | `<AR> / MANUTENÇÃO DE EQUIPAMENTOS - TI / <ano> / <tipo de Controle>` |
| Pasta de evidências da máquina (`PRINTS ...`) | `<AR> / 3 - UNIDADES / [categoria] / <UNIDADE> / JURÍDICO / NOTAS FISCAIS E COMODATO / [EVIDÊNCIAS]` |

O Docnuvem **não tem API pública**. O servidor conversa com ele do mesmo jeito que o navegador: faz login com usuário e senha, guarda o cookie de sessão e envia os mesmos formulários que a tela envia. Isso é feito em Python, só com a biblioteca padrão (`urllib`, `http.cookiejar`), no módulo `servidor/api/docnuvem.py`. Não é usado `curl` nem navegador automatizado.

Como a integração depende da tela do fornecedor, ela pode quebrar sem aviso se a tela mudar. Por isso o servidor nunca confia em "a chamada deu 200": depois de cada envio, ele lista a pasta de novo e só considera enviado se o arquivo aparecer lá.

## Credenciais

Ficam em `/opt/synconfig/cfg/docnuvem.json` (montado como `/cfg/docnuvem.json`, dono root, modo 600):

```json
{ "usuario": "<login do Docnuvem>", "senha": "<senha>" }
```

O arquivo foi preferido a variáveis de ambiente porque variável aparece em `docker inspect`. As variáveis `DOCNUVEM_USER` e `DOCNUVEM_SENHA` ainda são aceitas como alternativa.

## Login

1. `GET /sistema` (abre a sessão e recebe o cookie);
2. `POST /sistema/login/neo_security_manager` com `username` e `password` (formulário `application/x-www-form-urlencoded`).

O Docnuvem derruba a sessão por inatividade e, nesse caso, devolve a tela de login no lugar da resposta. O cliente reconhece a tela de login e entra de novo automaticamente, uma vez por chamada.

## Envio de um arquivo

O envio tem cinco passos, levantados capturando o navegador:

| Passo | Chamada | O que faz |
|---|---|---|
| 1 | `POST /sistema/login/crud/Documento` com `ACAO=processaLoteSolicitaAutorizacao` | O Docnuvem devolve uma autorização assinada para gravar no S3 (policy, assinatura, `objectKey`, identificador). Ela amarra o nome do arquivo e vale cerca de 40 minutos. |
| 2 | `POST https://docnuvem-data.s3.amazonaws.com/` (multipart) | O arquivo vai direto para o armazenamento da Amazon. A resposta traz `ETag` e `x-amz-version-id`. |
| 3 | `POST .../crud/Documento` com `ACAO=processaLoteEnviar` | Informa o hash e a versão. Só agora o documento passa a existir na pasta. |
| 4 | `POST .../process/Notificacoes` | Avisa quem acompanha a pasta |
| 5 | `POST .../crud/Documento` com `ACAO=ajaxPaginacaoDocumento` | Lista a pasta para conferir se o arquivo está lá com o id devolvido |

### Nome repetido

O Docnuvem não recusa nome repetido: grava como `nome (1).pdf`. Um reenvio por engano duplicaria silenciosamente um documento de auditoria, e o Docnuvem não permite excluir pelo nosso usuário em todas as pastas. Por isso o servidor procura o nome na pasta **antes** de enviar e, se o Docnuvem devolver um nome ajustado no passo 1, para.

## Navegação nas pastas

| Ação do Docnuvem | Uso |
|---|---|
| `ACAO=ajaxPaginacaoDiretorio` | Listar subpastas. É paginada (100 por página); o cliente lê todas as páginas. |
| `ACAO=ajaxPaginacaoDocumento` | Listar documentos |
| `ACAO=buscarInline` | Busca global por nome de pasta. Devolve o caminho completo de cada pasta encontrada. |
| `ACAO=renomear`, `removerSelecionados`, `copiarMoverSelecionados` | Usadas só em correções feitas pela equipe de T.I. |

Cuidados que o código já trata:

- **Acento na busca devolve zero.** Buscar "EVIDÊNCIAS" não encontra nada; "EVIDENCIAS" encontra. O índice do Docnuvem ignora acento, mas o termo de busca não pode ter. O cliente tira os acentos antes de buscar.
- **Nomes de pasta variam.** "8- MANUTENÇÃO DE EQUIPAMENTOS - TI", "MANUTENCAO DE EQUIPAMENTOS - TI", "JURÍDICO", "1. JURÍDICO", "3- UNIDADE". A comparação ignora acento, caixa e prefixo numérico.
- **A paginação da busca não é estável.** Serve para achar uma pasta, não para inventariar.
- **Cada chamada leva de 1 a 3 segundos.** Uma resolução completa de destino leva de 9 a 12 segundos; os caminhos encontrados ficam em cache.

## Controle de Serviço

O destino é `<AR> / MANUTENÇÃO DE EQUIPAMENTOS - TI / <ano> / <tipo>`, com uma subpasta por tipo de Controle (ver [Documentos gerados](../07-documentos.md)).

A pasta de cada AR e ano é **cadastrada por uma pessoa** pelo painel (`GET` e `PUT /api/docnuvem/pastas`) e não deduzida pelo nome. Uma tentativa de deduzir acertou 11 de 18 ARs; entregar o Controle (que traz nome, CPF e número de série) na pasta de outra AR seria um incidente. Sem cadastro, o documento espera e aparece no painel. As pastas de 2026 a 2029 já estão cadastradas.

Fila de envio:

- o documento entra na fila quando é assinado;
- falha de envio espera 1, 5, 15, 30 e 60 minutos e depois de 2 em 2 horas, até 20 tentativas;
- esgotadas, o documento continua listado em `GET /api/assinatura/docnuvem-pendentes` e no aviso do painel, e pode ser reenfileirado (`POST /api/assinatura/docnuvem-reenfileirar`).

## Evidências da máquina

A pasta `PRINTS <AGR> (<marca modelo - CPU>)`, a mesma que vai para o Google Drive, também é anexada junto ao comodato do equipamento, na unidade em que o AGR trabalha.

O servidor não sabe em que unidade o AGR trabalha. Quem sabe é o próprio Docnuvem: o servidor busca o nome do AGR e lê o caminho da pasta dele. Existem dois formatos de pasta de AGR:

```
A)  .../<UNIDADE>/CREDENCIAMENTO/<AGR>
B)  .../<UNIDADE>/[JURÍDICO/]NOTAS FISCAIS E COMODATO/[EVIDÊNCIAS]/<AGR>
```

Achada a unidade, o destino é `NOTAS FISCAIS E COMODATO / EVIDÊNCIAS`; sem a subpasta `EVIDÊNCIAS`, a própria `NOTAS FISCAIS E COMODATO`. O servidor não cria a `EVIDÊNCIAS` que falta, porque a árvore é da operação.

Regras particulares:

| Caso | Destino |
|---|---|
| Unidade sem `NOTAS FISCAIS E COMODATO` | Pasta do AGR dentro de `JURÍDICO`. Nunca dentro de `CREDENCIAMENTO`, que só serve para localizar. |
| AR CERTIFICA | Sempre `3- UNIDADES / AR CERTIFICA / JURIDICO / NFs EQUIPAMENTOS / <pasta do AGR> / EVIDÊNCIAS` |

Quando o destino não pode ser decidido com segurança, nada é enviado e a máquina aparece no painel com o motivo:

| Situação | Significado |
|---|---|
| `sem_pasta_agr` | O AGR não tem pasta em nenhuma unidade |
| `sem_notas` | A unidade não tem `NOTAS FISCAIS E COMODATO` nem pasta do AGR em `JURÍDICO` |
| `ambiguo_agr` | O AGR aparece em duas unidades diferentes |
| `ambiguo_unidade` | Duas pastas de mesmo nome no caminho |

Rotas do painel: `GET /api/docnuvem/evidencias`, `POST /api/docnuvem/evidencias/publicar`, `POST /api/docnuvem/evidencias/reenfileirar`, `POST /api/docnuvem/evidencias/{id}/desfazer`, `GET /api/docnuvem/explorar` (navegar na árvore pelo painel).
