---
name: refactor
description: Reorganização ESTRUTURAL — extrair função/componente, mover arquivo, dividir módulo, eliminar duplicação entre arquivos — preservando comportamento. Usar APENAS com pedido explícito do usuário. Para limpeza local sem mover estrutura, use simplify.
---
# refactor

## Quando usar
- Pedido explícito de refatoração com escopo claro.
- Extrair função/componente que está duplicado em múltiplos lugares.
- Reduzir complexidade ciclomática alta de uma função específica.

## Quando NÃO usar
- Pedido genérico de “melhorar o código”.
- Reescrita de fluxos críticos (checkout, pagamento, estoque) sem aprovação.
- Limpeza simples (use `simplify`).

## Princípios
1. **Comportamento idêntico** antes e depois — testes e lint devem permanecer passando.
2. **Escopo definido** antes de começar. Se durante a refatoração aparecer outro problema, parar e pedir.
3. **Passos pequenos**: um refactor por vez, validar, próximo.
4. **Sem trocas estruturais**: nada de substituir biblioteca, framework, ORM, design system.
5. Sem introduzir novas abstrações “para o futuro”.

## Regras Élevra
- Respeitar `AGENTS.md`. Classificar a área antes de iniciar.
- Nunca refatorar checkout, pagamento, estoque, banco ou autenticação sem aprovação explícita.
- Nunca trocar biblioteca, padrão de estado, padrão de roteamento ou design system.
- Não inventar “nome melhor” se quebrar uso público.
- Listar: arquivos alterados, validação executada, intenção da mudança.
