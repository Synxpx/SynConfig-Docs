# AnyDesk

Atualizado em 03/12/2026

## Visão geral

O AnyDesk é o acesso remoto usado pela equipe de T.I. nas máquinas dos AGRs. O SynConfig instala o AnyDesk, registra o ID no servidor e aplica a política de acesso não supervisionado definida para cada AR.

## Política de acesso

| Grupo | Acesso não supervisionado | Motivo |
|---|---|---|
| Todas as ARs, exceto as abaixo | Com senha padrão (a senha não é publicada aqui) | Suporte sem depender de alguém na máquina |
| IDEOLOG, SOLUTTION, CERTFACIL, DIG-FENIX | **Sem senha.** Cada conexão precisa ser aceita na máquina. | Acordo entre o comercial e a auditoria, depois de reclamação de privacidade dos AGRs dessas ARs |
| Analistas de CV (conta `CV-<NOME>`) | **Sem senha**, e a senha existente é removida | Alinhamento com o gestor da CV |

Nas máquinas sem senha, o ID continua sendo coletado e aparece no painel; a senha aparece como "não registrada".

Para CV, não basta deixar de gravar: o SynConfig remove a senha em todos os perfis de acesso do AnyDesk (`_unattended_access`, `_default`, `_full_access` e o modo antigo). Uma máquina configurada antes da regra continuaria aceitando conexão sem aprovação pelo `_full_access`.

O agente identifica máquina de CV pelo prefixo `CV-` da conta do AGR em `maquina.json`. A ação `reaplicar_anydesk` reaplica a política.

## O que fica registrado

O arquivo `ANYDESK_ID.txt` na pasta de evidências guarda o ID e a situação da senha. O relatório de configuração e o registro no servidor leem dele.

## Erro 9011

`--set-password` recusado com código 9011 acontece quando o AnyDesk da máquina está logado numa conta AnyDesk ou é um cliente personalizado: a senha passa a ser controlada pela conta, e o comando local é recusado. Não existe comando de linha para sair da conta. A senha precisa ser ajustada pelo `my.anydesk` da conta dona do cliente. O log da configuração registra esse caso com a orientação.

## Versão 9.8.3

O AnyDesk 9.8.3 pode travar as reconexões depois de uma troca de usuário no Windows (tempo esgotado na comunicação interna). Se a máquina parar de aceitar conexão logo depois da troca para o AGR, reiniciar o serviço do AnyDesk resolve.
