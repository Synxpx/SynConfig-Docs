# Extensão de certificados e módulo nativo

Atualizado em 03/12/2026

## Visão geral

O AGR acessa o Sync pelo navegador com o certificado digital. Para isso o navegador precisa de duas peças:

| Peça | O que é |
|---|---|
| Extensão "Gestão de Certificados Digitais - Sync" | Extensão do Chrome e do Edge, id `nadhaiokakdabmikkhbamblflhohkago`. Instalada pela loja. |
| Módulo nativo `SyncNativeModule.exe` | Programa do Windows que a extensão chama para acessar o token e o certificado. Registrado com o nome de host `com.syngular.syncextension`. |

A extensão só funciona se o navegador encontrar o módulo. O SynConfig instala as duas peças na etapa "Instalar Programas".

## Como o navegador encontra o módulo

A extensão chama o host `com.syngular.syncextension` por *native messaging*. O navegador procura esse nome no registro do Windows:

| Chave | Vale para |
|---|---|
| `HKCU\SOFTWARE\Google\Chrome\NativeMessagingHosts\com.syngular.syncextension` | Só o usuário atual |
| `HKLM\SOFTWARE\Google\Chrome\NativeMessagingHosts\com.syngular.syncextension` | Todos os usuários |
| `HKLM\SOFTWARE\Microsoft\Edge\NativeMessagingHosts\com.syngular.syncextension` | Todos os usuários (Edge) |

O valor padrão da chave aponta para um manifesto JSON. O manifesto diz qual executável abrir (`path`, relativo à pasta do manifesto) e quais extensões podem chamá-lo (`allowed_origins`, que deve conter `chrome-extension://nadhaiokakdabmikkhbamblflhohkago/`).

### O navegador depende do cmd.exe

No Windows, o Chrome e o Edge não executam o `SyncNativeModule.exe` diretamente: eles chamam `cmd.exe /d /c "<caminho do módulo>"`. Se o `cmd.exe` faltar ou estiver adulterado, nenhum módulo nativo abre, mesmo com o registro e os arquivos corretos.

## O que o SynConfig faz

O instalador do módulo instala na pasta de **quem executa** (`%LOCALAPPDATA%\Syngular\Sync Extension\`) e registra só para esse usuário (HKCU). Quem executa é o técnico, então o AGR não enxergaria o módulo.

Por isso o SynConfig:

1. Baixa o instalador do módulo na versão fixada e confere o SHA-256;
2. Instala;
3. Copia a pasta do módulo para `C:\ProgramData\Syngular\Sync Extension\`;
4. Registra o host em HKLM para Chrome e Edge, apontando para o manifesto copiado.

### Versão fixada: 2.10.0

Desde 02/12/2026 (SynConfig 2.2.95), o módulo instalado é o **ExtensionModule 2.10.0**, baixado de:

| Origem | URL |
|---|---|
| Principal | `https://github.com/Synxpx/synconfig-releases/releases/download/modulo-extensao-v2.10.0/ExtensionModule.exe` |
| Reserva | `https://synconfig.taildc1e0c.ts.net/download/ExtensionModule.exe` |

SHA-256 esperado: `6ad107dd87b97e5e6980b1d0a4353f4ae51062aa2349398fa88ee18700a60c0c`. Se o arquivo não bater, a instalação é recusada. O SynConfig não cai para o endereço oficial do fornecedor.

Motivo: a versão 2.12.4, baixada automaticamente do fornecedor, passou a exigir que o serial do leitor biométrico seja lido pelo computador. Esse serial existe só na etiqueta do verso do aparelho; não há como coletá-lo digitalmente. A 2.10.0 permite digitá-lo no módulo. O SynConfig não pede esse serial.

## Outro produto com nome parecido

O `SyngularKMS` (`C:\Program Files\SyngularKMS\`, host `com.kms.extension`, arquivo `restrictions_app.exe`) é de outro produto e não tem relação com a extensão de certificados. Versões antigas do SynConfig pegavam o primeiro host do registro com "Syngular" no caminho e, em máquinas com o SyngularKMS, registravam o errado. Hoje o nome do host é comparado exatamente.

## Conferir numa máquina

PowerShell como administrador:

```powershell
$h = 'com.syngular.syncextension'
foreach ($k in 'HKLM:\SOFTWARE\Google\Chrome\NativeMessagingHosts',
               'HKLM:\SOFTWARE\Microsoft\Edge\NativeMessagingHosts') {
  $m = (Get-ItemProperty "$k\$h" -ErrorAction SilentlyContinue).'(default)'
  "$k -> $m"
  if ($m) { Get-Content $m }
}
Get-Item 'C:\ProgramData\Syngular\Sync Extension\SyncNativeModule.exe' | Select-Object Length, LastWriteTime
```

Esperado: as duas chaves apontando para `C:\ProgramData\Syngular\Sync Extension\nativemodule-chrome.json` (ou equivalente), manifesto com `allowed_origins` contendo o id da extensão, e o executável presente.

## SynReparo

Ferramenta de diagnóstico e reparo, com janela, no mesmo estilo do SynAgent Instalador. Exige administrador e a senha do Núcleo de Configuração & Segurança da Informação. Ao abrir, faz o diagnóstico sem alterar nada; o botão **Reparar** corrige e, em seguida, confere de novo.

| Etapa | O que confere | O que corrige |
|---|---|---|
| Windows | `cmd.exe` presente e assinado; atalhos de acessibilidade da tela de login originais; cópias como `utilman1.exe` | Restaura arquivos do Windows com `sfc /scannow` (opcional, de 10 a 30 min) |
| Navegador e extensão | Chrome e Edge instalados, extensão em cada conta, políticas que bloqueiam | — |
| Registro do módulo | HKLM (Chrome e Edge) e HKCU de cada conta logada: manifesto existe, tem o executável e autoriza a extensão | Registra para todas as contas; repõe registros de conta quebrados |
| Arquivos do módulo | Cópias válidas em `ProgramData` e nas pastas das contas; antivírus barrando | Copia para `C:\ProgramData\Syngular\Sync Extension`; sem cópia, baixa o 2.10.0 e confere o SHA-256 |

| Item | Valor |
|---|---|
| Download | `https://github.com/Synxpx/synconfig-releases/releases/download/reparo-v1.0.1/SynReparo.exe` |
| Reserva | `https://synconfig.taildc1e0c.ts.net/download/SynReparo.exe` |
| Código | `synreparo/` (Tauri). O trabalho fica em `src-tauri/src/reparo.ps1`, que também roda sozinho no PowerShell. |
| Relatório | `C:\ProgramData\SyngularID\reparo_extensao_<data>.log` |

## Quando o navegador não reconhece o módulo

Ver [Problemas comuns](../11-problemas-comuns.md#o-navegador-não-reconhece-o-módulo-da-extensão).

## Primeiro logon do AGR

No primeiro logon, o navegador abre no portal da AR. O SynConfig abre o Chrome com `--no-first-run --no-default-browser-check`, porque a tela de boas-vindas do Chrome segurava a página da AR atrás dela.

Políticas de navegador gravadas em HKLM valem para a máquina inteira, inclusive para a conta do técnico. Por isso o SynConfig não grava políticas de login no navegador.
