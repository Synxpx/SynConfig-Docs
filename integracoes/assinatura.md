# Assinatura do Controle de Serviço

Atualizado em 04/12/2026

## Visão geral

Todo Controle de Serviço precisa sair assinado pelo Responsável Técnico da AR. O Responsável Técnico usa um certificado A3 ICP-Brasil guardado em nuvem, no KMS da BRy (PSC Syngular). O certificado nunca sai do KMS: quem assina recebe só o resultado da operação com a chave privada.

**Tipo de integração:** não oficial. O servidor usa o módulo PKCS#11 do Syngular App Desktop (BRy), num contêiner com tela virtual.

Hoje a assinatura é feita no servidor, sem ninguém clicar nada, por um caminho que o fornecedor não previu para servidor: o **módulo PKCS#11 do Syngular App Desktop** (BRy), rodando dentro de um contêiner Linux com uma tela virtual. Este guia explica esse caminho em detalhe, porque ele tem três exigências fora do comum, e mostra a troca prevista para a API do BRy Hub.

O fluxo tem 4 etapas:

1. **Pré-autorização** — cada Responsável Técnico autoriza, uma vez por semana, o uso do certificado naquele contêiner.
2. **Entrada na fila** — a máquina gera o PDF do Controle e o envia ao servidor.
3. **Assinatura** — o worker da fila assina o PDF com o certificado do Responsável Técnico da AR.
4. **Publicação** — o PDF assinado vai para o Google Drive e para o Docnuvem.

## O que é o PKCS#11 e por que ele é usado aqui

PKCS#11 é a interface padrão para conversar com token e cartão criptográfico. Um programa carrega uma biblioteca do fabricante (no Linux, um `.so`) e pede operações por funções padronizadas: `C_Initialize`, `C_OpenSession`, `C_Login`, `C_FindObjects`, `C_Sign` e outras. O programa não precisa saber se a chave está num token USB ou num servidor remoto.

A BRy distribui, junto com o Syngular App Desktop, o módulo `libbrykmspkcs11.so`. Para quem chama, ele se comporta como um token: lista um slot por certificado cadastrado, aceita login e assina. Por dentro, ele fala com o KMS na nuvem.

Quando o Responsável Técnico pré-autoriza o certificado no aplicativo, o KMS emite uma autorização com prazo para aquele **usuário naquela máquina**. Enquanto ela vale, o `C_Login` com PIN nulo passa sem abrir janela e o `C_Sign` responde em cerca de 0,2 s. É isso que permite assinar sem o Responsável Técnico presente.

Esse caminho foi escolhido em ago/2026 porque era o único disponível: a API REST do KMS respondia `BRyKMS_119` (cadastro incompleto) para a nossa conta, e o Responsável Técnico não pode ficar assinando documento por documento.

## As três exigências do módulo

Foram descobertas testando, e o assinador não funciona sem elas.

| # | Exigência | O que acontece sem ela |
|---|---|---|
| 1 | `C_Initialize` com a opção `CKF_OS_LOCKING_OK` (biblioteca carregada em modo multithread) | `C_SignInit` falha. O módulo fala com a nuvem numa thread própria. |
| 2 | Mecanismo `CKM_RSA_PKCS`, e só ele | Qualquer outro (`CKM_SHA256_RSA_PKCS`, `CKM_RSA_X_509`, PSS) devolve `CKR_MECHANISM_INVALID`. Por isso o hash SHA-256 é calculado pelo assinador, que monta o `DigestInfo` ASN.1 e entrega ao módulo só para cifrar com a chave privada. |
| 3 | Variável `DISPLAY` apontando para um servidor gráfico | Com o certificado pré-autorizado o módulo não mostra nada. Mesmo assim, com `DISPLAY` vazio ele derruba o processo (falha de segmentação) em vez de devolver erro. |

Também não se deve chamar `C_GetMechanismList`: a chamada deixa o módulo em estado inválido. O problema se reproduz com o `pkcs11-tool` do OpenSC, então não é do nosso código.

## Como a assinatura funciona no Linux

