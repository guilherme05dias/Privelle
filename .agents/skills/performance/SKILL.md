---
name: performance
description: Diagnostica e otimiza performance do e-commerce Élevra (frontend e backend) preservando funcionalidade
---
# performance

## Quando usar
- Página carregando devagar (LCP/INP altos).
- Listagem de produto com lentidão perceptível.
- Build pesado, bundle grande.
- API com tempo de resposta alto, N+1 visível.

## Quando NÃO usar
- Otimização preventiva sem evidência (“talvez seja lento”).
- Otimização de fluxo crítico (checkout/pagamento) sem confirmação.

## Diagnóstico antes de otimizar
1. Medir: Lighthouse, Web Vitals, profiler do framework, log de tempo.
2. Identificar gargalo real, não suposto.
3. Decidir o menor ajuste que resolve.

## Frentes comuns no e-commerce
- **Imagens**: formato moderno (AVIF/WebP), tamanhos apropriados, `loading="lazy"`, dimensões fixas.
- **Bundle**: code-splitting por rota, lazy import de modal/dropdown pesado, remover deps mortas.
- **Listagens**: paginação ou virtualização, evitar render do catálogo inteiro.
- **API**: cache de catálogo, evitar N+1 em produto+variantes, índices em queries de busca.
- **Render**: memoização cirúrgica, key estável em listas, evitar prop drilling pesado.
- **Fontes**: `font-display: swap`, preload das fontes da identidade Élevra.

## Regras Élevra
- Respeitar `AGENTS.md`. Classificar área antes.
- Nunca trocar imagem oficial, fonte da marca, paleta ou identidade por “alternativa mais leve” sem aprovação.
- Nunca alterar lógica de checkout, pagamento, estoque ou banco em nome de performance sem confirmação.
- Cada otimização deve vir com medição antes/depois.
- Listar: arquivos alterados, métrica observada, ganho mensurado.
