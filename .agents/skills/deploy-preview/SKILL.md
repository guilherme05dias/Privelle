---
name: deploy-preview
description: Regra GERAL de deploy seguro e ambiente de preview (qualquer plataforma) — exige aprovação humana, banco/secrets separados, nunca aponta para produção. Para configuração específica da plataforma Vercel use vercel.
---
# deploy-preview

## Quando usar
- Validar uma branch antes de merge.
- Mostrar visual ou fluxo para stakeholder.
- Testar mudança de UI em ambiente real, isolado da produção.

## Quando NÃO usar
- Para deploy em produção (não está no escopo desta skill).
- Para mudanças que não foram revisadas ou testadas localmente.

## Princípios
1. **Preview ≠ produção.** Banco, secrets, e-mail e gateway de pagamento separados.
2. **Sempre exigir aprovação humana** antes de disparar deploy, mesmo de preview.
3. **Nunca expor secret de produção** em preview (`.env.preview` separado).
4. **Não reaproveitar banco de produção** no preview — usar staging/seed.
5. Confirmar URL do preview e checklist visual antes de compartilhar.

## Checklist antes de pedir deploy
- Build local passa (`npm run build` ou equivalente).
- Lint/typecheck limpos.
- Sem secrets hardcoded no diff.
- Variáveis de ambiente do preview configuradas (sem chaves de produção).
- Mudança classificada conforme `AGENTS.md`.

## Regras Élevra
- **Esta skill NÃO dispara deploy automaticamente.** Apenas prepara, valida e descreve o comando que o humano deve executar.
- Nunca usar dados reais de cliente em preview.
- Nunca habilitar pagamento real (gateway em modo de teste/sandbox apenas).
- Nunca apontar preview para banco de produção.
- Resumir: arquivos verificados, comando sugerido, pendências de aprovação.
