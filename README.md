# SynConfig — infraestrutura e integração de assinatura

Descrição técnica do sistema que provisiona e monitora as máquinas de Autoridade de Registro, preparada para subsidiar a análise de custos de hospedagem em AWS.

Versao 1.0 | 01/09/2026 | Frota hoje: 219 maquinas | Projetada: aproximadamente 3.000

---

## Resumo

*O que o sistema faz e por que existe um servidor central.*

O SynConfig configura máquinas de Autoridade de Registro dentro das exigências do DOC-ICP-03.01: cria e endurece as contas dos Agentes de Registro, aplica política de senha e bloqueio, liga o BitLocker e guarda a chave de recuperação, coleta o inventário de hardware e software da máquina e gera o Controle de Serviço assinado que comprova a instalação.

A parte instalada na máquina é um aplicativo desktop mais um agente que roda como serviço. O servidor central existe por três motivos que a máquina sozinha não resolve: guardar a chave do BitLocker e o inventário fora da máquina que eles descrevem; permitir ação remota e acompanhamento da frota sem depender de alguém no local; e **assinar** o Controle de Serviço com o certificado A3 em nuvem do Responsável Técnico — o que exige um ambiente com o módulo criptográfico da BRy instalado e pré-autorizado.

| Indicador | Valor |
|---|---|
| Máquinas registradas | 218 |

Os números acima descrevem a operação de hoje, e é preciso dizer de imediato que **não é para eles que se deve dimensionar**. A frota projetada é de aproximadamente **3.000 máquinas** — quatorze vezes a atual. O que hoje cabe com folga no host do piloto deixa de caber, e por um motivo específico que a seção Dimensionamento detalha: o agente consulta o servidor a cada quinze segundos, e esse intervalo, multiplicado por 3.000, vira duzentas requisições por segundo contínuas.

Há, então, três coisas distintas encarecendo esta arquitetura, e vale separá-las desde já porque cada uma tem um remédio diferente:

- **O volume de dados não é problema** e provavelmente nunca será. São 20 MB para 218 máquinas; mesmo em 3.000 a base fica na casa das centenas de megabytes.
- **A taxa de requisição é problema**, e é consequência de uma decisão de projeto — sondagem periódica — que tem alternativa já construída e descrita adiante.
- **A distribuição dos binários é o maior item de saída de rede**: cada agente pesa 65,6 MB, e atualizar a frota inteira move perto de 200 GB.

Some-se a isso uma restrição de identidade de máquina, imposta pelo módulo de assinatura e detalhada em Restrições de arquitetura, que impede o uso dos padrões de computação elástica que normalmente baratearam esse tipo de carga.

## O que o sistema faz

*Escopo funcional, para situar o que a infraestrutura precisa sustentar.*

O SynConfig tem duas metades. Na máquina roda um aplicativo de configuração, operado pelo técnico uma vez, e um agente que fica como serviço do Windows. No servidor ficam a API, o painel e o assinador. O que segue é o que o conjunto entrega.

### Configuração da máquina

Executada uma vez por máquina, pelo técnico. Cria a conta do Agente de Registro no padrão exigido, garante que exista uma única conta administradora e que o Agente não seja uma delas, e aplica política de senha, de bloqueio de conta, de auditoria e de proteção de tela — esta última em todos os perfis de usuário, inclusive no perfil modelo que contas futuras herdam.

Liga o BitLocker, guarda a chave de recuperação no servidor e a imprime para o arquivo físico. Instala e configura os componentes de operação: leitor biométrico, driver do token criptográfico e acesso remoto assistido. Ao final, gera o Controle de Serviço assinado.

### Inventário e identidade da máquina

O agente coleta identificação de hardware — fabricante, modelo, número de série, processador, discos, interfaces de rede, placa-mãe — e os periféricos conectados, com atenção ao leitor biométrico e à câmera, que são itens auditados.

A identidade da máquina é assunto mais delicado do que parece: parte relevante do parque tem BIOS que devolve número de série genérico, do tipo `To be filled by O.E.M.`. Nesses casos o agente se identifica pelo nome de rede, e o servidor corrobora com endereço MAC, disco e placa-mãe para não confundir duas máquinas homônimas. Troca de peça e formatação são detectadas e registradas como evento, nunca sobrescritas em silêncio.

### Software instalado

Uma vez por dia o agente lista os programas instalados e envia ao servidor, que compara com a leitura anterior e registra o que entrou e o que saiu — hoje cerca de 36 programas por máquina. Serve a dois propósitos: manter a base do que existe no parque e sustentar o Controle de Serviço de instalação ou remoção de programas, que precisa dizer exatamente o que foi mexido.

