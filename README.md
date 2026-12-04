# Documentação do SynConfig

Atualizado em 03/12/2026 · SynConfig 2.2.96 · agente 2.0.246

O SynConfig configura e mantém as máquinas dos AGRs das Autoridades de Registro (AR) dentro das exigências do DOC-ICP-03.01. Ele cria as contas, aplica as políticas, liga o BitLocker, coleta inventário, gera o Controle de Serviço e manda o documento para assinatura do Responsável Técnico. Depois da configuração, um agente instalado como serviço do Windows mantém a máquina em conformidade e atende as ações pedidas pelo painel.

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

| Sistema | Para que o SynConfig usa | Tipo | Guia |
|---|---|---|---|
| Sync | Liberar o equipamento no Sync e ler o cadastro dos AGRs | Não oficial (interface web) | [sync.md](integracoes/sync.md) |
| Docnuvem | Anexar o Controle de Serviço assinado e as evidências da máquina | Não oficial (interface web) | [docnuvem.md](integracoes/docnuvem.md) |
| Google Drive | Guardar a pasta de evidências de cada máquina | API oficial | [google-drive.md](integracoes/google-drive.md) |
| ClickUp | Achar a tarefa de configuração e concluir a subtarefa | API oficial | [clickup.md](integracoes/clickup.md) |
| Movidesk | Abrir e concluir o chamado da configuração em nome do Responsável Técnico | Não oficial (interface web) | [movidesk.md](integracoes/movidesk.md) |
| Assinatura (BRy) | Assinar o Controle de Serviço com o certificado do Responsável Técnico | Não oficial (aplicativo de mesa) | [assinatura.md](integracoes/assinatura.md) |
| Extensão de certificados | Instalar a extensão e o módulo nativo no navegador do AGR | Instalação local | [extensao-navegador.md](integracoes/extensao-navegador.md) |
| AnyDesk | Instalar, registrar o ID e aplicar a política de acesso | Instalação local | [anydesk.md](integracoes/anydesk.md) |
| Conversor de PDF | Converter o Controle de Serviço de DOCX para PDF | Serviço próprio | [conversor-pdf.md](integracoes/conversor-pdf.md) |

- **API oficial:** o fornecedor publica e mantém a API para integração.
- **Não oficial:** a integração reproduz as requisições da interface web do fornecedor, ou usa o módulo do aplicativo de mesa. Não há contrato de API: uma mudança do lado do fornecedor pode interromper a integração sem aviso.

## Versões atuais

| Componente | Versão | Onde é publicado |
|---|---|---|
| SynConfig (aplicativo) | 2.2.96 | `github.com/Synxpx/synconfig-releases`, tag `synconfig-v2.2.96` |
| Agente | 2.0.246 | `github.com/Synxpx/synconfig-releases`, tag `agente-v2.0.246` |
| Manifesto de atualização | — | `https://synconfig.taildc1e0c.ts.net/latest.json` |

## O que não está aqui

- Senhas, tokens e chaves. Esta documentação diz **onde** cada segredo fica e **quem** o usa, nunca o valor. Ver [Segurança](10-seguranca.md).
- A extensão de atendimento pelo WhatsApp, que é um projeto separado.

## Contato

Dúvidas sobre o sistema: equipe de T.I.
