# Documentação do SynConfig

Atualizado em 03/12/2026 · SynConfig 2.2.96 · agente 2.0.246

O SynConfig configura e mantém as máquinas das Autoridades de Registro (AR) dentro das exigências do DOC-ICP-03.01. Ele cria as contas, aplica as políticas, liga o BitLocker, coleta inventário, gera o Controle de Serviço e manda o documento para assinatura do Responsável Técnico (RT). Depois da configuração, um agente instalado como serviço do Windows mantém a máquina em conformidade e atende as ações pedidas pelo painel.

Esta documentação cobre o sistema inteiro: o aplicativo, o agente, o servidor, o painel e as integrações com sistemas de terceiros.

## Por onde começar

| Se você quer... | Leia |
|---|---|
| Entender o que o sistema faz e quais são as peças | [Visão geral](01-visao-geral.md) |
| Saber como as peças conversam e onde cada uma roda | [Arquitetura](02-arquitetura.md) |
| Configurar uma máquina | [Aplicativo SynConfig](03-synconfig.md) |
| Entender o que o agente faz na máquina depois da configuração | [Agente](04-agente.md) |
| Usar o painel | [Painel](05-painel.md) |
| Chamar a API | [API do servidor](06-api.md) |
| Saber quais documentos o sistema gera e onde eles ficam | [Documentos gerados](07-documentos.md) |
| Operar o servidor (publicar, fazer backup, recuperar de queda) | [Servidor](08-servidor.md) |
| Publicar uma versão nova do SynConfig ou do agente | [Publicação de versão](09-publicacao.md) |
| Saber como os acessos e os segredos são protegidos | [Segurança](10-seguranca.md) |
| Resolver um problema conhecido | [Problemas comuns](11-problemas-comuns.md) |
| Consultar um termo | [Glossário](glossario.md) |

## Integrações

| Sistema | Para que o SynConfig usa | Guia |
|---|---|---|
| Sistema da AR (Sync) | Liberar o equipamento no inventário da AR e ler o cadastro dos AGRs | [sistema-da-ar.md](integracoes/sistema-da-ar.md) |
| Docnuvem | Anexar o Controle de Serviço assinado e as evidências da máquina | [docnuvem.md](integracoes/docnuvem.md) |
| Google Drive | Guardar a pasta de evidências de cada máquina | [google-drive.md](integracoes/google-drive.md) |
| ClickUp | Achar a tarefa de configuração e concluir a subtarefa | [clickup.md](integracoes/clickup.md) |
| Movidesk | Abrir e concluir o chamado da configuração em nome do RT | [movidesk.md](integracoes/movidesk.md) |
| Assinatura (BRy) | Assinar o Controle de Serviço com o certificado do RT | [assinatura.md](integracoes/assinatura.md) |
| Extensão de certificados | Instalar a extensão e o módulo nativo no navegador do AGR | [extensao-navegador.md](integracoes/extensao-navegador.md) |
| AnyDesk | Instalar, registrar o ID e aplicar a política de acesso | [anydesk.md](integracoes/anydesk.md) |
| Conversor de PDF | Converter o Controle de Serviço de DOCX para PDF | [conversor-pdf.md](integracoes/conversor-pdf.md) |

## Versões atuais

| Componente | Versão | Onde é publicado |
|---|---|---|
| SynConfig (aplicativo) | 2.2.96 | `github.com/Synxpx/synconfig-releases`, tag `synconfig-v2.2.96` |
| Agente | 2.0.246 | `github.com/Synxpx/synconfig-releases`, tag `agente-v2.0.246` |
| Manifesto de atualização | — | `https://synconfig.taildc1e0c.ts.net/latest.json` |

## O que não está aqui

- Senhas, tokens e chaves. Esta documentação diz **onde** cada segredo fica e **quem** o usa, nunca o valor. Ver [Segurança](10-seguranca.md).
- A extensão de atendimento pelo WhatsApp, que é um projeto separado.
- O documento de análise de custos para a AWS (set/2026) continua disponível em [historico/2026-09-analise-aws](historico/2026-09-analise-aws/README.md). Os números dele são da época e não foram atualizados.

## Contato

Dúvidas sobre o sistema: equipe de T.I.