### Controle de Serviço

É o documento que comprova formalmente cada intervenção. Existe em tipos distintos, conforme a natureza do serviço, e é gerado pelo painel a partir do que o agente reportou — não de digitação. Depois de assinado com o certificado do Responsável Técnico, vai para o repositório de arquivos e é anexado ao sistema de documentos.

| Tipo de Controle | Emitidos até 01/09/2026 |
|---|---|
| Configuração de máquina | 94 |
| Instalação de programas | 29 |
| Remoção de programas | 26 |
| Limpeza de disco | 1 |
| **Total assinado** | **150** |

### Acompanhamento e ação remota

O agente reporta estado a cada trinta minutos: se as políticas continuam aplicadas, se o BitLocker segue ligado, se alguma conta virou administradora da máquina, espaço em disco, quedas de rede. Quando encontra desvio, corrige e informa que corrigiu — a máquina não fica esperando alguém perceber.

Pelo painel é possível agir sobre uma máquina ou sobre um lote: desbloquear conta, redefinir senha do Agente, forçar um ciclo de conformidade, liberar espaço, reaplicar a configuração de acesso remoto, gerar Controle de Serviço, desconfigurar a máquina. Cada ação fica registrada com quem pediu, de onde e o que respondeu.

### Trilha de auditoria

Toda ação com efeito sobre uma máquina ou sobre dado sensível é registrada: usuário, endereço de origem, rota, tipo de chave usada, parâmetros e resultado. É a trilha que sustenta a operação perante auditoria, e é também a tabela que mais cresce.

### Atualização da própria frota

Agente e aplicativo se atualizam sozinhos a partir de um manifesto publicado pelo servidor. Sem isso, corrigir um defeito exigiria visitar cada máquina. Com isso, uma publicação alcança o parque inteiro — o que também significa que uma publicação ruim alcança o parque inteiro, e por isso ela é feita com verificação prévia e possibilidade de reversão.

## Ambiente atual

*Onde a infraestrutura roda hoje, antes de qualquer migração.*

Hoje **não há nada em AWS**. O piloto roda numa máquina física própria, sobre Docker. A pergunta sobre qual ambiente AWS receberá a infraestrutura não tem resposta ainda porque o ambiente não existe — é o que se pretende dimensionar aqui. A proposta de como ele deveria ser está em Ambiente AWS pretendido; esta seção descreve o ponto de partida.

| Item | Valor medido |
|---|---|
| Sistema operacional | Ubuntu 24.04.4 LTS · kernel 6.8.0-138 |
| Processador | Intel Core i5-6400 @ 2,70 GHz — 4 vCPU |
| Memória | 7,7 GiB — 2,9 GiB em uso, 4,8 GiB disponíveis |
| Disco | 457 GB — 45 GB usados (11%) |
| Carga média | 0,74 / 0,90 / 0,93 (1, 5 e 15 min) |
| Runtime | Docker · 5 containers ativos |
| Banco | PostgreSQL no host (fora de container) |
| Exposição | Tailscale Funnel (HTTPS público, sem IP fixo) |

Convém situar o que esse ambiente é: um **piloto**, montado para validar o produto em operação real antes de definir a infraestrutura definitiva. Ele cumpriu esse papel — as 218 máquinas em 22 Autoridades de Registro são operação de verdade, não simulação, e é dessa operação que saem todos os números deste documento.

O que ele não é: base de dimensionamento. O host opera a cerca de um quinto da capacidade porque a frota atual é 7% da projetada. Os valores medidos aqui servem para estabelecer *consumo por máquina* e o formato da carga — e é assim que devem ser lidos nas seções seguintes.

## Componentes

*O que precisa ser hospedado, com o consumo real de cada peça.*

| Componente | Função | Memória | CPU |
|---|---|---|---|
| synconfig-api | API REST em FastAPI. 83 endpoints, 8.082 linhas. Atende agentes, painel e o aplicativo da máquina. | 965 MiB | 2,5% |
| synconfig-kms | Assinador. Contém o módulo PKCS#11 da BRy e assina o Controle de Serviço. | 362 MiB teto de 1 GiB | <0,1% |
| synconfig-panel | Painel web usado pela operação e pelo time técnico. | 69 MiB | 0,0% |
| synconfig-redis | Cache compartilhado entre os workers e barramento do tempo real (WebSocket). | 14 MiB | 1,2% |
| postgresql | Banco. Roda no host, não em container. | — base de 20 MB | — |
| portainer | Administração dos containers. Conveniência operacional, não é requisito. | 92 MiB | 0,0% |