O Syngular App Desktop é distribuído para Windows e Linux. No servidor, ele roda num contêiner Ubuntu 24.04 (`synconfig-kms`), instalado pelo pacote `SyngularAppDesktop.deb`. Ninguém opera esse aplicativo para assinar: quem assina é um programa nosso (`assinador`) que carrega a biblioteca PKCS#11 que vem dentro do pacote, `libbrykmspkcs11.so`. O aplicativo gráfico só é aberto quando um Responsável Técnico precisa cadastrar o certificado ou renovar a pré-autorização.

### Processos do contêiner

| Processo | Usuário | Função |
|---|---|---|
| `Xvfb :1` (1280x800) | root | Servidor gráfico virtual. A biblioteca PKCS#11 exige uma conexão X ativa, mesmo sem mostrar nada (ver exigência 3). |
| `openbox` | `rt` | Gerenciador de janelas da tela virtual, sem botão de minimizar. |
| `brykmspocket` | `rt` | O Syngular App Desktop. Mantém a conta do KMS e é onde a pré-autorização é feita. |
| `painel.py` | root | Página de login da porta 6081, por onde o Responsável Técnico abre a tela. |
| `trabalhador.py` | `rt` | Worker da fila: busca os documentos na API, chama o assinador e devolve o resultado. |
| `x11vnc` + `websockify` (noVNC) | root | Sobem só quando alguém abre a tela pela página; caem ao fechar. |

O worker e o aplicativo rodam como `rt` (uid 1500) porque a pré-autorização e o banco do KMS ficam em `/home/rt/.bry`. Rodando como root, a biblioteca procura em `/root/.bry`, não encontra a pré-autorização e fica aguardando credencial até o tempo limite.

### Inicialização (`iniciar.sh`)

1. Sobe o `Xvfb :1` e espera o socket `/tmp/.X11-unix/X1` existir;
2. Sobe o `openbox` e o `brykmspocket` no display `:1`, como `rt`;
3. Sobe o `painel.py` (porta 6081);
4. Sobe o `trabalhador.py` como `rt`, com `DISPLAY=:1`, o endereço da API e a chave administrativa;
5. Entra no laço de supervisão, a cada 20 segundos:
   - se o `Xvfb` caiu, apaga o socket órfão, sobe de novo e reinicia o `brykmspocket` no display novo;
   - se o `brykmspocket` caiu, sobe de novo;
   - se a tela foi pedida (`/tmp/tela_pedida`) e o `x11vnc` caiu, sobe de novo;
   - com a tela fechada, encerra janelas de erro do aplicativo (`brykmspocket --gui`) abertas há mais de 5 minutos.

### Ciclo do worker (`trabalhador.py`)

A cada 20 segundos, e sem pausa enquanto houver fila:

1. Lê o banco do KMS (`/home/rt/.bry/cloud/kms/db.db`, somente leitura): tabela `chave_usuario` (certificados cadastrados) e `token_assinatura` (validade de cada pré-autorização);
2. Roda `assinador --estado`, que faz uma assinatura de teste, e envia o resultado e as validades para `POST /api/assinatura/estado`. É daí que saem os avisos de vencimento no painel e no SynConfig;
3. Busca até 5 documentos em `GET /api/assinatura/pendentes`;
4. Para cada documento, grava o PDF em `/tmp` e roda `assinador <entrada.pdf> <saida.pdf> <AR> <Responsável Técnico>`, com tempo limite de 300 segundos;
5. Devolve o PDF assinado, ou a mensagem de erro, em `POST /api/assinatura/{id}/resultado`.

O assinador roda num grupo de processos próprio. Se passar do tempo limite, o worker encerra o grupo inteiro, o que fecha junto qualquer janela de erro que o aplicativo tenha aberto. O worker não guarda estado: a fila fica no banco da API.

### Dentro do assinador: sequência PKCS#11

O `assinador` é .NET 8 (`AssinadorCli`), com Pkcs11Interop para a interface PKCS#11 e iText 7 para o PDF.

