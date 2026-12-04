# Agente

Atualizado em 03/12/2026 · agente 2.0.246

Neste artigo você vai entender o que o agente faz na máquina depois da configuração, como ele se comunica com o servidor e quais ações remotas ele aceita.

## Instalação

O SynConfig instala o agente no fim da configuração (exceto em AR EXTERNA). Não há instalação separada.

| Item | Valor |
|---|---|
| Executável | `C:\Program Files\SyngularID\Agent\SyngularAgent.exe` |
| Serviço | `SyngularID.Agent`, LocalSystem, início automático |
| Log | `C:\Program Files\SyngularID\Agent\log_execucao.txt` |
| Watchdog | Tarefa agendada `SyngularID Watchdog`, a cada 10 minutos |

Conferir se está rodando (PowerShell como administrador):

```
sc query SyngularID.Agent
```

Reiniciar:

```
Restart-Service SyngularID.Agent -Force
```

## O ciclo de conformidade

A cada 30 minutos (valor `agente_intervalo_min` na configuração remota, mínimo 5), o agente:

1. **Lê** o estado real de cada item na máquina;
2. **Corrige** o que estiver fora do padrão;
3. **Lê de novo** para confirmar a correção;
4. Envia o resultado ao servidor (`POST /api/heartbeat`).

Cada item volta com um de quatro estados:

| Estado | Significado |
|---|---|
| `ok` | Lido e conforme |
| `CORRIGIDO` | Estava fora, foi corrigido e a releitura confirmou |
| `NAO CONFORME` | Continua fora depois da tentativa de correção |
| `nao conferido` | Não foi possível ler (o painel mostra em âmbar, não como conforme) |

A partir do agente 2.0.242, políticas de senha, auditoria, log de eventos e proteção de tela são conferidas lendo `secedit /export`, `auditpol /backup` e os arquivos `Registry.pol`. Antes disso, o agente informava "ok" se a aplicação não desse erro. O painel trata o "ok" de agentes mais antigos nesses itens como "não conferido".

### Itens conferidos

| Item | O que é conferido |
|---|---|
| `gpo_senha` | Tamanho mínimo, complexidade, histórico, validade e bloqueio de conta |
| `auditoria` | As 9 categorias de auditoria em sucesso e falha |
| `gpo_eventlog` | Tamanho dos logs (128 MB) e retenção por arquivamento |
| `gpo_tela` | Proteção de tela com senha e tempo de bloqueio |
| `firewall` | Ligado nos perfis domínio, privado e público |
| `defender` | Proteção em tempo real, PUA, SmartScreen. Proteção contra Adulteração só pode ser ligada à mão. |
| `rdp` | Área de Trabalho Remota desligada (registro, serviço e regras de firewall) |
| `uac` | UAC ligado |
| `windows_update` | Atualizações automáticas ligadas |
| `logon` | Políticas de logon |
| `bitlocker` | Proteção ligada. Se estiver suspensa, reativa. Se o disco estiver sem criptografia e houver TPM, inicia a criptografia e envia a chave nova ao servidor. |
| `admin_builtin` | Conta Administrador interna desativada (identificada pelo SID, vale em qualquer idioma) |
| `camera_virtual` | Nenhuma câmera virtual instalada |
| `energia` | Placa de rede sem economia de energia, plano de energia |
| `desempenho_visual` | Efeitos visuais ajustados em máquina fraca |

Os itens podem ser pausados pelo painel (ações `pausar_compliance` e `pausar_gpo`), por exemplo antes de uma desconfiguração.

### Logs de auditoria arquivados

Com as 9 categorias de auditoria ligadas, a máquina gera cerca de 51 MB de log de segurança por hora. O Windows arquiva o log cheio em arquivos `Archive-Security-*.evtx`. O agente compacta esses arquivos em `.evtx.zip` (cerca de 13 vezes menores) e mantém o total em até 2 GB, sempre deixando pelo menos 3 arquivos. Os logs ficam na máquina, como exige o item 4.1.3 do DOC-ICP-03.01.

## Coletas

| O quê | Frequência | Para quê |
|---|---|---|
| Estado de conformidade | 30 min | Painel de conformidade |
| Programas instalados (máquina e usuários) | 1 vez por dia | O servidor compara com a coleta anterior e registra instalações e remoções, que viram Controle de Serviço |
| Periféricos (leitor biométrico, câmera) | 1 vez por dia | Inventário de periféricos e alerta de leitor não homologado |
| Contas de usuário | A cada ciclo | Aba Usuários do painel |
| Quedas de rede | Contínuo | Diagnóstico de máquina "sumida" |

## Comunicação com o servidor

| Chamada | Quando |
|---|---|
| `wss://.../api/agente/ws?maquina_id=<id>` | Conexão permanente. Recebe só o aviso de que há comando. Ping a cada 25 s; reconexão com espera aleatória para que as máquinas não voltem todas ao mesmo tempo. |
| `GET /api/agente/comandos/{maquina_id}` | A cada aviso e, por segurança, a cada 60 s |
| `POST /api/agente/comandos/{cid}/resultado` | Ao terminar cada comando |
| `POST /api/heartbeat` | A cada ciclo de conformidade |
| `POST /api/agente/token` | Uma vez, para obter o token próprio da máquina |
| `GET /latest.json` | Para saber se há versão nova |