Somados, os containers ocupam cerca de 1,5 GiB. As imagens ocupam 5,9 GB em disco e os volumes nomeados, 459 MB. Há ainda 23 GB de cache de build, que é descartável e não deve entrar em nenhum cálculo de armazenamento.

## Assinatura com o KMS da BRy

*A parte da arquitetura que toca diretamente o produto da BRy.*

O Controle de Serviço é o documento que comprova a configuração de cada máquina. Ele é gerado pelo painel, assinado com o certificado A3 em nuvem do Responsável Técnico e devolvido ao fluxo — vai para o Google Drive e é anexado automaticamente ao sistema de documentos. São quatro RTs cadastrados e 149 documentos assinados até aqui.

A assinatura acontece dentro de um container dedicado, o único ponto do sistema com acesso à chave. Um processo trabalhador roda em ciclo de 20 segundos: reporta ao servidor se consegue assinar e até quando vale a pré-autorização, busca os documentos pendentes, assina e devolve. Ele não guarda estado — a fila vive no banco. Se o container cair, os documentos ficam esperando e nada se perde.

### Comportamento observado do módulo

Três características do módulo PKCS#11 moldaram o desenho do container e valem registro, porque qualquer migração precisa reproduzi-las:

- **Com pré-autorização válida, a assinatura é silenciosa e rápida** — cerca de 0,2 segundo, sem interação.
- **Com `DISPLAY` vazio, o processo termina em segfault** em vez de retornar erro. O container mantém um Xvfb permanente e o vigia; sem essa vigilância a assinatura já ficou parada por horas com o container ainda reportando estado saudável.
- **A pré-autorização no Linux dura uma semana.** Cada RT a renova por uma página web publicada para esse fim, já que os RTs não estão na rede interna.

O estado do KMS — certificados cadastrados e pré-autorizações ativas — fica em `~/.bry`, montado como volume nomeado. Perder esse volume obriga todos os RTs a se recadastrarem.

## Restrições de arquitetura

*O que precisa ser respeitado antes de escolher qualquer serviço AWS.*

Estas três restrições eliminam os padrões de hospedagem que normalmente barateiam esse tipo de carga. Vale considerá-las antes da precificação, e não depois.

Uma ressalva que muda a leitura de todas elas: **as três decorrem do caminho de integração usado hoje**, que é o cliente desktop com módulo PKCS#11. Nenhuma é inerente ao problema de assinar um PDF. A seção Caminho alternativo trata disso, e é provavelmente a decisão de maior impacto sobre o custo final.

> **RESTRIÇÃO 1 — BLOQUEANTE**
> **A pré-autorização vale por usuário *e* máquina**
> A autorização concedida por cada RT é vinculada à identidade da máquina — na prática, ao `hostname` e ao `/etc/machine-id`. Se qualquer um dos dois mudar, a autorização morre e **todos os RTs precisam se recadastrar**, sem sinal claro do motivo. Por isso o container fixa o hostname e monta um `machine-id` versionado.
> A consequência para a AWS é direta: o componente de assinatura **não pode** rodar em auto scaling group com instâncias recicláveis, em Fargate com tarefa efêmera, nem em spot com substituição automática. Ele precisa de um host estável e de longa duração, com identidade preservada entre reinícios. Se a migração exigir recriar a instância, é preciso planejar a rematrícula dos quatro RTs como parte da janela.

> **RESTRIÇÃO 2 — BLOQUEANTE**
> **Assinatura exige servidor gráfico**
> O módulo depende de um `DISPLAY` válido mesmo quando não exibe nada. Isso descarta ambientes de execução sem processo de longa duração — funções serverless, por exemplo — e obriga a manter Xvfb ativo e supervisionado no mesmo contêiner do módulo.

> **RESTRIÇÃO 3 — OPERACIONAL**
> **Renovação semanal depende de acesso externo dos RTs**
> A página de renovação precisa estar acessível aos Responsáveis Técnicos, que não estão na rede interna. Hoje ela é publicada por HTTPS em porta dedicada, atrás de autenticação com bloqueio por tentativas. Qualquer topologia nova precisa preservar esse acesso, ou a assinatura para em no máximo sete dias.

Fora o assinador, o restante do sistema não tem restrição de afinidade: API, painel, Redis e banco são reinicializáveis e migráveis sem cerimônia. Se a análise apontar economia em separar as duas coisas — o assinador em instância fixa, o resto em serviços gerenciados —, do lado da aplicação não há impedimento.

## Caminho alternativo: assinar pela API

