---
name: simplify
description: Reduz complexidade LOCAL de código recém-modificado (ternários aninhados, abstrações redundantes, nomes obscuros) preservando comportamento. NÃO reorganiza estrutura nem move arquivos — para isso use refactor. Só com pedido explícito.
---
# simplify

## Quando usar
- Pedido explícito: “simplifica”, “limpa”, “melhora a leitura”.
- Revisão pontual de algo escrito recentemente nesta sessão.

## Quando NÃO usar
- Refatorações estruturais amplas (use `refactor`).
- Reescrita de páginas, componentes inteiros ou fluxos de checkout.

## Princípios
1. **Preservar comportamento**: nunca alterar o que o código faz, só como faz.
2. **Reduzir complexidade**: aninhamentos desnecessários, ternários encadeados, abstrações redundantes.
3. **Clareza > brevidade**: nomes explícitos, passos legíveis, evitar one-liners densos.
4. **Escopo mínimo**: só código tocado nesta sessão (a menos que pedido explícito de escopo maior).

## Regras Élevra
- Respeitar `AGENTS.md` e classificar a área antes de simplificar.
- Não trocar biblioteca, padrão de componente ou design system.
- Não remover comentários que explicam regras de negócio (especialmente em checkout/pagamento).
- Nunca tocar em `checkout/`, `pagamento/`, `estoque/` ou rotas de admin sob pretexto de “limpeza”.
- Listar arquivos alterados e como validou (lint, typecheck, build).

## Exemplos rápidos
- Ternário aninhado → `if/else` claro.
- Pipeline de `.filter().map().reduce()` denso → passos nomeados.
- Função wrapper trivial (`isNotEmpty(arr)`) → checagem direta (`arr.length > 0`).
