# Documentos gerados

Atualizado em 03/12/2026

Neste artigo você vai ver quais documentos o sistema gera, o que cada um contém e onde cada um é guardado.

## Na configuração

| Documento | Formato | Conteúdo | Destino |
|---|---|---|---|
| Relatório de configuração | PDF | Identificação da máquina, acesso remoto e checklist item a item com OK, VERIFICAR ou FALHA e o motivo de cada linha | Pasta de evidências (Drive) |
| Chave de recuperação do BitLocker | PDF | Identificador e chave de recuperação. Gerada sempre, mesmo quando o BitLocker já estava ligado. | Pasta de evidências (Drive) e banco do servidor |
| Controle de Serviço | DOCX e PDF | Formulário do Anexo XXII preenchido com os dados que a máquina devolveu | Fila de assinatura, depois Drive e Docnuvem |
| Prints de auditoria | PNG | Informações do sistema, programas instalados (em partes, se não couber numa tela), licença do Windows, número de série, MAC | Pasta de evidências |
| Fotos do kit biométrico | JPG | Frente e verso do leitor, câmera | Pasta de evidências |
| Pacote | ZIP | Tudo acima | Drive |

Os dados técnicos do Controle (hostname, marca, modelo, número de série, CPU) saem do que a própria máquina informa, nunca de digitação. É uma exigência da operação: o documento precisa bater com o equipamento.

## Tipos de Controle de Serviço

| Tipo | Base no DOC-ICP-03.01 | Quando é gerado | Subpasta no Docnuvem |
|---|---|---|---|
| Configuração | item 4.1.2 | Fim de toda configuração | `CONFIGURACAO` |
| Auditoria Operacional | item 4.1.2 | Pelo painel | `AUDITORIA OPERACIONAL` |
| Instalação de Programas | 4.1.1.3 e 4.1.2 "h" | Programa novo detectado pelo agente | `INSTALACAO DE PROGRAMAS` |
| Remoção de Programas | 4.1.1.3 e 4.1.2 "h" | Programa removido detectado pelo agente | `REMOCAO DE PROGRAMAS` |
| Limpeza de Disco | item 3.2 | Ação `liberar_espaco` | `LIMPEZA DE DISCO` |

A descrição da Limpeza de Disco não menciona logs. O item 4.1.3 exige que os logs de auditoria fiquem guardados na máquina, e um documento assinado dizendo que logs foram apagados registraria uma violação.

A subpasta do tipo é criada no Docnuvem só quando o primeiro documento daquele tipo chega, para não deixar pasta vazia sugerindo documento faltando.

### Nome do arquivo

```
Controle de Servico - <AAAA-MM-DD HHMM> - <NOME DO AGR> - <Tipo> - <HOSTNAME>.pdf
Controle de Servico - 2026-08-24 1432 - JOAO PAULO SOUZA - Instalacao de Programas - DESKTOP-KJAH9.pdf
```

Sem acentos, nos dois lados (máquina e servidor), para que a mesma via tenha sempre o mesmo nome.

## Controles de programas

O agente lista os programas uma vez por dia. O servidor compara com a lista anterior e cria um evento para cada programa que entrou ou saiu.

Os eventos são agrupados por **visita**: tudo o que mudou numa máquina no mesmo dia vira um lote e gera **um** Controle, citando nome e versão de cada programa. Quatro programas instalados numa passada são um serviço só.

Não viram Controle:

- atualizações automáticas (mesmo programa, versão nova);
- componentes da Microsoft e do próprio Windows;
- eventos descartados à mão no painel (`POST /api/software/eventos/{id}/descartar`).

A geração é feita pelo painel, seção **Controles** (`POST /api/software/gerar-controles`), escolhendo o Responsável Técnico. O documento entra na mesma fila de assinatura.

## Controles de limpeza

A ação `liberar_espaco` registra um evento de limpeza com o espaço liberado. As limpezas pendentes aparecem no painel e geram Controle do tipo Limpeza de Disco (`POST /api/limpeza/gerar-controles`).

## AR EXTERNA

Para AR EXTERNA, só a chave do BitLocker vai para o Drive, em `ARs EXTERNAS / BITLOCKER AGR-<nome completo>`. Na Auditoria Pré-Operacional, o pacote `AUD PRE OP. AR <NOME>` vai para `ARs EXTERNAS / AUDITORIA PRE OPERACIONAL`, com prints na ordem da configuração, Controle de Serviço marcado como "Responsável técnico da AC" e o inventário de ativos (Anexo XIII).

## Assinatura

Todo Controle é assinado com o certificado do Responsável Técnico da AR, com carimbo visível na célula de assinatura. Detalhes em [Assinatura](integracoes/assinatura.md).