*Como as três restrições deixam de existir, e o que isso depende da BRy.*

Tudo que a seção anterior descreve — hostname fixo, `machine-id` versionado, servidor gráfico permanente, renovação semanal por quatro pessoas — existe porque a assinatura é feita hoje pelo **cliente desktop** com módulo PKCS#11. É a integração que estava disponível quando o fluxo foi construído, e ela funciona: 149 documentos assinados, cerca de 0,2 segundo por assinatura.

Se a assinatura puder ser feita pela **API do SynNuvem**, o desenho muda substancialmente. Do nosso lado, o trabalhador já é o ponto único que fala com o assinador: ele busca pendentes, assina e devolve. Trocar a chamada local por uma chamada HTTP é uma alteração contida, sem mexer no restante do sistema.

### O que muda em cada restrição

| Restrição | Com cliente desktop (hoje) | Com API |
|---|---|---|
| Vínculo de máquina | Instância fixa e de longa duração. Sem auto scaling, sem spot, sem tarefa efêmera. | Deixa de existir. Compute descartável e elástico passa a ser viável. |
| Servidor gráfico | Xvfb permanente e supervisionado no mesmo contêiner. | Deixa de existir. Chamada HTTP não precisa de `DISPLAY`. |
| Renovação semanal | Página pública dedicada; quatro RTs renovam a cada sete dias. | Deixa de existir, junto com a porta pública que a serve. |
| Container do assinador | 362 MiB, teto de 1 GiB, sempre de pé. | Dispensável. A assinatura vira uma chamada da própria API. |

> **PEDIDO CONCRETO**
> Para avaliar esse caminho precisamos de **chave de API do SynNuvem e o acesso correspondente**, além da documentação de integração. Com isso conseguimos estimar o esforço de migração e comparar as duas arquiteturas com números, em vez de no plano das intenções.
> Vale antecipar a pergunta que provavelmente surge na análise: nesse cenário, o dimensionamento cai para o que a aplicação sozinha consome — cerca de 1 GiB de memória e menos de uma vCPU — e a instância deixa de precisar ser fixa. É o item de maior efeito sobre o custo em toda esta análise.

Uma observação de método: as duas arquiteturas não são excludentes no tempo. O caminho atual pode continuar em produção enquanto o outro é validado, porque a fila é a mesma e o ponto de troca é único.

## Por que a infraestrutura precisa ser robusta

*O argumento apoiado no que foi medido, não em previsão.*

Sistema de apoio interno costuma tolerar indisponibilidade: espera-se e refaz-se. Este não se enquadra nisso, por quatro razões que se somam.

### 1. A carga não é a média, é o pico

A operação não distribui trabalho ao longo do mês. Ela se concentra, e a concentração é medível:

| Atividade | Média diária | Pico medido | Fator |
|---|---|---|---|
| Máquinas configuradas | 7,1 | 17 | 2,4× |
| Controles assinados | 8,8 | 18 | 2,0× |
| **Eventos de auditoria** | 1.168 | **9.556** | **8,2×** |

O último número é o que importa. Auditoria não acontece em ritmo constante: acontece em janela, e nessa janela tudo é puxado ao mesmo tempo — relatórios, inventários, evidências, Controles de Serviço em lote. Oito vezes a média foi o que se mediu com 219 máquinas e uma operação ainda pequena. Dimensionar pela média é garantir lentidão exatamente no dia em que o sistema precisa responder.

### 2. O sistema é o registro, não uma cópia dele

O que o servidor guarda não existe em outro lugar: a chave de recuperação do BitLocker de cada máquina, o inventário de hardware, o histórico de troca de peça, a trilha de quem fez o quê, os Controles de Serviço assinados. Perder isso não significa recalcular, significa perder.

Dois casos ilustram a diferença. Se o servidor cai, a máquina do Agente de Registro continua funcionando — o agente segura o que tem para enviar e reenvia depois. Mas se a chave do BitLocker se perde, a máquina não abre mais, e não existe segunda via.

### 3. Época de auditoria é quando a indisponibilidade custa caro

Fora da janela de auditoria, algumas horas fora do ar significam frota sem monitoramento: incômodo, contornável. Dentro da janela, significa não conseguir emitir o Controle de Serviço que comprova uma intervenção, ou não apresentar a trilha que demonstra conformidade. O prejuízo deixa de ser operacional e passa a ser de conformidade — com a diferença de que não se recupera fazendo hora extra.

É por isso que a assinatura recebe tratamento próprio na arquitetura: é o único componente cuja indisponibilidade impede a operação de produzir a prova de que operou corretamente.

