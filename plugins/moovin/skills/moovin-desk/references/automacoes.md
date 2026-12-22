# Automações de atendimento

1. Consulte `getAutomationCatalog` para os eventos, condições e ações disponíveis.
   Para revisar uma regra, localize-a em `listAutomations` e leia a definição
   atual em `getAutomation`.
2. Confira `getAutomationOrder` quando o resultado depender de etiquetas ou
   roteamento. A classificação precisa preceder a regra que usa a etiqueta.
   A primeira regra de roteamento correspondente prevalece.
3. Antes de aplicar, use `simulateAutomation` com a definição proposta e um
   `subject` do tipo e ID adequados, como uma conversa ou mensagem existente.
   Confira as condições e ações previstas. Se faltar um exemplo adequado,
   indique a limitação da simulação. Para um pedido de teste, entregue a prévia.
4. Para gravar, use `createAutomation` ou `updateAutomation` conforme o alvo.
   Na revisão, use a `definitionVersion` atual e preserve condições, ações e
   estado de ativação fora do pedido. Releia a regra após salvar.

Para investigar um disparo, consulte `listAutomationRuns` e `getAutomationRun`.
O histórico inclui ações iniciadas, ignoradas ou com falha após a correspondência
das condições. Uma avaliação sem correspondência pode ficar fora do histórico.
Antes de reprocessar, confira quais efeitos já ocorreram, especialmente envios.
