# Indicadores e satisfação

| Pergunta | Consulta |
| --- | --- |
| O que precisa de atenção agora? | `getDashboardAttention` por equipe ou canal. Para os itens, use `getDashboardDetails` com a métrica, os filtros da fila e a paginação. A fila atual dispensa datas. |
| Como foi o atendimento no período? | `getDashboardReport` com `section: support` ou `ai`, datas `from` e `to` e `timezone`. Para detalhar indicadores históricos em `getDashboardDetails`, use intervalos de até 90 dias. |
| Como está a satisfação? | `getSatisfactionReport` considera a data de envio do convite. Qualquer nota recebida conta na taxa de resposta. O CSAT usa as notas 4 e 5 sobre o total de avaliações. |

Identifique o período, o fuso e os filtros na resposta. Para combinar
intervalos, calcule taxas pelos respectivos numeradores e denominadores.
Quando só houver percentuais, apresente-os por período.