### 4. A escala projetada muda a categoria do problema

O parque cresceu de 1 para 219 máquinas em oito semanas, a um ritmo estável de aproximadamente 37 por semana. O alvo é 3.000.

| Grandeza | Hoje (219) | Projetado (3.000) |
|---|---|---|
| Requisições por segundo, contínuas | 14 | 200 |
| Saída de rede numa atualização de frota | 14 GB | 197 GB |
| Programas catalogados | 6.200 | ≈ 108.000 |
| Eventos de auditoria em pico | 9.556/dia | ordem de 130.000/dia |
| Chaves de BitLocker sob guarda | 219 | 3.000 |

Nenhuma dessas grandezas é grande em termos absolutos, e o ponto não é esse. Com 219 máquinas, uma indisponibilidade é contratempo administrável por uma pessoa. Com 3.000 distribuídas por Autoridades de Registro em todo o país, a mesma indisponibilidade deixa o parque inteiro sem acompanhamento, sem ação remota e sem emissão de documento — e nenhuma dessas máquinas tem como avisar que parou.

Robustez, aqui, não é folga de processador. É plataforma com energia e rede redundantes, memória com correção de erro, cópia de segurança verificável e acesso administrativo que não dependa de alguém estar fisicamente ao lado do equipamento. É esse conjunto que se pretende contratar, e a especificação solicitada deve ser lida como aproximação dele.

## Ambiente AWS pretendido

*Os três servidores, por que são três, e o que cada um precisa.*

A separação em três não vem de preferência de arquitetura. Cada corte resolve um problema concreto que o arranjo do piloto, com tudo numa máquina só, não teria como resolver em operação definitiva.

### Por que o assinador não divide host

É o corte obrigatório, e o motivo está na Restrição 1: a pré-autorização da BRy é vinculada à identidade da máquina. Se o assinador dividisse instância com a aplicação, **toda publicação da API passaria a ser um risco de derrubar a assinatura** — e a recuperação não é reiniciar um serviço, é pedir a quatro Responsáveis Técnicos que se recadastrem. A aplicação é publicada várias vezes por semana; a identidade do assinador precisa ficar parada por anos. São ciclos de vida incompatíveis no mesmo host.

### Por que o banco não divide host

A publicação da aplicação hoje é feita trocando o container por outro. O destino natural disso em nuvem é uma instância descartável, substituída a cada versão. Dado não pode morar em coisa que se substitui. Some-se que o banco guarda chave de recuperação do BitLocker de 218 máquinas e trilha de auditoria sujeita a exigência regulatória: é o ativo que justifica ponto de recuperação no tempo, e não a rotina de `pg_dump` diária que existe hoje.

### Por que a aplicação fica sozinha

Sobra a única peça que é de fato descartável e elástica. Podendo ser substituída sem cerimônia, ela absorve o padrão de publicação que já funciona — sobe a nova, confere, move o tráfego — sem arrastar dado nem identidade junto.

Os portes abaixo consideram a frota projetada de 3.000 máquinas, não a atual. Estão em duas colunas de propósito: a sondagem a cada quinze segundos é o que define o porte da aplicação e do banco, e ela tem substituto já construído. Fechar o porte antes de decidir isso é contratar capacidade para um problema que talvez deixe de existir.

| Servidor | Serviço | Mantendo sondagem 200 req/s | Com tempo real < 5 req/s | Base da escolha |
|---|---|---|---|---|
| **1. Aplicação** API, painel, Redis | EC2 t4g | 2 × large 2 vCPU / 8 GiB | 1 × medium 2 vCPU / 4 GiB | 200 req/s sustentadas, cada uma consultando o banco, não cabem com folga numa instância pequena. Duas instâncias atrás do balanceador também eliminam o ponto único de falha. |
| **2. Banco** PostgreSQL | RDS db.t4g | medium 2 vCPU / 4 GiB | small 2 vCPU / 2 GiB | O porte acompanha a taxa de consulta, não o tamanho da base — que fica entre 300 MB e 1 GB. Disco de 50 GB gp3 nos dois casos. |
| **3. Assinador** KMS BRy | EC2 t3.small | 2 vCPU / 2 GiB igual nos dois cenários | Assinatura ocorre uma vez por configuração, não de forma recorrente: não escala com a frota. Container limitado a 1 GiB, usa 362 MiB. **Precisa ser x86** e não pode ser substituído automaticamente. Disco de 20 GB. |

