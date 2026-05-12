---
name: documentation
description: Cria ou atualiza documentação técnica do e-commerce Élevra, sem inventar conteúdo nem alterar código
---
# documentation

## Quando usar
- Pedido de README, documentação de componente, guia de fluxo.
- Documentar variáveis de ambiente, comandos de build, arquitetura local.
- Registrar decisão de design ou fluxo de checkout (sem alterar a regra).

## Quando NÃO usar
- Para “gerar tudo automaticamente” sem ler o código.
- Para criar documentação de feature que ainda não existe.

## Princípios
1. **Verdade primeiro**: descrever o que o código faz hoje, não o que poderia fazer.
2. **Conciso**: doc curta e correta vence doc longa e desatualizada.
3. **Exemplos reais**: comandos copiáveis, paths reais, sem placeholders inventados.
4. **Estrutura mínima**: visão geral → como rodar → estrutura → como contribuir.

## O que documentar com prioridade
- README com: o que é, como rodar localmente, paleta oficial, scripts disponíveis.
- Variáveis de ambiente (nome, finalidade, exemplo seguro — nunca valor real).
- Estrutura de pastas (alto nível).
- Fluxos críticos (catálogo, carrinho, checkout) — alto nível, sem expor segredos de regra de negócio.

## Regras Élevra
- Respeitar `AGENTS.md`. Classificar como Documentação antes.
- **Nunca inventar comportamento que não está no código.** Se incerto, ler o código ou perguntar.
- Não vazar secret, token, URL interna, dado de cliente em exemplo.
- Não substituir `AGENTS.md` nem reescrevê-lo sem aprovação.
- Listar: arquivos `.md` criados/atualizados, fonte usada para conteúdo.
