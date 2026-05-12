---
name: debug
description: Investiga bugs, erros e comportamentos inesperados no e-commerce Élevra com foco em causa raiz e correção mínima
---
# debug

## Quando usar
- Erro em runtime, exception, stack trace, comportamento estranho.
- Falha intermitente de UI, API, build ou checkout.
- Diferença entre o que o usuário espera e o que está acontecendo.

## Quando NÃO usar
- Pedido de nova feature.
- Refatoração ampla sem bug reportado.

## Fluxo obrigatório
1. Respeitar `AGENTS.md` e classificar a área antes de qualquer alteração.
2. Capturar a mensagem de erro, stack trace e passos de reprodução.
3. Isolar o ponto de falha lendo o código relevante.
4. Formular uma hipótese e validar com log mínimo ou inspeção.
5. Aplicar a menor correção possível (não “de quebra” mexer em outras coisas).
6. Validar com lint, typecheck, build ou teste disponível.
7. Resumir: causa raiz, arquivos alterados, validação, prevenção.

## Regras Élevra
- Nunca alterar checkout, pagamento, estoque, banco ou autenticação como “efeito colateral” de um bug visual.
- Se a causa raiz estiver fora do escopo classificado, parar e pedir permissão.
- Não introduzir libs, frameworks ou abstrações novas só para “corrigir”.
- Preferir corrigir a causa, não esconder o sintoma.
