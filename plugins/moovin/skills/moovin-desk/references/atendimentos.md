# Atendimentos

## Localizar a conversa

- Em `listConversations`, use `lifecycleStatus` para abertas (`open`) ou
  encerradas (`closed`). Para a fila, filtre `attentionStatus` por uma lista
  de estados como `waiting_internal`, `waiting_assignment`, `waiting_customer`
  ou `archived`. Uma conversa aberta pode estar aguardando o cliente.
- Confira contato, canal e responsável em `getConversationById`. Para o histórico
  recente, use `listConversationMessages` com `order: DESC`. Reconstitua a ordem
  cronológica ao resumir decisões, compromissos e pendências.
- Para localizar uma frase, use `searchConversationMessages` e siga o cursor.
  A busca inclui legendas e transcrições concluídas, pode ter atraso e não
  fornece total. Leia o entorno com `getConversationMessageContext`.

## Responder ou registrar uma nota

Confira o último evento, o destinatário e a intenção de envio. Para redigir
uma sugestão, entregue o texto no chat. Para registrar algo no Desk, escolha
explicitamente a audiência.

| Pedido | Operação |
| --- | --- |
| Nota interna em uma conversa com cliente | `addConversationMessage` com `audience: internal_participants`. Omitir o campo torna a mensagem pública aos participantes. |
| Resposta ao cliente | `addConversationMessage` com `audience: all_participants`. O padrão após o envio é `waiting_customer`. Para citar, use o `replyToMessageId` da mesma conversa. |
| Mensagem em um chat interno da equipe | Localize em `listInternalConversations`, confira `listInternalConversationMessages` e use `addInternalConversationMessage`. |

Para modelos de mensagem, consulte [Canais](canais.md). Confira o histórico
após o envio. Se houver timeout, procure a mensagem por ID, autoria, horário,
conteúdo e audiência antes de qualquer nova tentativa. Informe o estado de
entrega disponível.

## Encaminhar ou finalizar

Em `transferConversation`, informe o motivo e o `target` correspondente à
equipe, ao operador ou ao agente solicitado. A ausência de destino pode
acionar o roteamento automático. Confira o novo responsável. Use
`archiveConversation` para arquivar na caixa e `closeConversation` para encerrar.
