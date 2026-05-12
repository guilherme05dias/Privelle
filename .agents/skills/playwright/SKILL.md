---
name: playwright
description: Guia para validação E2E de UI no e-commerce Élevra usando Playwright (sem instalação automática de pacotes)
---
# playwright

## Quando usar
- Validar fluxo crítico de ponta-a-ponta: home → produto → carrinho → checkout (sem submeter pagamento real).
- Reproduzir bug de navegação, redirect, modal, formulário.
- Capturar screenshots para `visual-qa`.

## Quando NÃO usar
- Como substituto de teste unitário.
- Para suite massiva sem necessidade.

## Pré-requisitos (NÃO automatizar)
- Playwright deve estar instalado MANUALMENTE pelo usuário (`npm i -D @playwright/test` + `npx playwright install`).
- Esta skill **não instala pacotes**, **não roda `npm install`**, **não baixa browsers** sem aprovação explícita.
- Se Playwright não estiver disponível, parar e pedir autorização ao usuário.

## Padrões recomendados
- Selecionar elementos por papel/aria-label/texto visível, não por classes CSS frágeis.
- Esperar por estado (`expect(locator).toBeVisible()`) — não usar `waitForTimeout`.
- Cada teste isolado: começa em estado conhecido.
- Mobile + desktop: usar projects do Playwright para múltiplos viewports.

## Cobertura mínima sugerida (e-commerce Élevra)
- Home renderiza, paleta carregada, header e footer visíveis.
- Listagem de produto.
- Página de produto (galeria, preço, CTA).
- Add-to-cart e exibição do mini-carrinho.
- Checkout até a etapa anterior ao pagamento — **NUNCA enviar pagamento real em teste**.

## Regras Élevra
- Respeitar `AGENTS.md`. Classificar como Testes/QA antes de criar arquivo.
- Nunca usar credenciais reais, dados de cartão reais ou e-mails de cliente real.
- Nunca executar contra ambiente de produção.
- Nunca configurar CI para deploy automático após teste passar — exige aprovação.
- Listar: arquivos `.spec.ts` criados, viewport coberto, comando para rodar.