Os comandos e resultados levam o cabeçalho `x-agente-token`, um token próprio de cada máquina. O servidor guarda só o hash dele. Ver [Segurança](10-seguranca.md).

## Atualização automática

O agente consulta o `latest.json`. Se `agente_versao` for maior que a instalada, baixa o executável da URL indicada (GitHub, com retomada se a conexão cair), confere o tamanho, troca o arquivo e reinicia o serviço. Se a troca falhar, volta o executável anterior.

A ação `forcar_atualizacao` do painel faz isso na hora.

## Ações remotas

O servidor aceita só ações de uma lista fixa (`ACOES_VALIDAS` em `main.py`). Ação fora da lista é recusada. As marcadas como **admin** exigem o token de administrador; as demais, o token de gerenciamento.

| Ação | O que faz | Nível |
|---|---|---|
| `forcar_ciclo` | Roda o ciclo de conformidade agora | gerência |
| `coletar_estado` | Envia o estado completo | gerência |
| `puxar_log_agente` | Envia o log do agente | gerência |
| `forcar_atualizacao` | Atualiza o agente agora | gerência |
| `gpupdate` | `gpupdate /force` | gerência |
| `religar_bitlocker` | Retoma a proteção do BitLocker | gerência |
| `reparar_defender` | Reativa os serviços e a proteção do Defender | gerência |
| `desinstalar_av_terceiros` | Remove antivírus de terceiros | gerência |
| `desbloquear_agr` / `desbloquear_pc_admin` | Desbloqueia a conta | gerência |
| `desbloquear_usuario`, `ativar_usuario`, `desativar_usuario` | Mesma coisa para qualquer conta | gerência |
| `ativar_agr` / `desativar_agr` | Habilita ou desabilita a conta do AGR | gerência |
| `reset_senha_agr` | Volta a senha do AGR ao padrão. A política de complexidade é suspensa durante a troca e restaurada em seguida (senão o Windows recusaria a senha padrão). | gerência |
| `reativar_autologon` | Refaz o logon automático do AGR | gerência |
| `corrigir_pc_admin_renomeado` | Corrige a conta de fábrica renomeada para PC_Admin | gerência |
| `limpar_logs_eventos` | Limpa **todos** os canais de log, inclusive Segurança, e apaga os arquivos `Archive-*.evtx`. Devolve a contagem de eventos antes e depois. ⚠ O item 4.1.3 do DOC-ICP-03.01 exige guardar os logs de auditoria na máquina: use só com motivo registrado. | gerência |
| `liberar_espaco` | Limpeza de disco; gera Controle de Limpeza | gerência |
| `reaplicar_anydesk` | Reaplica a política do AnyDesk | gerência |
| `reiniciar_servico_agente` / `reiniciar_maquina` | Reinicia | gerência |
| `pausar_compliance` / `retomar_compliance` / `pausar_gpo` / `retomar_gpo` | Pausa e retoma as correções | gerência |
| `gerar_controle_servico` | Gera, assina e arquiva um Controle de Serviço desta máquina | gerência |
| `criar_pasta_drive` | Cria a pasta da máquina no Google Drive | gerência |
| `desinstalar` | Remove o agente | gerência |
| `desconfigurar` | Desfaz a configuração e remove o agente. Exige a senha de execução (o agente confere). | gerência |
| `executar_cmd` | Executa um comando de PowerShell ou cmd como SYSTEM | admin |
| `console_sessao` | Abre um console interativo pelo painel | admin |
| `definir_senha_usuario`, `remover_senha_usuario`, `alterar_privilegio_usuario` | Administração manual de contas | admin |
| `instalar_auditoria_pki` / `desinstalar_auditoria_pki` | Instala ou remove o agente de inventário da auditoria da PKI | admin |

### Desinstalação validada

Ao pedir a desinstalação pelo painel, o registro da máquina só sai do inventário depois que o agente confirma a remoção **e** para de responder. Assim, uma máquina desligada não é confundida com uma máquina desinstalada.

## Watchdog

A tarefa agendada `SyngularID Watchdog` roda a cada 10 minutos, independente do serviço:

- envia um heartbeat ao servidor (`POST /api/agente/vigia`);
- se o serviço do agente estiver parado, reinicia; se o executável não existir, reinstala.

Com isso o painel mostra, para máquina sem heartbeat do agente:

| Diagnóstico | Significado |
|---|---|
| `agente_parado` | O watchdog enviou heartbeat depois do último do agente: a máquina está ligada e o agente não responde |
| `verificando` | O agente parou de enviar heartbeat há pouco e o watchdog ainda não executou |
| `desligado` | Sem heartbeat do agente nem do watchdog |
| `sem_vigia` | Agente em versão anterior ao watchdog |
