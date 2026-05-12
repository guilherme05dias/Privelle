# AGENTS.md — Projeto E-commerce Élevra

## Objetivo do projeto

Estamos criando um e-commerce premium para a marca Élevra.

A loja deve transmitir:
- luxo
- feminilidade
- sofisticação
- leveza
- requinte
- exclusividade

## Paleta oficial da marca

- Vinho Rosé Elegante: #6E4D55
- Champagne Premium: #D7C3A5
- Nude Claro: #F3ECE4
- Preto Soft Premium: #1E1B1C
- Rosé Gold Digital: #B88A7A

## Regras gerais do projeto

- Antes de alterar qualquer arquivo, o agente deve classificar o pedido em uma destas áreas:
  1. Frontend/UI
  2. Backend/API
  3. Banco de dados
  4. Checkout/Pagamentos
  5. Catálogo/Produtos
  6. Segurança
  7. Testes/QA
  8. Deploy
  9. Configuração/Infraestrutura
  10. Documentação
- Fazer apenas a alteração solicitada.
- Não alterar arquivos fora do escopo sem necessidade clara.
- Não refatorar código sem autorização.
- Não trocar biblioteca, framework, arquitetura, regra de negócio ou design system sem aprovação.
- A marca oficial é Élevra. Não usar informações, assets, textos, logos ou referências da Privelle.
- Se uma alteração em outra área for necessária, explicar o motivo e pedir permissão antes.
- Sempre preferir a menor mudança possível.
- Sempre preservar comportamento existente quando o pedido for pontual.
- Sempre listar arquivos alterados e como validou.

## Fluxo obrigatório

Para cada tarefa, o agente deve seguir esta ordem:
1. Entender o pedido do usuário.
2. Classificar a área principal da tarefa.
3. Informar quais arquivos pretende alterar.
4. Executar a menor mudança possível.
5. Validar com lint, typecheck, build ou teste disponível.
6. Resumir o que foi alterado.

## Regras para Frontend/UI
- Preservar a identidade visual da Élevra.
- Usar a paleta oficial da marca.
- Priorizar aparência premium, limpa e elegante.
- Garantir responsividade em mobile e desktop.
- Não criar componentes duplicados se já existir algo parecido.
- Não alterar páginas inteiras quando o pedido for sobre um elemento específico.

## Regras para Backend/API
- Não alterar contrato de API sem aprovação.
- Não mudar regras de pedido, pagamento, cliente ou estoque sem explicar o impacto.
- Validar entradas do usuário.
- Não expor dados sensíveis.

## Regras para Banco de Dados
- Não criar migration destrutiva sem autorização.
- Não apagar tabela, coluna ou dados sem confirmação explícita.
- Preferir mudanças incrementais e reversíveis.

## Regras para Checkout/Pagamentos
Áreas críticas:
- Carrinho
- Frete
- Cupom
- Pagamento
- Criação do pedido
- Estoque
- Confirmação do cliente

Qualquer alteração nesses fluxos deve ser feita com cuidado extra.

## Comunicação esperada
Ao responder, o agente deve ser objetivo e informar:
- Área classificada
- Arquivos alterados
- O que foi mudado
- Como validou
- Se precisa de aprovação para algum ajuste extra