| # | Chamada | O que faz |
|---|---|---|
| 1 | `C_Initialize` com `CKF_OS_LOCKING_OK` | Carrega `/usr/local/lib/libbrykmspkcs11.so` em modo multithread |
| 2 | `C_GetSlotList` (só com token presente) | Um slot por certificado cadastrado no aplicativo |
| 3 | `C_OpenSession` (leitura) + `C_FindObjects` (`CKO_CERTIFICATE`) + `C_GetAttributeValue` (`CKA_VALUE`) | Lê o certificado de cada slot e escolhe o do Responsável Técnico do documento, pelo nome do titular (o CN no formato ICP-Brasil `NOME:CPF`) |
| 4 | — | Confere se o titular do certificado é o Responsável Técnico do documento. Se não for, recusa sem assinar (código 5). |
| 5 | Assinatura de teste (passos 8 a 10 sobre um hash fixo) | Confirma que a pré-autorização vale antes de mexer no PDF (código 3 se não valer) |
| 6 | — | Localiza a célula "Assinatura responsável técnico" no PDF (código 4 se não achar) |
| 7 | — | Abre o PDF em modo de acréscimo, desenha o carimbo visível e calcula o SHA-256 dos intervalos assinados; monta o `DigestInfo` (prefixo ASN.1 do SHA-256 + hash) |
| 8 | `C_OpenSession` (leitura e escrita) + `C_Login(CKU_USER, PIN nulo)` | Com a pré-autorização válida, o login passa sem PIN e sem janela |
| 9 | `C_FindObjects` (`CKO_PRIVATE_KEY`) | Localiza a chave privada do slot |
| 10 | `C_SignInit(CKM_RSA_PKCS)` + `C_Sign(DigestInfo)` | A biblioteca envia a operação ao KMS da BRy e devolve a assinatura RSA (cerca de 0,2 s; 0,8 s contando a abertura) |
| 11 | `C_Logout` | Fecha a sessão |
| 12 | — | Monta a assinatura CMS (CAdES) com a cadeia da AC (`ac-syngularid-multipla.p7b`) e grava no PDF (PAdES) |

A chave privada não sai do KMS em nenhum momento: a biblioteca envia o `DigestInfo` e recebe só o resultado da operação.

O certificado é escolhido pelo nome do Responsável Técnico informado no documento. O `cofre.json` (ver "Qual certificado assina cada AR") só é usado quando o documento chega sem Responsável Técnico.

### Códigos de saída do assinador

| Código | Significado |
|---|---|
| 0 | Assinado (ou, com `--estado`, pré-autorização válida) |
| 2 | Parâmetros inválidos |
| 3 | Não é possível assinar agora: pré-autorização vencida ou KMS indisponível |
| 4 | Célula de assinatura não localizada no PDF |
| 5 | O certificado disponível não é do Responsável Técnico do documento; nada foi assinado |

### Onde entra uma pessoa

Só na pré-autorização (Etapa 1). O Responsável Técnico entra na página 6081, abre a tela virtual pelo navegador (noVNC), usa o Syngular App Desktop para autorizar o certificado e fecha a tela. A partir daí, durante a validade (1 semana no Linux), a assinatura acontece sem interação.

## O contêiner `synconfig-kms`

| Item | Valor | Por quê |
|---|---|---|
| Imagem | `synconfig-kms:4.0.7` (Ubuntu + Syngular App Desktop 4.0.7) | Traz o `libbrykmspkcs11.so` e o aplicativo onde o Responsável Técnico pré-autoriza |
| `hostname` | fixo: `syngular-assinador` | A pré-autorização vale por usuário + máquina. Se o nome mudar, todas morrem. |
| `machine-id` | fixo, versionado em `servidor/assinador-kms/machine-id` | Mesmo motivo do hostname |
| Tela virtual | Xvfb em `:1`, sempre ligado | Exigência 3 |
| Acesso à tela | x11vnc + noVNC, atrás da página de login na porta 6081 | É por onde o Responsável Técnico abre o aplicativo para pré-autorizar |
| Estado do KMS | `/home/rt/.bry` (volume `kms_dados`) | Certificados cadastrados e pré-autorizações. Apagar o volume obriga todos os Responsáveis Técnicos a se cadastrarem de novo. |
| Assinador | `/opt/assinador` (bind mount de `~/synconfig-kms/assinador`) | Atualiza trocando os arquivos, sem reconstruir a imagem |
| Worker | `trabalhador.py` | Busca a fila na API e chama o assinador |
| Limite de processos | `pids_limit: 400` | Ver "Falhas conhecidas" |

