---
name: vercel
description: Configuração ESPECÍFICA da plataforma Vercel — env vars por ambiente, Edge vs Serverless, cache, sharp edges do Next.js. Não dispara deploy. Para regra geral de deploy/preview seguro use deploy-preview.
---
# vercel

## Quando usar
- Configurar variáveis de ambiente por ambiente (development/preview/production).
- Decidir entre Edge e Serverless para uma rota.
- Otimizar build/cache da aplicação.
- Diagnosticar problema específico de Vercel (cold start, timeout, env ausente).

## Quando NÃO usar
- Para deploy em si (use `deploy-preview` para preview; produção exige aprovação).
- Para troca de host/plataforma — exige autorização.

## Princípios
1. **Variáveis distintas por ambiente.** Nunca compartilhar secret de produção com preview ou dev.
2. **`NEXT_PUBLIC_` é público no browser.** Nunca prefixar secret com isso.
3. **Edge vs Serverless**:
   - Edge: latência baixa, sem APIs Node completas, ideal para middleware leve.
   - Serverless (Node): quando precisa de filesystem, libs Node, payload maior.
4. **Cache controlado**: `revalidate`, headers `Cache-Control` adequados; rota dinâmica não deve servir HTML estático estagnado.
5. **Banco separado por ambiente.** Preview nunca aponta para banco de produção.

## Sharp edges comuns
- Secret vazando via `NEXT_PUBLIC_*` → revisar antes de subir.
- Função serverless lenta → reduzir bundle, evitar import gigante no top-level.
- Edge runtime sem API Node esperada → mover para Serverless.
- Variável presente em build mas ausente em runtime → conferir escopo da env var na Vercel.
- Página com dado velho após deploy → revisar política de cache/revalidate.

## Regras Élevra
- Respeitar `AGENTS.md`. Classificar como Configuração/Infraestrutura ou Deploy.
- **Esta skill não dispara deploy.** Só ajusta configuração local/repositório.
- Nunca commitar secret de Vercel (token, project id sensível).
- Nunca apontar preview para banco/gateway de pagamento de produção.
- Mudança em runtime de rota crítica (checkout/pagamento) exige aprovação.
- Listar: arquivos alterados (`vercel.json`, `next.config.js`, env), variáveis exigidas no painel.
