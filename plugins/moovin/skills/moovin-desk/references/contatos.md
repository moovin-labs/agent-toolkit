# Contatos

Localize a pessoa em `listContacts` e confirme os pontos de contato em
`getContact`. Nomes iguais exigem conferir o telefone, e-mail ou identificador
do canal. Mostre apenas o necessário para distinguir os candidatos.

- Use `createContact` para cadastrar um contato com um ponto inicial de WhatsApp,
  telefone ou e-mail. Para incluir um ponto em um contato existente, use
  `addContactPoint` com `expectedVersion` atual. Para editar o nome, use
  `updateContact` enviando somente os campos desejados.
- Confira o cliente da loja e os vínculos por ponto em `getContactCustomer`.
  Em `linkContactCustomer`, use o cliente confirmado e a revisão atual em
  `expectedRevision`. Confira o resultado de cada ponto.
- Para uma união solicitada, confirme qual cadastro deve permanecer.
  `mergeContacts` recebe o destino em `path.id`, a origem em `sourceContact.id`
  e as versões atuais de ambos. Se houver conflito, releia os dois cadastros
  e confira novamente a identidade antes de prosseguir.
- Resolva etiquetas em `listLabels`. Use `bulkContactLabels` para a pessoa
  e `bulkConversationLabels` para atendimentos específicos. Confira o resultado
  individual antes de retomar falhas do lote.