> **ITEM DE CUSTO DOMINANTE**
> **A distribuição dos binários pede CDN**
> Atualizar a frota inteira move perto de 200 GB, porque o agente pesa 65,6 MB e as 3.000 máquinas consultam o manifesto no mesmo ciclo. Servir isso pela instância significa pagar saída de dados no preço dela e absorver o pico com ela — enquanto atende as mesmas 3.000 máquinas.
> O caminho é **CloudFront à frente de um bucket S3** para os binários e o manifesto: a saída fica mais barata, o pico é absorvido na borda e a aplicação deixa de competir consigo mesma durante uma publicação. Não exige alteração no agente, que já baixa de uma URL — ela passa a ser a da CDN.

### Sobre a especificação solicitada

A solicitação encaminhada foi de **três servidores com 8 vCPU, 32 GB de memória e 400 GB de SSD cada**. Cabe separar o que dessa especificação vem de medição e o que vem de margem, porque as duas coisas se defendem de maneira diferente numa análise de custo.

| Recurso pedido | Sustentação |
|---|---|
| **8 vCPU** | Defensável na camada de aplicação, mantida a sondagem: 200 req/s contínuas mais o pico de coleta de inventário no início do expediente, quando 3.000 máquinas ligam numa janela estreita. É o cenário que dimensiona. |
| **32 GB** | É margem, não necessidade medida. O consumo atual é de 2,9 GB e a projeção para 3.000 máquinas não chega perto disso. Faz sentido no servidor de banco, onde memória vira cache de página conforme a base cresce; nos outros dois é folga. |
| **400 GB SSD** | Hoje são 45 GB. A folga se justifica por retenção — trilha de auditoria de operação ICP-Brasil, versões de binário mantidas para reversão e cópias locais de backup — mas o número não veio de projeção de crescimento. |

Preferimos apresentar assim porque a diferença aparece de qualquer forma na análise, e chegar nela antes custa menos que ser corrigido depois. O que pedimos que se preserve na revisão para baixo não é o número, é o motivo dele.

> **DE ONDE VEM A MARGEM**
> A folga pedida tem origem no salto de escala. As medições deste documento vêm de um piloto de 218 máquinas, e o alvo é quatorze vezes maior: há comportamento que só aparece na escala real — concentração de coleta no início do expediente, adoção simultânea de versão nova, crescimento da trilha de auditoria ao longo dos anos de operação. Dimensionar exatamente para a média medida deixa a operação sem para onde crescer.
> Dito isso, margem se compra melhor com elasticidade do que com porte fixo. Se a análise indicar começar menor e crescer conforme a frota entra, do lado da aplicação não há impedimento — é justamente a camada projetada para ser substituída sem cerimônia.

### Serviços de apoio

| Serviço | Para quê |
|---|---|
| Application Load Balancer | Entrada única em HTTPS. Substitui o túnel usado hoje e resolve a dependência de um serviço de terceiros para publicar o sistema. |
| ACM | Certificado TLS gerenciado, com renovação automática. |
| Route 53 | Nome próprio. Hoje a URL pública é a de um túnel; a frota inteira tem esse endereço gravado. |
| Elastic IP | No assinador. Identidade estável faz parte do requisito, não é conveniência. |
| S3 | Destino dos backups cifrados. Hoje vão para o Google Drive. |
| CloudWatch | Métricas e log. Substitui a rotina caseira que grava o estado do host a cada minuto para investigar travamento. |

### Rede

Uma VPC com sub-rede pública para o balanceador e privada para as três instâncias. Os grupos de segurança seguem o caminho real do tráfego: a aplicação aceita conexão só do balanceador; o banco, só da aplicação; o assinador, só da aplicação — com a exceção da página de renovação, que precisa chegar aos Responsáveis Técnicos pela internet e portanto passa pelo balanceador.

### Região

Recomendamos **sa-east-1 (São Paulo)**. Não é a região mais barata, e a escolha é deliberada: as 218 máquinas estão distribuídas por 22 Autoridades de Registro no Brasil, e o banco guarda trilha de auditoria e chave de recuperação de disco de operação ICP-Brasil. Manter esse dado em território nacional evita uma discussão de conformidade que custaria mais caro que a diferença de região.

> **EFEITO DO CAMINHO ALTERNATIVO**
> Se a assinatura migrar para a API do SynNuvem, o **servidor 3 deixa de existir** — e com ele o Elastic IP, a instância x86 sempre ligada e a página pública de renovação. O ambiente cai para dois servidores. É o mesmo ponto da seção anterior, agora com o custo visível.

### Uma ressalva sobre estes números

