# Aplicativo SynConfig

Atualizado em 03/12/2026 · SynConfig 2.2.96

Neste artigo você vai aprender a configurar uma máquina com o SynConfig e entender o que cada etapa faz.

## Requisitos da máquina

| Item | Exigência |
|---|---|
| Sistema | Windows 11 (build 22000 ou maior), edição Pro, Enterprise, Education ou IoT Enterprise |
| Licença | Chave própria. Chaves genéricas de instalação são recusadas (catálogo do DOC-ICP-03.01). |
| Domínio | A máquina não pode estar em domínio nem no Entra ID |
| Antivírus | Sem antivírus de terceiros bloqueando as políticas |
| Câmera virtual | Nenhuma instalada (permitiria alimentar a captura biométrica com vídeo gravado) |
| Bateria (notebook) | Pelo menos 30% ou carregador ligado |
| Rede | Acesso à internet |
| Permissão | Conta de administrador. O SynConfig pede elevação (UAC) ao abrir. |

Se algum requisito não for atendido, o SynConfig avisa antes de começar. Alguns avisos deixam prosseguir; edição do Windows, domínio e câmera virtual interrompem.

## Abrir o aplicativo

1. Baixe o `SynConfig.exe` em `https://github.com/Synxpx/synconfig-releases/releases` (tag `synconfig-v<versão>`) ou use o atalho já instalado em máquinas configuradas;
2. Execute como administrador;
3. Informe a **senha de execução**. A senha não é divulgada nesta documentação; peça à equipe de T.I.

Na abertura, o aplicativo:

- confere se há versão nova e se atualiza sozinho;
- instala a si mesmo em `C:\Program Files\SyngularID` e aparece em **Programas e Recursos**;
- avisa se o UAC estiver desligado (sem UAC, o AGR teria privilégio de administrador).

## Preencher os dados

| Campo | Obrigatório | Descrição |
|---|---|---|
| Tipo de conta | Sim | **AGR**, **CV** (analista da Central de Verificação, conta `CV-<NOME>`) ou **BACKUP CV** (computador reserva do setor, sem titular; cria a conta `CV-BACKUP`) |
| Nome do AGR | Sim | Nome completo, com pelo menos 3 palavras. É usado para casar com o cadastro do Sync e com a tarefa do ClickUp. O aplicativo sugere nomes do cadastro conforme você digita. |
| Autoridade de Registro | Sim | Lista das ARs. **AR EXTERNA** é a AR que não é CNPJ próprio dos responsáveis legais da SyngularID Tecnologia; por isso a SyngularID não assume a responsabilidade técnica por ela. Nesse modo o SynConfig aplica o hardening completo, mas não pede Responsável Técnico, não tira prints, não gera Controle de Serviço, não instala o agente e sobe só a chave do BitLocker para o Drive. |
| Responsável Técnico | Sim | Responsável Técnico que vai assinar o Controle de Serviço. Se a pré-autorização dele estiver vencida ou ele não assinar hoje, o aplicativo avisa antes de configurar. |
| Tipo de execução | Sim | **Configuração** ou **Auditoria Pré-Operacional** (ver abaixo) |

## Escolher o que será feito

Cada opção pode ser ligada ou desligada. Por padrão vêm todas ligadas.

| Opção | O que faz |
|---|---|
| Criar Usuários | Cria a conta do AGR (limitada) e a `PC_Admin` (administrador), desativa o Administrador interno, remove perfis órfãos. Se a conta do AGR já existir com outro nome (por exemplo, com ou sem acento), reaproveita e renomeia em vez de criar outra. |
| Configurar Gpedit | Políticas de senha e bloqueio, auditoria (9 categorias, sucesso e falha), log de eventos (128 MB, arquivar quando cheio) e proteção de tela |
| Instalar Programas | Drivers e middlewares ICP-Brasil (AWP, SafeSign, SafeNet, ePass2003, Futronic), Syngular App Desktop, extensão de certificados e o módulo nativo no navegador |
| Ativar BitLocker | Liga a criptografia do disco e gera o PDF com a chave de recuperação. Sem TPM, usa VeraCrypt. |
| Coletar Evidências | Prints de auditoria (informações do sistema, programas instalados, licença do Windows, número de série, MAC) |
| Controle de Serviço | Gera o Controle de Serviço (DOCX e PDF) e envia para assinatura |
| Servidor NTP | Sincroniza o relógio com o servidor de hora |
| Segurança Windows | Firewall nos 3 perfis, Defender, RDP desligado, UAC, Windows Update |

## Etapas da execução

