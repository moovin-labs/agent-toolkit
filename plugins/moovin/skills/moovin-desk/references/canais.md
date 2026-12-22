# Canais e modelos de mensagem

Use `listChannelAccounts` para localizar o número, perfil ou canal de atendimento
da conta. Confira a situação em `getChannelAccountConnectionStatus`. Para
diagnosticar a integração, consulte `listChannelIntegrations` e os vínculos com
as contas de canal. Uma integração pode atender vários canais.

Para WhatsApp, Instagram ou outro canal, confirme o destinatário e o contexto de
envio antes de selecionar um modelo.

- Use `listAvailableMessageTemplates` com a conversa ou com a conta de canal
  e o contato correspondente. Confira o modelo disponível e preencha as
  variáveis com os dados verificados do destinatário.
- Para enviar em um atendimento existente, use `addConversationTemplateMessage`.
  `startConversationWithTemplate` inicia ou localiza uma conversa **e já envia**
  o modelo. Use essa operação somente para o envio solicitado.
- Para uma revisão do texto, mostre a mensagem preenchida ao usuário. Após
  um envio, confira a conversa e a mensagem conforme [Atendimentos](atendimentos.md).
