# Visão geral

Atualizado em 03/12/2026

Neste artigo você vai entender para que serve o SynConfig, quais são as suas partes e o que cada uma faz.

## Para que serve

A Autoridade de Registro (AR) é auditada periodicamente, e a auditoria cobra de cada máquina de atendimento um conjunto de controles definidos no DOC-ICP-03.01:

- conta do AGR separada da conta administrativa e sem privilégio de administrador;
- disco cifrado, com a chave de recuperação guardada fora da máquina;
- políticas de senha, de bloqueio de conta, de auditoria, de log de eventos e de proteção de tela;
- firewall, antivírus, Windows Update e UAC ligados, e acesso remoto do Windows (RDP) desligado;
- inventário de hardware e de software atualizado;
- todo serviço feito na máquina registrado em Controle de Serviço assinado pelo Responsável Técnico;
- leitor biométrico e câmera homologados.

Antes do SynConfig, isso era feito à mão, máquina por máquina, por um técnico conectado pelo AnyDesk. Uma configuração levava de 1h30 a 2h, mais a espera pelo Responsável Técnico para assinar o documento. Depois de entregue, ninguém conferia de novo se a máquina continuava em conformidade.

O SynConfig faz a configuração em uma execução, gera os documentos sozinho, manda o Controle de Serviço para assinatura e arquiva tudo. Depois, o agente confere e corrige a máquina continuamente.

## As partes do sistema

| Parte | Onde roda | O que faz |
|---|---|---|
| SynConfig | Na máquina do AGR, aberto pelo técnico | Aplicativo de janela. Executa a configuração, gera as evidências e os documentos, instala o agente. |
| Agente | Na máquina do AGR, como serviço do Windows (`SyngularID.Agent`, conta LocalSystem) | Fica instalado. Confere e corrige a conformidade, coleta inventário, envia o estado ao servidor e executa as ações pedidas pelo painel. |
| Servidor | Ubuntu, em Docker, publicado na internet pelo Tailscale Funnel | API, banco de dados, fila de assinatura, conversor de PDF e as rotinas que falam com Docnuvem, Google Drive, ClickUp, Movidesk e o Sync. |
| Painel | Navegador | Inventário de máquinas, conformidade, ações remotas, filas de assinatura e de software, log administrativo. |

Ver [Arquitetura](02-arquitetura.md) para os detalhes de comunicação entre as partes.

## O ciclo de vida de uma máquina

1. **Configuração.** O técnico abre o SynConfig na máquina, informa o AGR, a AR e o Responsável Técnico, e executa. O aplicativo cria as contas, aplica as políticas, instala drivers e programas, liga o BitLocker, tira os prints de auditoria e gera o Controle de Serviço.
2. **Registro.** Ao terminar, a máquina é registrada no servidor com hardware, AnyDesk, chave do BitLocker, AR, AGR e Responsável Técnico.
3. **Assinatura e arquivo.** O Controle de Serviço entra na fila de assinatura, é assinado com o certificado do Responsável Técnico e é anexado no Docnuvem. A pasta de evidências sobe para o Google Drive.
4. **Liberação.** O sistema pergunta se o equipamento deve ser liberado no Sync. Com a resposta positiva, o servidor habilita o equipamento e conclui a subtarefa do ClickUp e o chamado do Movidesk.
5. **Manutenção.** O agente passa a conferir a máquina. Programas instalados ou removidos geram eventos que viram Controle de Serviço do tipo certo.
6. **Retirada.** A máquina pode ser desconfigurada (desfaz o que foi aplicado) ou só ter o agente desinstalado, pelo painel.

## Números da operação

Medidos em 03/12/2026.

| Indicador | Valor |
|---|---|
| Máquinas com o agente ativo nos últimos 15 minutos | 196 |
| Registros de máquina no inventário (inclui máquinas retiradas e reconfiguradas) | 654 |
| ARs com máquina registrada | 20 |
| Documentos assinados pela fila automática | 3.478 |

## O que continua manual

- A primeira execução em uma máquina nova precisa de um técnico para abrir o SynConfig.
- O serial do leitor biométrico existe só na etiqueta do verso do aparelho e não pode ser lido pelo computador. O SynConfig não o coleta; ele é digitado no módulo da extensão de certificados (ver [Extensão do navegador](integracoes/extensao-navegador.md)).
- A sessão do Sync usada na liberação de inventário nasce de um login com certificado A3 de Auditor, feito numa máquina Windows. Ver [Sync](integracoes/sync.md).
- Máquina bloqueada pela política de execução do Windows (App Control) precisa de intervenção local.
