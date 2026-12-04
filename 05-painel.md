# Painel

Atualizado em 03/12/2026

Neste artigo você vai conhecer as seções do painel e o que dá para fazer em cada uma.

| Ambiente | URL |
|---|---|
| Produção | `https://synconfig.taildc1e0c.ts.net:8443` |

O painel é um aplicativo web (TanStack Start, React, TypeScript) que roda no contêiner `synconfig-panel`. Ele não guarda dados próprios: tudo vem da API. Cada usuário entra com login e senha do painel; as ações gravam o nome dele no log administrativo (cabeçalho `x-usuario`).

O painel recebe atualizações em tempo real por WebSocket (`/api/realtime/ws`): quando uma máquina muda de estado ou um comando termina, a tela atualiza sem recarregar.

## Menu

| Grupo | Seção | Para que serve |
|---|---|---|
| — | Painel | Central de operações: o que precisa de atenção agora (máquinas inconformes, agentes parados, documentos presos, pré-autorizações vencendo) |
| Equipamentos | Inventário | Todas as máquinas, com filtros por AR, situação e conformidade. Abre o detalhe de cada máquina. |
| | Liberação de Inventário | Sessão de Auditor do Sync, pedidos pendentes, liberação manual |
| | Ações em massa | Enviar a mesma ação para várias máquinas, em lote, com acompanhamento e cancelamento |
| Documentos | Assinatura | Fila de assinatura, estado do assinador, pré-autorização de cada Responsável Técnico, pausar e retomar, envios pendentes ao Drive e ao Docnuvem |
| | Controles | Eventos de software e de limpeza que aguardam Controle de Serviço; geração em lote |
| | Certificado em Nuvem | Integração com o BRy Hub e o Certificado de Atributo (em implantação) |
| Infra e integrações | APIs | Estado de cada integração (Docnuvem, Drive, ClickUp, Movidesk, Sync, conversor) e cadastro de senhas por Responsável Técnico do Movidesk |
| | Desempenho | Tempo de resposta por rota, requisições por segundo, consumo de rede |
| | Backup | Situação das rotinas de backup do banco |
| Administração | Auditoria | Log administrativo: quem fez o quê, quando e de onde |
| | Auditoria de TI | Instalação do agente de inventário da auditoria da PKI por AR e acompanhamento da coleta |
| | Usuários | Contas do painel |

## Detalhe da máquina

Ao abrir uma máquina no inventário, o detalhe mostra abas:

| Aba | Conteúdo |
|---|---|
| Visão geral | Identidade (hostname, AR, AGR, Responsável Técnico, serial), hardware, BitLocker (com a chave de recuperação), AnyDesk, quedas de rede |
| Usuários | Contas locais, situação (ativa, bloqueada), ações de conta |
| Conformidade | Cada item com o estado lido pelo agente |
| Prints | Evidências do Google Drive, fotos do equipamento, geração de Controle de Serviço |
| Programas | Programas instalados e histórico de instalações e remoções |
| Comandos e console | Ações remotas, execução de comando e console interativo (só administrador) |

## Como ler a conformidade

O painel usa uma régua de três estados para a máquina inteira:

| Estado | Quando |
|---|---|
| Conforme | Todos os itens foram lidos e estão em conformidade |
| Inconforme | Pelo menos um item está `NAO CONFORME` |
| Não confirmada | Nenhum item inconforme, mas pelo menos um `nao conferido` (inclusive itens de política de agentes anteriores à 2.0.242) |

"Não confirmada" não é "conforme". Aparece em âmbar.

## Máquina offline

Quando o agente não dá sinal, o painel diz o motivo provável, com base no heartbeat do watchdog (ver [Agente](04-agente.md#watchdog)):

| Selo | Significado |
|---|---|
| Agente parado | A máquina está ligada e o agente não responde. Reiniciar o serviço. |
| Verificando | O agente parou de enviar heartbeat há pouco. Aguardar. |
| Desligada | Sem heartbeat do agente nem do watchdog |
| Sem watchdog | Agente em versão anterior ao watchdog; não dá para distinguir |

A máquina conta como online se enviou heartbeat nos últimos 120 segundos.

## Log administrativo

Grava toda ação de escrita feita pelo painel, todo erro da API e os eventos relevantes das rotinas automáticas. Não grava a consulta periódica dos agentes nem as chamadas da extensão de atendimento pelo WhatsApp.

| Coluna | Conteúdo |
|---|---|
| `quando` | Data e hora |
| `usuario` | Quem fez (nome do painel ou o subsistema, como `docnuvem` ou `assinador`) |
| `acao` / `alvo` | Tipo de ação e rota ou objeto |
| `detalhe` | Descrição |
| `ip`, `user_agent`, `token_tipo`, `origem` | Origem da chamada |

A opção "esconder rotina" oculta o que se repete sozinho (renovação da conexão em tempo real, por exemplo).