O `iniciar.sh` mantém o Xvfb e o x11vnc de pé e fecha janelas de erro do aplicativo que fiquem abertas mais de 5 minutos com a tela fechada.

## Etapa 1 — Pré-autorização do Responsável Técnico

⚠ No Linux a pré-autorização do aplicativo dura **1 semana**. No Windows dura 1 mês, mas o contêiner é Linux.

| Ambiente | URL |
|---|---|
| Internet | `https://synconfig.taildc1e0c.ts.net:10000/` |

1. Acesse a página e entre com o login de Responsável Técnico (cada Responsável Técnico tem o seu; senhas guardadas só como hash PBKDF2 em `~/synconfig-kms/cofre/usuarios.json`);
2. Clique em **"Abrir tela"**. O aplicativo da BRy aparece no navegador;
3. Na primeira vez, clique em **"Adicionar usuário"** e entre com a conta do Responsável Técnico no app;
4. Autorize o certificado conforme o aplicativo pedir;
5. Feche a tela. Ela também fecha sozinha após 15 minutos sem uso.

A página mostra até quando cada pré-autorização vale, lendo a tabela `token_assinatura` do banco do KMS (`/home/rt/.bry/cloud/kms/db.db`). O worker envia esse prazo à API a cada ciclo, e o aviso de vencimento aparece no painel e na tela do SynConfig.

Proteções da página: 5 senhas erradas do mesmo IP bloqueiam por 15 minutos; o noVNC passa pela mesma origem e pelo mesmo login (a porta 6080 só escuta em `127.0.0.1`).

## Qual certificado assina cada AR

O arquivo `~/synconfig-kms/cofre/cofre.json` liga cada AR ao seu Responsável Técnico:

```json
{
  "padrao": "<codigo da AR usada quando nenhuma casar>",
  "ars": {
    "<CODIGO DA AR>": {
      "rt": "<NOME DO RESPONSÁVEL TÉCNICO>",
      "tipo": "pkcs11",
      "modulo": "/usr/local/lib/libbrykmspkcs11.so",
      "identificador": "<rótulo do certificado no KMS>"
    }
  }
}
```

| Campo | Obrigatório | Descrição |
|---|---|---|
| `rt` | Sim | Nome do Responsável Técnico, como aparece no carimbo |
| `tipo` | Sim | `pkcs11` (KMS), `a1` (arquivo `.pfx`) ou `csp` (Windows) |
| `modulo` | Para `pkcs11` | Caminho do `.so` |
| `identificador` | Para `pkcs11` com mais de um Responsável Técnico | Rótulo do certificado, o mesmo que aparece no aplicativo e na página 6081. Sem ele, com dois Responsáveis Técnicos cadastrados, o assinador recusa: pegar o primeiro slot da lista poderia assinar com o Responsável Técnico errado. |
| `arquivo` / `senha_env` | Para `a1` | Nome do `.pfx` e **nome** da variável de ambiente com a senha. A senha nunca vai no JSON. |

O arquivo precisa ser legível pelo usuário `rt` do contêiner (uid 1500).

## Etapa 2 — Entrada na fila

Ao fim da configuração (ou quando o painel pede um Controle), a máquina converte o DOCX em PDF e envia:

`POST https://synconfig.taildc1e0c.ts.net/api/assinatura/enviar`

O servidor grava o documento na tabela `assinaturas` com status `pendente`, junto com a AR, o Responsável Técnico, a máquina e o tipo de Controle.

## Etapa 3 — Assinatura

O worker busca o documento na fila e chama o assinador, que assina pelo módulo PKCS#11. O passo a passo completo está em [Como a assinatura funciona no Linux](#como-a-assinatura-funciona-no-linux).

### Formato da assinatura

