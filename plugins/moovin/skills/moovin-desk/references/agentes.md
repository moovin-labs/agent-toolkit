# Agentes de IA

Use `listAgents` e `getAgentById` para identificar o agente e seu uso, como
atendimento (`customer_service`), chat interno (`internal_chat`) ou assistência
à escrita (`assisted_authoring`). Confira as configurações gerais em
`getAgentSettings` quando a dúvida envolver a conta inteira.

## Respostas com base em conhecimento

1. Confira se a base aparece em `knowledgeBaseIds` do agente e se está ativa.
   Verifique a [versão publicada e a indexação do artigo](conhecimento.md).
   Uma revisão pendente pode explicar uma resposta baseada no texto anterior.
2. Se a informação estiver só em uma imagem ou em um arquivo para download,
   confira o texto efetivamente publicado antes de solicitar reindexação.
3. Para vincular uma base a pedido do usuário, confirme o público do agente e
   o conteúdo que ele poderá consultar. Envie em `updateAgent` a lista final de
   `knowledgeBaseIds`, preservando as outras bases. Releia a configuração.
   Criar um artigo, publicá-lo e alterar o acesso de um agente são ações próprias.

Para mudanças de comportamento, consulte `listAgentCapabilities` e os perfis
em `listAgentPresets`. Preserve usos e instruções fora do pedido, inclusive
os campos obrigatórios de `instructions` ao editar só uma parte. Informe
se a configuração foi conferida e se houve um teste real da resposta.
