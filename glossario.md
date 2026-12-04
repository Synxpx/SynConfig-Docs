# Glossário

| Termo | Significado |
|---|---|
| AC | Autoridade Certificadora |
| AGR | Quem atende o titular do certificado na AR. Também é o nome da conta limitada criada na máquina (`AGR-<NOME>`). |
| Agente | Serviço do Windows (`SyngularID.Agent`) que mantém a máquina em conformidade |
| AR | Autoridade de Registro |
| AR EXTERNA | AR que não é CNPJ próprio dos responsáveis legais da SyngularID Tecnologia. A SyngularID não assume a responsabilidade técnica por ela. |
| BitLocker | Criptografia de disco do Windows |
| Blue-green deployment | Forma de publicar com dois contêineres que se revezam, sem tirar o serviço do ar |
| BRy | Fornecedora do KMS, do PSC e do Hub de assinatura |
| CAdES / PAdES | Formatos de assinatura digital. PAdES é a assinatura dentro do PDF, com contêiner CAdES. |
| Certificado de Atributo | Autorização do PSC que permite à aplicação assinar em nome do titular sem repetir o QR Code |
| Controle de Serviço | Formulário do Anexo XXII que registra cada serviço feito na máquina |
| CV | Central de Verificação. Contas de analistas usam o prefixo `CV-`. |
| Docnuvem | Sistema de gestão documental das ARs |
| DOC-ICP-03.01 | Norma da ICP-Brasil com os requisitos das ARs |
| Funnel | Recurso do Tailscale que publica o servidor na internet com HTTPS |
| Heartbeat | Envio periódico do estado da máquina ao servidor |
| Hub (BRy Hub) | API de assinatura de PDF da BRy |
| ICP-Brasil | Infraestrutura de Chaves Públicas Brasileira |
| KMS | Serviço que guarda as chaves dos certificados em nuvem |
| Manifesto | `latest.json`: diz qual versão vale e de onde baixar |
| Módulo nativo | `SyncNativeModule.exe`, que a extensão do navegador chama para usar o certificado |
| PC_Admin | Conta administrativa local criada pela configuração |
| PKCS#11 | Interface padrão para usar token e cartão criptográfico |
| Pré-autorização | Permissão com prazo dada pelo Responsável Técnico para o certificado assinar sem pedir PIN |
| PSC | Prestador de Serviço de Confiança (aqui, `psc.syngularid.com.br`) |
| Responsável Técnico | Assina os Controles de Serviço da AR |
| Sessão de Auditor | Login no Sync com perfil de Auditor, mantido pelo servidor para liberar equipamentos |
| Sync | Sistema de gestão da AR (`ar.syngularid.com.br`): inventário de equipamentos e cadastro dos AGRs |
| Watchdog | Tarefa agendada `SyngularID Watchdog`: envia heartbeat da máquina e reinicia o serviço do agente |
