---
name: checkout-guard
description: Prioridade máxima sempre que a tarefa envolver carrinho, frete, cupom, desconto, pagamento, pedido, estoque ou confirmação de cliente. Trata checkout como área crítica e exige aprovação para mudar regra de negócio.
---
# checkout-guard

## Função:
- Usada para qualquer alteração envolvendo carrinho, frete, cupom, desconto, pagamento, pedido, estoque ou confirmação.
- Deve tratar checkout como área crítica.
- Deve pedir permissão antes de mudar regra de negócio.
- Deve validar impacto em pedido, estoque e pagamento.
- Não deve alterar fluxo de checkout por consequência de uma tarefa visual.