Os portes acima são proposta apoiada em medição, não decisão fechada. Foram escolhidos pelo consumo real de hoje com folga para crescimento, e a intenção é justamente que sejam contestados na análise — inclusive para baixo. Se a leitura da BRy for de que o banco não justifica serviço gerenciado, por exemplo, ele volta para a instância da aplicação com a rotina de backup que já existe, e o ambiente passa a ser de dois servidores por outro caminho.

## Dimensionamento

*O que muda entre 218 e 3.000 máquinas, e o que não muda.*

Esta seção existe porque a diferença entre a frota de hoje e a projetada não é de grau, é de natureza. Três grandezas escalam com o número de máquinas, e só uma delas escala de forma inofensiva.

### Requisições: o item que define o porte

O agente instalado em cada máquina mantém dois ciclos. Um verifica conformidade e reporta estado a cada trinta minutos. O outro busca comandos pendentes **a cada quinze segundos**, e existe para que uma ação disparada no painel chegue à máquina em segundos em vez de na próxima meia hora.

| Ciclo | Intervalo | 218 máquinas | 3.000 máquinas |
|---|---|---|---|
| Busca de comandos | 15 s | 14 req/s | **200 req/s** |
| Conformidade e estado | 30 min | 0,1 req/s | 1,7 req/s |
| Coleta de software | 1× ao dia | desprezível | pico concentrado no início do expediente |

Duzentas requisições por segundo, sustentadas, das quais a esmagadora maioria responde “nada pendente”. É trabalho real de CPU e de banco para produzir, quase sempre, uma resposta vazia. É esse número — e não o volume de dados — que determina o porte da camada de aplicação e do banco.

> **RECOMENDAÇÃO TÉCNICA**
> **A sondagem já tem substituto construído**
> O sistema já possui canal de tempo real por WebSocket com Redis, hoje usado pelo painel, que deixou de fazer sondagem por causa dele. O caminho de rede foi validado: o túnel público repassa WebSocket sem intermediário.
> Apontar os agentes para esse mesmo canal elimina praticamente as 200 req/s, trocando-as por conexões ociosas e uma mensagem quando há de fato o que fazer. A ação remota fica *mais* rápida, não menos. Do lado do agente é uma alteração contida; do lado do servidor, o canal já existe.
> Vale dizer com clareza porque afeta o orçamento: **dimensionar para 200 req/s e depois eliminar a sondagem significa pagar por capacidade que não será usada.** A ordem sensata é decidir isso antes de fechar o porte, e a proposta abaixo apresenta os dois cenários.

### Saída de rede: o maior item de custo variável

Os binários distribuídos pelo servidor são grandes porque são autocontidos:

| Artefato | Tamanho | Frota inteira (3.000) |
|---|---|---|
| SyngularAgent.exe | 65,6 MB | 197 GB |
| SynConfig.exe | 69,0 MB | 207 GB |

O agente se atualiza sozinho ao detectar versão nova no manifesto. Publicar uma correção para a frota inteira move, portanto, perto de 200 GB — em pico, porque as máquinas verificam o manifesto no mesmo ciclo. Nas 218 atuais isso são 14 GB e passa despercebido; em 3.000 vira o item de saída dominante e, provavelmente, a maior linha variável da conta.

Duas medidas resolvem, e nenhuma exige mudar o agente: distribuir os binários por CDN, que absorve o pico e tem custo de saída menor que o da instância; e escalonar a adoção, já que o manifesto é servido pelo próprio servidor e pode liberar a versão nova por lotes em vez de para todos ao mesmo tempo.

### Dados: o que não é problema

A base ocupa 20 MB com 218 máquinas, e o que se guarda por máquina é pequeno — identificação, inventário de hardware, lista de software, histórico. A maior tabela é a de auditoria, com 5,2 MB. Projetando linearmente pelo que cresce de fato, a base fica entre 300 MB e 1 GB no primeiro ano com 3.000 máquinas. Nenhuma decisão de infraestrutura precisa ser tomada por causa disso; a alocação sugerida de 50 GB é folga barata, não estimativa.

### Assinatura: não escala com a frota

Convém registrar para evitar superdimensionamento do terceiro servidor: o Controle de Serviço é gerado **uma vez por configuração de máquina**, não de forma recorrente. São 149 documentos para 218 máquinas. Mesmo que 3.000 máquinas sejam configuradas num único mês, com 0,2 segundo por assinatura o trabalho total é de minutos. O assinador precisa estar sempre disponível — não precisa ser grande.

## Rede e exposição

*Como agentes, painel e RTs alcançam o servidor.*

