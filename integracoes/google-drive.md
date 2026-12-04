# Google Drive

Atualizado em 03/12/2026

## Visão geral

O Google Drive guarda a pasta de evidências de cada máquina e uma via do Controle de Serviço assinado. O painel mostra esses arquivos sem que o usuário precise de conta Google: o servidor busca no Drive e repassa.

**Tipo de integração:** API oficial do Google Drive (v3), autenticada por OAuth 2.0.

Há dois clientes do Drive, com permissões diferentes:

| Cliente | Onde | Escopo OAuth | Pode |
|---|---|---|---|
| Máquina (SynConfig e agente) | Credencial embutida no `GoogleDriveUploader.cs` | `drive.file` | Criar arquivos e pastas, e ver só o que ele mesmo criou |
| Servidor | `/opt/synconfig/cfg/drive.json` | `drive.readonly` + `drive.file` | Ler tudo da pasta raiz (inclusive fotos adicionadas à mão) e gravar |

As duas credenciais são do projeto `prints-nc` no Google Cloud, aplicativo publicado em produção (o token de atualização não expira por tempo).

## Estrutura de pastas

```
<pasta raiz>
├── <AR>
│   └── PRINTS <AGR> (<marca modelo - CPU>)      (conteúdo típico)
│       ├── prints de auditoria (.png)
│       ├── RELATORIO DE CONFIGURACAO.pdf
│       ├── CHAVE DE RECUPERACAO BITLOCKER.pdf
│       ├── Controle de Servico - ... .pdf
│       ├── Controle de Servico - ... assinado.pdf
│       ├── fotos do leitor biométrico e da câmera
│       └── log_execucao.txt
├── ARs EXTERNAS
│   ├── BITLOCKER AGR-<nome completo>.pdf
│   └── AUDITORIA PRE OPERACIONAL
│       └── AUD PRE OP. AR <NOME>
└── BACKUPS BANCO SYNCONFIG   (cópias cifradas do banco, ver Servidor)
```

## Envio pela máquina

Ao fim da configuração, o SynConfig:

1. Troca o token de atualização por um token de acesso (`POST https://oauth2.googleapis.com/token`);
2. Procura ou cria a pasta da AR;
3. Cria a pasta da máquina e envia cada arquivo por upload retomável (`/upload/drive/v3/files?uploadType=resumable`);
4. Grava o id da pasta em `C:\ProgramData\SyngularID\maquina.json` (`drive_folder_id`). O agente informa esse id ao servidor, que o guarda em `maquinas.drive_folder_id`.

O envio nunca trava a configuração: se falhar, fica registrado no log e a pasta pode ser criada depois pelo painel (ação `criar_pasta_drive`).

Para uma máquina específica, dois arquivos em `C:\ProgramData\SyngularID\` mudam o comportamento:

| Arquivo | Efeito |
|---|---|
| `no_drive.flag` | Não envia nada ao Drive |
| `drive_folder.id` | Contém só o id de uma pasta; envia para ela em vez da raiz padrão |

## Leitura pelo servidor

| Rota | O que faz |
|---|---|
| `GET /api/maquinas/{id}/evidencias` | Lista os arquivos da pasta da máquina (até 3 níveis) |
| `GET /api/maquinas/{id}/evidencias/{arquivo_id}` | Baixa o arquivo. `?thumb=1&sz=N` devolve miniatura; `?inline=1` abre no navegador. |
| `GET /api/maquinas/{id}/fotos-equipamento` e `POST` | Fotos do leitor e da câmera |
| `POST /api/maquinas/{id}/drive-pasta` | Cria a pasta da máquina (pede ao agente) |

A listagem fica 60 segundos em cache. Cada listagem é comparada com a anterior; arquivo que some ou aparece fora do SynConfig é registrado no log administrativo (`evidencias_mudanca`).

## Via assinada e duplicatas

O Controle assinado chega à pasta por dois caminhos: o servidor grava assim que assina, e a máquina sobe a cópia dela junto com as evidências. Para não ficarem duas vias, o servidor reaproveita o arquivo que já existe e apaga a segunda via quando ela aparece. Os nomes são comparados sem acento e sem diferença de caixa nos dois lados, porque a máquina grava "Leticia" e o banco tem "Letícia".

A limpeza roda em duas velocidades: a cada passada olha os últimos 45 minutos (quando a duplicata costuma nascer) e a cada 15 minutos olha as últimas 24 horas. Isso evita o limite de chamadas do Google (HTTP 429).

## Pasta dispensada

Algumas máquinas não precisam de pasta no Drive (por exemplo, máquina de teste). O painel permite dispensar (`POST /api/assinatura/{id}/drive-dispensar`) e reativar (`/drive-reativar`); a máquina deixa de aparecer como pendente.

## Limitação do escopo `drive.file`

A credencial da máquina só enxerga o que ela mesma criou. Arquivos adicionados à mão na pasta (por exemplo, fotos do coletor tiradas no celular) não aparecem para ela. O servidor, com `drive.readonly`, enxerga. Por isso a lista de evidências do painel vem sempre do servidor.
