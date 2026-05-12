---
name: code-review
description: Revisa um diff/branch quanto a qualidade, clareza, escopo, performance e manutenibilidade — SEM aplicar mudanças. Só com pedido explícito ("revisa esse diff"). Para revisão visual use visual-qa; para revisão de segurança use security-review.
---
# code-review

## Quando usar
- Antes de fazer commit/push de uma alteração.
- Pedido de “revisa este diff”, “avalia este código”, “o que está ruim aqui?”.

## Quando NÃO usar
- Para aplicar mudanças no código (use `refactor`, `simplify` ou `debug`).
- Para revisão visual (use `visual-qa`).
- Para revisão de segurança específica (use `security-review`).

## Como revisar
1. Identificar o escopo do diff (arquivos, área classificada conforme `AGENTS.md`).
2. Ler o código com calma — entender intenção antes de criticar.
3. Avaliar nesta ordem:
   - **Correção**: o código faz o que diz fazer? Há bug óbvio?
   - **Segurança**: input não validado, secret exposto, SSR vazando dados, XSS, SQLi.
   - **Escopo**: o diff respeita o pedido? Não invade outras áreas?
   - **Clareza**: nomes, complexidade, aninhamento, dead code.
   - **Performance**: N+1, loop desnecessário, render pesado, bundle inflado.
   - **Manutenibilidade**: duplicação, abstrações prematuras, magic numbers.
4. Classificar feedback por severidade: crítico, importante, sugestão.
5. Para cada ponto: arquivo:linha + motivo + correção sugerida.

## Regras Élevra
- **Não aplicar correções automaticamente**. Apenas reportar.
- Verificar se a paleta oficial está sendo respeitada em mudanças de UI.
- Sinalizar qualquer toque em checkout, pagamento, estoque ou banco como crítico.
- Sinalizar troca de biblioteca/framework como bloqueio que exige aprovação.
- Resumir: arquivos revisados, achados por severidade, validação sugerida.
