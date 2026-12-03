# Conversor de PDF

Atualizado em 03/12/2026

## Visão geral

O Controle de Serviço é preenchido num modelo Word (DOCX) e precisa virar PDF para ser assinado. O relatório de configuração e a chave do BitLocker são gerados em HTML e também viram PDF. A conversão segue caminhos diferentes para cada formato.

| Origem | Ordem de tentativa |
|---|---|
| DOCX (Controle de Serviço) | 1. Gotenberg do servidor · 2. Cloudmersive (último recurso) |
| HTML (relatório, chave BitLocker) | 1. Edge da própria máquina, sem rede · 2. Gotenberg do servidor |

O Word não é usado: o agente roda como SYSTEM, em sessão sem área de trabalho, e o Word não abre nesse contexto.

Documentos sensíveis (chave do BitLocker, senha do AnyDesk) nunca vão para o Cloudmersive, que é um serviço público.

## Gotenberg no servidor

| Item | Valor |
|---|---|
| Contêiner | `synconfig-gotenberg` (`gotenberg/gotenberg:8`) |
| Endereço | `127.0.0.1:3010`, não exposto na rede nem na internet |
| Acesso | Só pela API |

Parâmetros de execução:

```
gotenberg --api-port=3000 --api-timeout=170s --libreoffice-auto-start
          --libreoffice-restart-after=50 --libreoffice-deny-private-ips
```

| Parâmetro | Por quê |
|---|---|
| `--api-timeout=170s` | O padrão é 30 s; o cliente espera até 180 s. Com o padrão, uma fila grande viraria erro. |
| `--libreoffice-restart-after=50` | O padrão (10) reinicia o LibreOffice a cada 10 conversões e trava lotes |
| `--libreoffice-deny-private-ips` | O LibreOffice busca conteúdo referenciado dentro do documento. Sem isso, um DOCX poderia fazer o servidor acessar endereços internos. |

Medido com carga real: 70 conversões, 12 ao mesmo tempo, 27 s no total, a mais lenta 5,2 s.

## A rota da API

A máquina chama:

`POST https://synconfig.taildc1e0c.ts.net/api/converter/forms/<rota>`

com o cabeçalho `x-api-key` da máquina. Só duas rotas do Gotenberg são repassadas:

| Rota | Uso |
|---|---|
| `libreoffice/convert` | DOCX para PDF |
| `chromium/convert/html` | HTML para PDF |

A lista é fechada de propósito. O Gotenberg tem uma rota que baixa uma URL informada (`chromium/convert/url`); repassada sem filtro, ela permitiria usar a API para acessar endereços internos do servidor, inclusive o banco.

Existe uma segunda forma, para máquinas com agente antigo: `POST /api/converter/<token>/forms/<rota>`, com o token na URL (`CONVERSOR_TOKEN` no `extra.env`). Token errado devolve 404, para não revelar que a rota existe.

## Acompanhamento

A rota `GET /api/assinatura/fila` traz o bloco `geracao`, com os Controles que não viraram PDF e o motivo mais comum, e o campo `conversor_ok`, que consulta o `/health` do Gotenberg (cache de 60 s). O painel avisa antes da primeira falha, não depois.

Histórico: em set/2026, 204 Controles não viraram PDF porque a cota gratuita do Cloudmersive (800 por mês) esgotou. A fila de assinatura mostrava "tudo em dia" porque os documentos nunca chegavam nela. Foi o que levou ao Gotenberg próprio e ao bloco `geracao`.