| Item | Valor |
|---|---|
| Padrão | PAdES (assinatura embutida no PDF), contêiner CAdES |
| Algoritmo | RSA com SHA-256 |
| Cadeia | Embutida, 4 certificados até a raiz ICP-Brasil |
| Carimbo do tempo | Não há. Ver "Próximos passos". |
| Arquivo separado (`.p7s`) | Não é gerado |

Conferir o estado do assinador no servidor:

```
docker exec -u rt -e DISPLAY=:1 synconfig-kms \
  sh -c "cd /opt/assinador && COFRE=/opt/synconfig/cofre ./assinador --estado"
```

A resposta esperada é `situacao : OK - pre-autorizacao valida`.

## Etapa 4 — Publicação

Assinado, o documento segue por duas filas independentes na API:

- **Google Drive**: grava na pasta da máquina. Uma rotina remove a segunda via quando a máquina e o servidor sobem o mesmo arquivo com grafias diferentes. Ver [Google Drive](google-drive.md).
- **Docnuvem**: anexa em `<AR> / MANUTENÇÃO DE EQUIPAMENTOS - TI / <ano> / <tipo de Controle>`. Ver [Docnuvem](docnuvem.md).

A fila pode ser pausada e retomada pelo painel (`POST /api/assinatura/fila/pausar` e `/retomar`).

## Falhas conhecidas

| Sintoma | Causa | O que fazer |
|---|---|---|
| Painel diz "pré-autorização vencida", mas a página 6081 mostra válida | O assinador traduz qualquer `CKR_DEVICE_ERROR` como vencimento | Conferir a tabela `token_assinatura` antes de pedir ao Responsável Técnico para renovar; ver o log do worker |
| `assinador nao respondeu em 120s` repetido e a tela não abre ("Failed to connect to server") | Janelas de erro do aplicativo acumularam até o limite de processos do contêiner (caso de 17/08/2026, recusa `BRyKMS_214`) | Corrigido: o worker mata o grupo de processos no tempo limite e uma rotina periódica fecha as janelas de erro antigas. Se voltar, reiniciar o contêiner. |
| Tela preta na página 6081 | Janela minimizada, sem barra de tarefas para trazer de volta | Botão **"Trazer a janela de volta"** na página |
| Documento abre como válido em um validador e com cadeia incompleta em outro | Cadeia não embutida (versões antigas) | Corrigido em 02/09/2026 |
| Todo Responsável Técnico precisou pré-autorizar de novo sem motivo aparente | Hostname ou `machine-id` do contêiner mudaram | Nunca alterar os dois; publicar com `./servidor/publicar_assinador.sh` |

## Próximos passos: BRy Hub com Certificado de Atributo

Combinado com a BRy em 23/10/2026 (Estratégia 4). O caminho PKCS#11 com tela virtual será trocado pela API do **BRy Hub**, usando o **Certificado de Atributo** do PSC. Isso elimina a renovação semanal, o Xvfb e o noVNC, e acrescenta o carimbo do tempo (perfil `ADRT`).

| Etapa | Chamada | Frequência |
|---|---|---|
| Criar o Certificado de Atributo | `POST https://psc.syngularid.com.br/v0/oauth/ca_authorize` | 1 vez por Responsável Técnico |
| Autorização por QR Code no app Syn | `GET .../v0/oauth/ca_authorize?response_type=code&identifier=...` | 1 vez por Responsável Técnico; vale até o certificado vencer |
| Token de sessão de assinatura | `POST .../v0/oauth/pwd_authorize` | Renovado pelo servidor antes de vencer (máximo 7 dias) |
| Token do Hub | `POST https://cloud.bry.com.br/token-service/jwt` | Cache de cerca de 48 h |
| Assinar o PDF | `POST https://hub2.bry.com.br/fw/v1/pdf/kms/lote/assinaturas` com `kms_type: PSC` | Por documento |

Estado em 03/12/2026: o código está no servidor (rotas `/api/synnuvem/*`), apontando para homologação. Falta o teste com um Responsável Técnico real (CPF, autorização no app e PIN) e ligar na fila no lugar do contêiner `synconfig-kms`.

O PIN do Responsável Técnico, necessário para renovar o token sem o Responsável Técnico presente, fica cifrado no banco (tabela `synnuvem_tokens`), nunca em log.
