# Publicação de versão

Atualizado em 03/12/2026

Neste artigo você vai aprender a gerar, assinar e publicar uma versão nova do SynConfig e do agente.

## Visão geral

As máquinas se atualizam sozinhas. Publicar uma versão é colocar o executável no GitHub e mudar o manifesto `latest.json` no servidor. O SynConfig confere o manifesto ao abrir; o agente confere no ciclo dele.

| Peça | Onde fica |
|---|---|
| Executáveis | `https://github.com/Synxpx/synconfig-releases` (repositório público, só binários) |
| Manifesto | `https://synconfig.taildc1e0c.ts.net/latest.json` |
| Código | Repositório `Synxpx/Synconfig` (privado) |

O GitHub entrega os executáveis a 10–20 MB/s. Pelo servidor (Funnel), a velocidade medida foi de 111 kB/s: 68 MB levavam 10 minutos, e dezenas de máquinas ficavam paradas no meio do download.

### Manifesto

```json
{
  "version": "2.2.96",
  "url": "https://github.com/Synxpx/synconfig-releases/releases/download/synconfig-v2.2.96/SynConfig.exe",
  "size": 51757984,
  "agente_versao": "2.0.246",
  "agente_url": "https://github.com/Synxpx/synconfig-releases/releases/download/agente-v2.0.246/SyngularAgent.exe",
  "agente_size": 47834592,
  "notas": "..."
}
```

| Campo | Descrição |
|---|---|
| `version` / `agente_versao` | Versão publicada. A máquina compara número a número com a dela. |
| `url` / `agente_url` | Endereço **fixo da versão** (nunca `/releases/latest/`). O tamanho declarado só protege contra download truncado se a URL não mudar. |
| `size` / `agente_size` | Tamanho exato em bytes. Arquivo de outro tamanho é descartado. |
| `notas` | Texto livre |

Tags separadas por peça: `synconfig-vX.Y.Z` e `agente-vX.Y.Z`. Assim dá para publicar só uma das duas.

## Pré-requisitos na máquina de build

| Ferramenta | Uso |
|---|---|
| .NET 8 SDK | Motor e agente |
| Rust estável, alvo `x86_64-pc-windows-gnu` | Janela Tauri |
| w64devkit (em `_tools\w64devkit`) | Linker GNU e g++ (Credential Provider) |
| Certificado de assinatura `signing\SyngularID_CodeSign.pfx` | Assinar os executáveis. A senha não fica no repositório. |
| GitHub CLI (`gh`) logado na conta `Synxpx` | Criar a release |
| Chave SSH do servidor | Atualizar o manifesto |

## Etapa 1 — Subir o número da versão

Quatro arquivos:

| Arquivo | Campo | Peça |
|---|---|---|
| `sln\SyngularID.Setup\ServerRegistry.cs` | `Versao` | Agente e motor |
| `sln\SyngularID.Setup\SyngularID.Setup.csproj` | `<Version>` | Agente e motor |
| `synconfig\src-tauri\Cargo.toml` | `version` | SynConfig |
| `synconfig\src-tauri\tauri.conf.json` | `version` | SynConfig |

⚠ O `ServerRegistry.cs` é gravado com BOM (UTF-8 com marca no início). Editores que removem o BOM quebram a comparação de alguns scripts. Os outros três arquivos ficam sem BOM.

Antes de escolher o número, confira o `latest.json` publicado. Outra pessoa pode ter publicado enquanto você trabalhava.

## Etapa 2 — Compilar e assinar o motor (agente)

```powershell
dotnet publish sln\SyngularID.Setup\SyngularID.Setup.csproj -c Release -r win-x64
```

Saída: `sln\SyngularID.Setup\bin\Release\net8.0-windows\win-x64\publish\SyngularID.exe`.

Assinar com SHA-256 e carimbo do tempo:

```powershell
$cert = New-Object System.Security.Cryptography.X509Certificates.X509Certificate2(
  "signing\SyngularID_CodeSign.pfx", $senha)
Set-AuthenticodeSignature -FilePath <exe> -Certificate $cert -HashAlgorithm SHA256 `
  -TimestampServer http://timestamp.digicert.com
```

O certificado é próprio (`CN=SyngularID Tecnologia LTDA`). O SynConfig instala a parte pública na raiz confiável de cada máquina. A assinatura não substitui reputação no SmartScreen.

## Etapa 3 — Autotestes

O motor tem subcomandos de teste que rodam sem configurar nada. Rode no executável **já assinado**:

| Comando | Testa |
|---|---|
| `SyngularID.exe poltest` | Leitura e avaliação de políticas |
| `SyngularID.exe contatest` | Busca de conta (incluindo acento) |
| `SyngularID.exe preautotest` | Pré-autorização de programas |
| `SyngularID.exe wstest` | Reconexão do WebSocket |
| `SyngularID.exe cvtest`, `logontest`, `defendertest` | CV, Credential Provider, Defender |
| `node synconfig\testar_renderer.cjs` | Tela do SynConfig |
| `python testar_tudo.py` | Testes do servidor |

## Etapa 4 — Compilar e assinar o SynConfig

1. Copie o motor assinado para `synconfig\src-tauri\src\SyngularID.exe` (ele é embutido) e para `SyngularAgent.exe` na raiz;
2. Compile:

   ```powershell
   $env:Path = "<raiz>\_tools\w64devkit\bin;" + $env:Path
   cargo +stable-x86_64-pc-windows-gnu build --release --target x86_64-pc-windows-gnu `
     --manifest-path synconfig\src-tauri\Cargo.toml
   ```

3. Copie `target\x86_64-pc-windows-gnu\release\synconfig.exe` para `SynConfig.exe` na raiz e assine.

## Etapa 5 — Release no GitHub

```
gh release create synconfig-v2.2.97 --repo Synxpx/synconfig-releases \
  --title "SynConfig 2.2.97" --notes "..." SynConfig.exe
gh release create agente-v2.0.247 --repo Synxpx/synconfig-releases \
  --title "Agente 2.0.247" --notes "..." SyngularAgent.exe
```

## Etapa 6 — Manifesto

No servidor, dentro do contêiner da API **ativo**:

```
python /tmp/pm.py synconfig 2.2.97 /tmp/SynConfig.exe
python /tmp/pm.py agente 2.0.247 /tmp/SyngularAgent.exe
```

`pm.py` é o `servidor/publicar_manifesto.py`: mede o arquivo, monta a URL da tag e grava o `latest.json` de forma atômica. Nunca edite o manifesto à mão. `servidor/publicar_arquivo.py` publica cópias de reserva em `/download`.

## Etapa 7 — Conferência

```
python servidor/conferir_publicacao.py
```

Compara manifesto, release do GitHub e arquivos locais (versão, tamanho e SHA-256). O resultado esperado é `TUDO CONFERE`.

Depois, faça o commit das mudanças de código e dos números de versão.

## Liberar para poucas máquinas antes de todas

Para testar numa máquina sem trocar o manifesto:

1. Crie a release como **pré-lançamento** no GitHub;
2. Envie à máquina de teste uma ação `executar_cmd` que baixe o executável, confira o SHA-256 e troque o agente;
3. Acompanhe o painel. Com o resultado bom, publique o manifesto de todas as máquinas.

## Cuidados

- O App Control do Windows pode recusar um executável novo. O agente testa se o executável novo roda **antes** de substituir o antigo.
- Duas versões seguidas podem ter o mesmo tamanho. O SHA-256 diferencia; uma máquina que pegar a anterior se corrige na abertura seguinte.
