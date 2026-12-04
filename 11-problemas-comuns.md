# Problemas comuns

Atualizado em 03/12/2026

Cada item traz o sintoma, a causa conhecida e o que fazer.

## O navegador não reconhece o módulo da extensão

**Sintoma:** a extensão de certificados diz que o módulo não está instalado, ou o Sync não lista o certificado.

**Ferramenta:** rode o **SynReparo** como administrador (`https://github.com/Synxpx/synconfig-releases/releases`, tag `reparo-v1.0.1`, ou `https://synconfig.taildc1e0c.ts.net/download/SynReparo.exe`). Ele confere tudo abaixo, mostra o que achou e corrige com um clique. O relatório fica em `C:\ProgramData\SyngularID\reparo_extensao_*.log`.

**Causas possíveis:**

0. **O `cmd.exe` sumiu.** No Windows, o Chrome e o Edge abrem o módulo nativo por meio do `cmd.exe`. Sem ele, nenhum módulo abre e a extensão diz que o módulo não está instalado. Foi o caso da DESKTOP-PUAE84V em 03/12/2026: o `cmd.exe` tinha sido movido para o lugar do `Utilman.exe` (truque para entrar sem senha). Corrige com `sfc /scannow`; o SynReparo oferece essa opção.
1. **O navegador estava aberto quando o módulo foi instalado.** O Chrome só procura o módulo ao iniciar. É preciso fechar todas as janelas, inclusive o Chrome em segundo plano (ícone perto do relógio).
2. **O registro da máquina aponta para uma pasta que não existe mais.** O registro em HKLM (Chrome e Edge) aponta para `C:\ProgramData\Syngular\Sync Extension\nativemodule-chrome.json`, mas a pasta foi apagada ou não foi copiada. O módulo fica só na pasta de quem o reinstalou. Caso real: DESKTOP-PUAE84V, em 03/12/2026. A correção é copiar a pasta do módulo de `C:\Users\<conta>\AppData\Local\Syngular\Sync Extension` para `C:\ProgramData\Syngular\Sync Extension`.
3. **O módulo ficou registrado só para o técnico.** O instalador registra no usuário que executou. Se a cópia para `C:\ProgramData` ou o registro em HKLM falharam (por exemplo, com o módulo em uso por um navegador aberto), o AGR não enxerga o módulo.
4. **Módulo de versão diferente da esperada pela extensão.** A extensão é atualizada pela loja; o módulo, não. Máquinas configuradas antes de 02/12/2026 podem ter outra versão do módulo.
5. **Antivírus bloqueando o `SyncNativeModule.exe`.**

**O que fazer:** rode o SynReparo. Sem a janela (WebView2 ausente), o mesmo reparo roda pelo PowerShell como administrador com o arquivo `synreparo/src-tauri/src/reparo.ps1` do repositório.

## Duas contas para o mesmo AGR (com e sem acento)

**Sintoma:** a máquina tem `AGR-JOAO` e `AGR-JOÃO`.

**Causa:** versões até a 2.2.95 procuravam a conta pelo nome exato. A conta antiga, com acento, não era encontrada, e uma nova era criada.

**Corrigido na 2.2.96:** a busca ignora acento. Se achar a conta com outra grafia, renomeia a existente pelo SID em vez de criar outra. Se as duas já existirem, usa a de nome exato e registra `ATENCAO: CONTA DUPLICADA` no log.

**Máquinas já afetadas:** desativar ou remover a conta sobrando à mão, depois de conferir qual tem o perfil em uso.

## Máquina aparece offline, mas está ligada

**Sintoma:** selo "Agente parado".

**O que fazer:** na máquina, PowerShell como administrador:

```
Restart-Service SyngularID.Agent -Force
```

Se não resolver, puxe o log em `C:\Program Files\SyngularID\Agent\log_execucao.txt`. Se o selo for "Desligada" mas a máquina estiver ligada, confira a rede e se a placa de rede entra em economia de energia (item `energia`).

## Agente baixou a atualização e não aplicou

**Sintoma:** `update_download.pronto = true` no estado da máquina, versão antiga continua.

**Causa provável:** o serviço travou no meio do ciclo. O watchdog reinicia serviço parado, mas não detecta serviço travado.

