---
name: github-ci
description: Orienta configuração mínima de CI no GitHub Actions para o e-commerce Élevra, sem deploy automático
---
# github-ci

## Quando usar
- Adicionar workflow de lint/typecheck/build em PR.
- Validar testes em PR antes de merge.
- Definir CODEOWNERS e proteção de branch.

## Quando NÃO usar
- Para configurar deploy automático em produção (não autorizado por padrão).
- Para automações que executem operações destrutivas (force-push, branch delete) sem aprovação.

## CI mínimo recomendado
- Workflow em `pull_request` que rode:
  - install (com cache de dependências)
  - lint
  - typecheck
  - build
  - testes (se existirem)
- Falha no CI bloqueia merge.

## O que NÃO incluir sem aprovação explícita
- Workflows que dão `git push --force`, `git rebase` automático ou apagam branches.
- Workflows que disparem deploy em produção em qualquer push.
- Workflows que enviem mensagem para Slack/Email/Discord sem o usuário ter pedido.
- Steps que precisem de credenciais externas (Anthropic, OpenAI, AWS, gateway de pagamento) — exigem confirmação e armazenamento em GitHub Secrets.
- Auto-merge automático.

## Permissões e segurança
- Princípio do menor privilégio: `permissions:` explícito por job.
- Secrets só via `secrets.*`, nunca em texto plano.
- Pin de actions por SHA quando possível, senão por major version (`@v4`).
- Não logar valores sensíveis.

## Regras Élevra
- Respeitar `AGENTS.md`. Classificar como Configuração/Infraestrutura.
- Nunca habilitar deploy de produção a partir de CI sem aprovação humana explícita.
- Nunca conectar CI ao banco de produção.
- Pedir confirmação antes de adicionar workflow que use credencial.
- Listar: workflows criados, jobs adicionados, variáveis exigidas.

> Removido das fontes originais: orquestração de PR-review por LLM com chave de API automática, auto-rebase com `--force-with-lease`, branch cleanup automático e webhook de deploy. Esses itens são reintroduzíveis apenas mediante aprovação caso a caso.
