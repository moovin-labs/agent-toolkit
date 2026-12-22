# Equipes, operadores e configurações

Use `getMe` para identificar o operador da sessão. Para pedidos sobre uma
equipe, localize-a em `listTeams` e confira a composição em `listTeamMembers`.
Em `listOperators`, diferencie disponibilidade para atendimento
(`availabilityStatus`) de presença (`presenceStatus`). Confira o vínculo da
equipe depois de adicionar ou remover um membro.

Use `getAccountSettings` para configurações gerais. Para prazos e transições
automáticas, leia `getConversationSettings`. A primeira consulta pode devolver
os padrões desativados com revisão zero.

`updateConversationSettings` substitui a configuração. Envie a `revision`
atual e o objeto `lifecycle` completo com as alterações solicitadas. Os prazos
são recalculados desde o início do estado atual, inclusive nas conversas em
andamento. Considere esse alcance antes de salvar e confira a revisão resultante.