**O que fazer:** reiniciar o serviço (acima). A troca é aplicada na subida.

## BitLocker não ficou ligado

**Sintoma:** aviso que trava a tela no fim da configuração; item FALHA no relatório.

**Causas:** TPM desligado na BIOS, política bloqueando, reinício pendente.

**O que fazer:** ativar o TPM na BIOS e usar a ação `religar_bitlocker`, ou ligar à mão. Procure "BitLocker" no `log_execucao.txt`.

## Defender aparece desligado ou "sem antivírus"

**O que fazer:** ação `reparar_defender`. Antivírus de terceiros instalado desliga o Defender e bloqueia políticas: remova pela ação `desinstalar_av_terceiros` ou à mão. A Proteção contra Adulteração só pode ser ligada à mão, em Segurança do Windows.

## Conformidade "não confirmada"

**Causa:** algum item voltou `nao conferido` (não foi possível ler), ou o agente é anterior à 2.0.242 e não lê políticas de verdade.

**O que fazer:** `forcar_atualizacao` e depois `forcar_ciclo`.

## Controle de Serviço não chegou à fila

**Sintoma:** o técnico gerou o Controle e ele não aparece em Assinatura.

**Causa:** o DOCX não virou PDF. A fila de assinatura só vê o que chegou nela.

**O que fazer:** no painel, Assinatura, bloco "Geração": motivo da falha e situação do conversor. Reenviar pelo painel regenera o documento.

## "Pré-autorização vencida" no painel

**O que fazer:** antes de pedir ao Responsável Técnico para renovar, confira o prazo na página de pré-autorização. O assinador mostra "vencida" para qualquer erro do dispositivo. Se estiver mesmo vencida, o Responsável Técnico renova pela página (ver [Assinatura](integracoes/assinatura.md#etapa-1--pré-autorização-do-rt)).

## A janela de liberação de inventário não apareceu

**Causas:**

- o AGR ainda não acessou o Sync pela máquina (o pedido só existe depois disso);
- passaram mais de 3 horas desde o fim da configuração;
- a sessão de Auditor não está carregada.

**O que fazer:** liberar pelo painel, seção Liberação. Isso também conclui a subtarefa do ClickUp.

## Controle assinado não chegou ao Docnuvem

**O que fazer:** painel, Assinatura, envios pendentes ao Docnuvem. Se o motivo for pasta sem cadastro, cadastrar a pasta da AR e do ano; depois, reenfileirar.

## Evidências não foram para o Docnuvem

Ver os estados `sem_pasta_agr`, `sem_notas`, `ambiguo_agr` e `ambiguo_unidade` em [Docnuvem](integracoes/docnuvem.md#evidências-da-máquina). São casos em que a árvore do Docnuvem precisa de ajuste pela operação.

## Programa continua pedindo senha de administrador ao AGR

**O que fazer:** pré-autorizar o programa pelo SynConfig. Se continuar pedindo, usar **"Ainda pede senha?"** (modo administrador). Ver [SynConfig](03-synconfig.md#pré-autorizar-programas).

## Localização do Windows não liga (Windows 11 24H2 ou mais novo)

**Causa:** a partir do 24H2, o consentimento de localização deixou de ser lido do registro (`ConsentStore`).

**O que fazer:** usar a ação rápida do painel, que aplica a política `AllowLocation = 2` pela interface MDM local e confere como o usuário.

## Máquina nova não executa o SynConfig ou o agente

**Causa provável:** política de App Control do Windows recusando o executável.

**O que fazer:** intervenção local. A máquina não se recupera sozinha.

## AnyDesk recusa a senha (erro 9011)

Ver [AnyDesk](integracoes/anydesk.md#erro-9011).

## Popup de erro do `BryKmsCheckUpdate.vbs`

**Sintoma:** "Windows Script Host", script `C:\Program Files\SyngularKMS\BryKmsCheckUpdate.vbs`, linha 4, erro `80070002`.

**Causa:** é o verificador de atualização do SyngularKMS, outro produto da BRy, sem relação com a extensão de certificados nem com o SynConfig. O script chama `brykmspocket.exe` sem caminho completo e não o encontra.

**O que fazer:** clicar em OK. Não interfere na configuração.
