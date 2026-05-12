---
name: accessibility
description: Verifica e corrige acessibilidade (WCAG 2.1 AA) no e-commerce Élevra preservando estética premium
---
# accessibility

## Quando usar
- Auditoria de página/componente quanto a acessibilidade.
- Pedido sobre leitor de tela, navegação por teclado, contraste.
- Antes de lançar fluxo crítico (catálogo, produto, carrinho, checkout).

## Quando NÃO usar
- Para mudanças puramente visuais sem implicação a11y (use `frontend-ui`).
- Como pretexto para reformular o design system Élevra.

## Checklist mínimo (WCAG 2.1 AA)
- **Estrutura**: heading hierárquico (h1 único por página, sem pular níveis).
- **Imagens**: `alt` significativo; decorativas com `alt=""`.
- **Formulários**: `<label>` associado, mensagens de erro acessíveis (`aria-describedby`), focus visível.
- **Cores**: contraste mínimo 4.5:1 texto / 3:1 UI grande. Verificar com a paleta Élevra:
  - Vinho Rosé `#6E4D55` sobre Nude `#F3ECE4` ✓ texto.
  - Champagne `#D7C3A5` sobre Preto `#1E1B1C` ✓ texto.
  - Champagne sobre Nude pode falhar — validar antes de usar.
- **Teclado**: tudo clicável é tabável, ordem lógica, foco visível, sem armadilhas.
- **Componentes interativos**: papéis ARIA corretos (`button`, `dialog`, `menu`).
- **Movimento**: respeitar `prefers-reduced-motion`.
- **Idioma**: `<html lang="pt-BR">`.

## Regras Élevra
- Respeitar `AGENTS.md`. Classificar área antes de alterar.
- Manter identidade premium: **a11y nunca é desculpa para destruir o visual**.
- Não trocar fonte, paleta ou ícone oficial sem aprovação — ajustar tamanho/peso/contraste primeiro.
- Em checkout, qualquer mudança de label/aria deve preservar o fluxo de submissão.
- Listar: páginas/componentes verificados, problemas encontrados, correção aplicada.