As máquinas estão distribuídas entre 22 Autoridades de Registro e, na maioria, **não compartilham rede** com o servidor. O acesso é pela internet. Hoje a publicação é feita por Tailscale Funnel, que entrega HTTPS público com certificado gerenciado, sem exigir IP fixo nem abrir porta — foi o que viabilizou publicar o piloto rapidamente. Não é a solução pretendida para o ambiente definitivo.

| Porta pública | Destino interno | Quem usa |
|---|---|---|
| 443 | API | Agentes nas máquinas e o aplicativo de configuração |
| 8443 | Painel | Operação e time técnico |
| 10000 | Página de renovação + caminho alternativo da API | Responsáveis Técnicos, semanalmente |

A autenticação é por chave de API, com cinco níveis distintos: leitura, escrita, gerenciamento e dois de administração. Ações que executam comando com privilégio na máquina exigem chave de administração; a de gerenciamento não basta.

Numa migração para AWS este arranjo pode ser substituído por balanceador com certificado gerenciado e nome próprio, o que resolve de passagem duas fragilidades conhecidas: a queda ocasional do túnel — que hoje tem um vigia rodando a cada cinco minutos — e o fato de a URL pública depender de um serviço de terceiros.

## Dados, backup e retenção

*O que é guardado, por quanto tempo e com que sensibilidade.*

O banco guarda cadastro das máquinas, inventário de hardware, software instalado, periféricos, trilha de auditoria, fila de comandos e registro das assinaturas. Dois conjuntos são sensíveis e merecem destaque na análise: **as chaves de recuperação do BitLocker** e as credenciais de acesso remoto das máquinas. É a existência desses dois que torna o servidor um alvo relevante e justifica cifrar o backup.

| Rotina | Frequência | Destino |
|---|---|---|
| Backup do PostgreSQL | diário, 02:00 | Disco local |
| Backup da aplicação | 2× ao dia, 07:00 e 18:00 | Disco local + cópia cifrada no Google Drive |
| Registro de estado do host | a cada minuto | Disco local |
| Vigia do túnel público | a cada 5 minutos | — |

A rotina de estado a cada minuto foi criada para investigar travamentos do host sem rastro em log. Em ambiente com console fora de banda e métricas de plataforma ela provavelmente deixa de ser necessária.

A definir A política formal de retenção ainda não está escrita. Na prática nada é descartado, o que é sustentável enquanto a base for desta ordem de grandeza, mas precisa virar decisão explícita — inclusive porque parte do conteúdo é trilha de auditoria sujeita a exigência regulatória.

## Operação e publicação

*Como o sistema é atualizado sem derrubar a frota.*

A publicação da API é feita em duas portas alternadas: o container novo sobe ao lado do que está no ar, é verificado, e só então o tráfego é movido para ele. Se o novo não subir, nada é tocado. A troca foi medida — 74 requisições durante a transição, todas bem-sucedidas, contra 3 de 40 falhando quando se usava reinício simples.

O agente instalado nas máquinas se atualiza sozinho, verificando um manifesto publicado pelo servidor. Isso significa que **a URL pública do servidor é um parâmetro gravado na frota**: mudá-la exige uma janela de transição em que ambos os endereços respondam, ou 218 máquinas param de reportar. É o principal risco operacional de uma migração e precisa entrar no plano de corte.

Não há pipeline de CI. A publicação é feita por script a partir do repositório, com o código do servidor versionado desde 11/08/2026.

## Em aberto

*Decisões que ainda não foram tomadas e que afetam a precificação.*

Estes pontos estão listados como pendentes de propósito. São decisões de negócio ou dados que ainda não foram levantados, e supô-los aqui só produziria um número errado com aparência de certeza.

- **Caminho da assinatura.** Manter o cliente desktop ou migrar para a API do SynNuvem. É a decisão de maior peso sobre o custo, e depende de a BRy liberar chave e acesso para avaliação.
- **Conta.** Se a hospedagem fica em conta da BRy ou da Syngular. Muda quem administra, quem responde pelo custo e como se dá o acesso operacional. A região já está proposta em Ambiente AWS.
- **Ambientes.** Se haverá separação entre produção e homologação. Hoje existe apenas um ambiente.
- **Nível de disponibilidade pretendido.** A operação hoje tolera indisponibilidade curta: o agente reenvia e a fila de assinatura espera. Redundância multi-AZ é possível para a aplicação, mas colide com a Restrição 1 no caso do assinador.
- **Banco gerenciado ou em instância.** Uma base de 20 MB não justifica RDS por capacidade, mas pode justificar por backup e recuperação pontual.
- **Tráfego de saída medido.** Ainda não levantado em janela de 30 dias.
- **Retenção formal** dos dados de auditoria.