A tela mostra o progresso etapa por etapa. A ordem é esta (as etapas de opções desligadas são puladas):

1. Pergunta se deve abrir chamado no Movidesk (ver [Movidesk](integracoes/movidesk.md))
2. Criando usuários
3. Políticas de senha
4. Log de eventos
5. Proteção de tela
6. Sincronização NTP
7. Instalando drivers
8. Prints: INFO, Programas, Licença Windows, Serial, MAC
9. Evidências do kit biométrico (serial do leitor e fotos)
10. Controle de Serviço
11. Compliance de segurança (Firewall, Defender, RDP, Update, UAC)
12. Energia: placa de rede sempre ligada
13. Ajustando efeitos visuais ao hardware
14. Ativando BitLocker
15. Registro da máquina no servidor e envio das evidências ao Google Drive
16. Instalação do agente
17. Pergunta de liberação de inventário e conclusão no ClickUp
18. Troca para a conta do AGR

### Serial do leitor biométrico

O número de série do leitor fica impresso numa etiqueta no verso do aparelho. Ele não existe em forma digital: o driver e o Windows não o expõem, então não há como coletá-lo automaticamente. O técnico digita o serial durante a configuração, e o aplicativo pede fotos da frente e do verso do leitor como evidência.

### BitLocker

Ao fim da etapa, o aplicativo confere se o disco ficou protegido ou em criptografia. Se não ficou, mostra um aviso que trava a tela até o técnico confirmar, e o item sai como FALHA no relatório. A chave de recuperação é sempre reimpressa em PDF, mesmo quando o BitLocker já estava ligado.

### Troca para a conta do AGR

No fim, o SynConfig faz logoff do técnico e entra na conta do AGR sem reiniciar, por um Credential Provider próprio. No primeiro logon do AGR, o navegador abre no portal da AR.

## Auditoria Pré-Operacional

Disponível para **AR EXTERNA**. Roda a configuração inteira e, em seguida, monta o pacote da auditoria pré-operacional da AR:

1. Informe o número do chamado do credenciamento no Movidesk. O aplicativo lê do chamado: nome da AR, responsável legal, endereço, modelo e serial do leitor biométrico e da webcam. Campos que não forem encontrados aparecem para preenchimento.
2. Confira os campos e execute.
3. O pacote `AUD PRE OP. AR <NOME>` sobe para o Drive em `ARs EXTERNAS / AUDITORIA PRE OPERACIONAL`, com prints, Controle de Serviço e o inventário (Anexo XIII). A assinatura do Responsável Técnico segue pela fila normal; a do gestor da AR fica em branco.

## Pré-autorizar programas

Aba própria. Serve para que o AGR, sem senha de administrador, abra um programa que pediria elevação (UAC).

1. Escolha o executável (`.exe`);
2. Informe o nome que aparecerá no atalho;
3. Informe o Responsável Técnico e a senha de execução;
4. Clique em pré-autorizar. O aplicativo marca o executável para rodar sem pedir elevação e libera a pasta do programa para o AGR gravar.

Se o programa continuar pedindo senha (caso de programas que pedem elevação por conta própria, como o Veyon Configurator), use **"Ainda pede senha?"**. O modo administrador cria uma tarefa agendada que abre o programa como SYSTEM na tela do AGR. O executável é conferido pelo hash SHA-256 a cada abertura; se o programa for atualizado, é preciso pré-autorizar de novo. Esse modo leva cerca de 10 segundos para abrir o programa e não serve para programas que guardam dados no perfil do usuário.

## Atualização automática

Aba própria. Para programas cujo atualizador pede UAC a cada versão (por exemplo, o atualizador da Alterdata). O técnico informa a pasta onde o instalador aparece e o fornecedor que assina o instalador. O agente passa a executar como SYSTEM os instaladores daquela pasta que tenham assinatura válida daquele fornecedor, uma vez por arquivo.

## Arquivos gerados na máquina

| Arquivo | Onde |
|---|---|
| Pasta de evidências `PRINTS <AGR> (<marca modelo - CPU>)` | Área de trabalho do técnico, compactada em ZIP e enviada ao Drive |
| Log da execução | `log_execucao.txt` na pasta do SynConfig e na pasta de evidências |
| Dados da máquina | `C:\ProgramData\SyngularID\maquina.json` |

## Logs

Para investigar uma configuração, procure no `log_execucao.txt` pelo nome da etapa (por exemplo, "BitLocker", "Extensao", "ClickUp"). O log também é enviado ao servidor no fim da configuração e pode ser puxado pelo painel com a ação **Puxar log do agente**.
