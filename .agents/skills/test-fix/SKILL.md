---
name: test-fix
description: Conserta suite quebrada — testes falhando, lint reprovando, typecheck com erro ou build falhando. Agrupa falhas por causa raiz e aplica correção mínima. Não apaga teste para "fazer passar".
---
# test-fix

## Quando usar
- “Os testes estão falhando.”
- Suite quebrada após refatoração.
- CI/CD reportando falha em testes.

## Quando NÃO usar
- Para escrever novos testes do zero (escopo diferente, exige aprovação).
- Para “consertar” testes apagando-os.

## Fluxo sistemático
1. Rodar a suite e capturar TODAS as falhas.
2. Agrupar por causa comum:
   - **Tipo de erro**: ImportError, TypeError, AssertionError.
   - **Arquivo/módulo**: várias falhas no mesmo lugar.
   - **Causa raiz**: dependência ausente, API mudou, refactor recente.
3. Priorizar:
   - Infraestrutura primeiro (imports, config).
   - Depois mudanças de API/assinatura.
   - Por último, asserts de lógica.
4. Para cada grupo:
   - Ler código + `git diff` recente.
   - Aplicar correção mínima.
   - Rodar somente o subset afetado.
   - Validar antes de ir para o próximo grupo.
5. Rodar suite completa ao final e confirmar zero regressão.

## Regras Élevra
- Respeitar `AGENTS.md` e classificar a área de cada falha.
- Nunca apagar/desabilitar (`skip`, `xfail`) testes para “fazer passar” sem aprovação explícita.
- Nunca alterar lógica de checkout, pagamento, estoque ou banco para acomodar teste — pedir confirmação.
- Se o teste estava errado e o código está certo, sinalizar e pedir confirmação antes de mudar o teste.
- Listar: arquivos alterados, grupos resolvidos, comando final de validação.
