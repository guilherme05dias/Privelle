# PLANO DE IMPLANTAÇÃO — E-commerce Élevra

> **Para agentes:** Este documento é o roteiro vivo do projeto.
> Antes de qualquer tarefa, leia também [AGENTS.md](AGENTS.md) (regras gerais e fluxo obrigatório).
> Atualize a tabela de status sempre que uma página for adaptada.

## 0. Workflow do projeto

- **Cérebro / planner:** Claude (Anthropic).
  Responsabilidades: planejamento, especificação, decisões de escopo, mapeamento de arquivos, briefs, revisão técnica, gestão deste documento e do `AGENTS.md`.
- **Construtor / implementador:** ChatGPT 5.5.
  Responsabilidades: escrever/editar HTML, CSS, JS do produto seguindo os briefs entregues pelo planner.
- **Dono:** Guilherme. Faz a ponte entre os dois — leva briefs do Claude para o ChatGPT, traz de volta o resultado para revisão.

**Como uma fase é executada:**
1. Claude detalha a fase corrente em §4 deste documento (specs, snippets, copy oficial, arquivos a tocar, critérios de aceite). Cada fase fica autossuficiente para ser executada sem context externo.
2. Guilherme aponta o ChatGPT 5.5 para este documento (`PLANO-IMPLANTACAO.md`) + `AGENTS.md` e pede para executar a próxima fase pendente.
3. ChatGPT lê §0, §1, §2, §3, §6 (regras gerais) e a fase específica em §4.
4. Claude revisa o resultado contra os critérios de aceite e o checklist da §5.
5. Página passa de 🟡 → ✅ na tabela da §2 e o histórico é atualizado.

**Convenção:** apenas a próxima fase ativa fica detalhada em §4. Fases futuras ficam em modo resumo até virarem a próxima. Isso evita pré-especificar decisões que dependem do que aprendemos na fase anterior.

---

## 1. Contexto técnico

- **Stack:** HTML estático + CSS + jQuery (template Glowify reskinado para Élevra). **Não há backend** — sem Node, PHP, Python, banco. Carrinho, login, busca, wishlist são placeholders visuais.
- **Deploy:** Vercel (`elevra-preview`).
- **Diretório vivo:** [`Glowify - Template/`](Glowify - Template/) — todas as páginas e assets do site.
- **Identidade visual:** definida em [`Glowify - Template/assets/css/elevra-theme.css`](Glowify - Template/assets/css/elevra-theme.css). É um **override** do `style.css` do Glowify — nunca editar `style.css`.
- **Logos:** [`Glowify - Template/assets/images/elevra-logo.svg`](Glowify - Template/assets/images/elevra-logo.svg) (versões originais em [`elevra/`](elevra/)).
- **Fonte custom:** SHALMA em [`FONTE/`](FONTE/) (uso pontual; fontes principais via Google Fonts no `elevra-theme.css`: Bodoni Moda + DM Sans).

---

## 2. Estado atual (após limpeza de 2026-05-08)

**Removido:**
- Pastas externas: `__MACOSX/`, `assets/` (vazia), `Glowify - Documentation/`, `Privelle-Brand-Book/`.
- 28 HTMLs variantes do template (home-v2/v3, product-details-v2/v3/v4, todos os shop-v2/v3/-catalog*/-flash-sale*/-four-column/-three-column/-two-column/-list-view*/-load-more/-infinity-scroll/-right-sidebar/-with-banner/-without-banner/-with-highlight-category, blog-details-right-sidebar, blog-grid-sidebar, flash-sale-product, about-me).

**Restantes:** 26 HTMLs em `Glowify - Template/`.

| Página | Status | Fase |
|---|---|---|
| `index.html` | ✅ Élevra | — |
| `moda.html` | ✅ Élevra | — |
| `fit.html` | ✅ Élevra | — |
| `make.html` | ✅ Élevra | F1 |
| `shop.html` | ✅ Élevra | F2 |
| `product-details.html` | ✅ Élevra | F2 |
| `login.html` | ✅ Élevra | F3 |
| `signup.html` | ✅ Élevra | F3 |
| `wishlist.html` | ✅ Élevra | F3 |
| `cart.html` | ✅ Élevra | F4 |
| `checkout.html` | ✅ Élevra | F4 |
| `my-account.html` | ✅ Élevra | F5 |
| `account-details.html` | ✅ Élevra | F5 |
| `address.html` | ✅ Élevra | F5 |
| `add-address.html` | ✅ Élevra | F5 |
| `update-address.html` | ✅ Élevra | F5 |
| `orders.html` | ✅ Élevra | F5 |
| `order-details.html` | ✅ Élevra | F5 |
| `blog-grid.html` | ✅ Élevra | F6 |
| `blog-details.html` | ✅ Élevra | F6 |
| `about.html` | ⏸ Standby | — (aguarda decisões §7) |
| `contact.html` | ⏸ Standby | — (aguarda decisões §7) |
| `faq.html` | ⏸ Standby | — (aguarda decisões §7) |
| `store-location.html` | ⏸ Standby | — (aguarda decisões §7) |
| `404.html` | ⏸ Standby | — (aguarda decisões §7) |

Legenda: ✅ pronto · 🟡 a adaptar · ❌ a criar · 🗑 a remover · ⏸ standby

---

## 3. Padrão visual obrigatório (Élevra)

Toda página adaptada **deve** seguir o padrão de `index.html` / `moda.html` / `fit.html`.

### 3.1 `<head>` — ordem dos CSS
```html
<link rel="stylesheet" href="assets/css/bootstrap.min.css">
<link rel="stylesheet" href="assets/css/fontawesome.min.css">
<link rel="stylesheet" href="assets/css/slick.min.css">
<link rel="stylesheet" href="assets/css/select2.min.css">
<link rel="stylesheet" href="assets/css/style.css">
<link rel="stylesheet" href="assets/css/elevra-theme.css">  <!-- DEPOIS do style.css -->
```
- Favicon: `assets/images/favicon.png` (substituir pelo da Élevra quando existir).
- `lang="pt-BR"`.
- Title pattern: `Élevra — {descrição da página}`.

### 3.2 Header — `el-header-minimal`
Copiar **literalmente** o `<header>` de `index.html` (linhas ~22-95):
- Logo Élevra SVG, altura 34px desktop / 30px mobile.
- Nav central: Moda · Fit · Make · Sobre · Blog.
- Ícones direita: busca, conta (`login.html`), carrinho.
- Classes: `cs_site_header cs_style_1 cs_primary_color cs_sticky_header cs_white_bg el-header-minimal`.

### 3.3 Cart drawer
Copiar o bloco `<div class="cs_cart_card_wrap">` (logo após o header) de `index.html`. Mantém o estado "Seu Carrinho (0)" — é placeholder.

### 3.4 Footer — três colunas, logo central
Copiar o `<footer class="cs_footer cs_style_1...">` de `index.html` (linhas ~657-711):
- Coluna 1 — Explorar: Moda · Fit · Make · Blog · Sobre
- Coluna 2 — Minha Conta: Entrar · Cadastrar · Favoritos · Meus Pedidos
- Coluna 3 — Atendimento: Fale Conosco · Envio e Trocas · Dúvidas Frequentes · `atendimento@elevra.com.br`
- Bottom: Instagram + Facebook + Política de Privacidade + Termos.

### 3.5 Scripts — fim do `<body>`
```html
<script src="assets/js/jquery-3.6.0.min.js"></script>
<script src="assets/js/jquery.slick.min.js"></script>
<script src="assets/js/select2.min.js"></script>
<script src="assets/js/main.js"></script>
```
- Adicionar `assets/js/jquery.zoom.js` **apenas** em `product-details.html` (zoom da galeria).

### 3.6 Tokens de marca (referência rápida)
| Token | Valor | Uso |
|---|---|---|
| `--el-vinho` | `#6E4D55` | títulos, brand bg |
| `--el-champagne` | `#D7C3A5` | botão primário |
| `--el-nude` | `#F3ECE4` | background base |
| `--el-preto` | `#1E1B1C` | texto |
| `--el-rose-gold` | `#B88A7A` | accent, hover, links |

Fontes: títulos = Bodoni Moda · texto = DM Sans.
Botão primário = `cs_btn cs_style_1` (champagne) · secundário = `cs_btn cs_style_2`.

### 3.7 Conteúdo de marca — proibições e obrigações
- ❌ Nunca usar logos, textos, imagens ou referências da **Privelle**.
- ❌ Nunca inventar produtos, preços, depoimentos ou números (avaliações, vendas) sem aprovação.
- ✅ Usar copy em pt-BR, tom premium/feminino conforme `AGENTS.md`.
- ✅ Categorias oficiais: **Moda**, **Fit**, **Make** (sempre nessa grafia).
- ✅ Email oficial: `atendimento@elevra.com.br`.

---

## 4. Fases de implantação

### Fase 1 — Estrutura base (bloqueia o resto) ✅ COMPLETA
**Objetivo:** criar `make.html` (corrigir link quebrado do menu) e garantir que header/footer das 4 páginas-âncora estejam sincronizados.

**Arquivos que serão tocados:**
- ✏️ Criar: `Glowify - Template/make.html`
- 🔍 Auditar (e sincronizar se divergente): `Glowify - Template/index.html`, `moda.html`, `fit.html`

**Arquivos NÃO tocar nesta fase:** `elevra-theme.css`, `style.css`, qualquer outro `.html`.

---

#### 1.1 Criar `make.html`

**Base:** clonar literalmente `Glowify - Template/fit.html` (estrutura mais enxuta que `moda.html`, ~647 linhas, 8 produtos no grid).

**Substituições obrigatórias** (ordem livre):

| Onde | De (fit.html) | Para (make.html) |
|---|---|---|
| `<title>` | `Élevra Fit — Movimento com leveza` | `Élevra Make — Beleza autoral, do skincare ao perfume` |
| Hero `data-src` (linha ~118) | `assets/images/fit_hero.jpeg` | `assets/images/make_hero.jpeg` ⚠ ver §1.4 |
| Hero `<h1>` | `Élevra Fit` | `Élevra Make` |
| Breadcrumb item ativo | `Fit` | `Make` |
| Sidebar — filtro "Categorias" | Tops & Cropped, Leggings, Conjuntos, Shorts, Acessórios Fit | **Bases · Lábios · Olhos · Skincare · Perfumaria · Acessórios** |
| Sidebar — filtro "Atividade" | Pilates, Yoga, Corrida, Treino Funcional, Studio | **Substituir título para "Tipo de Pele"** com opções: **Seca · Mista · Oleosa · Sensível · Madura** |
| Banners (linhas ~251-252) | `banner/fit_banner_01.png`, `banner/fit_banner_02.png` | `banner/make_banner_01.png`, `banner/make_banner_02.png` ⚠ ver §1.4 |
| Alt dos banners | "Activewear premium Élevra Fit", "Studio fitness sofisticado Élevra Fit" | "Curadoria de beleza Élevra Make", "Skincare premium Élevra Make" |
| Cada `<img src="assets/images/fit/produto_NN.png">` | (8 ocorrências) | `assets/images/make/produto_NN.png` ⚠ ver §1.4 |
| Cada categoria de card `<a href="fit.html">ÉLEVRA FIT</a>` | (8 ocorrências) | `<a href="make.html">ÉLEVRA MAKE</a>` |
| Títulos e preços dos 8 produtos | (Top Canelado etc.) | usar a copy de §1.3 |

**Cart drawer (CTAs do final do drawer, linhas ~105-111):** trocar para CTAs cruzando para outras categorias:
```html
<a href="moda.html" class="cs_btn cs_style_2 cs_medium cs_type_1 w-100">
  <span>Explorar Moda</span>
</a>
<div class="cs_height_10 cs_height_lg_10"></div>
<a href="fit.html" class="cs_btn cs_style_1 cs_medium cs_type_1 w-100">
  <span>Explorar Fit</span>
</a>
```
(mesma estrutura — fica como cross-sell para quem está em Make)

#### 1.2 Tom rosa blush (scoped à página Make)

**Importante:** NÃO editar `elevra-theme.css`. Adicionar bloco `<style>` **no `<head>`, depois do `<link>` do elevra-theme.css**, com overrides scoped só a esta página:

```html
<!-- Élevra Make: tom rosa blush -->
<style>
  /* Background da página com mais carga rosada */
  body { background-color: #FBF1ED; }

  /* Hero com leve gradiente blush sobre a imagem */
  .cs_breadcamp_wrap.cs_style_2::after {
    background: linear-gradient(180deg, rgba(184,138,122,0.15) 0%, rgba(110,77,85,0.45) 100%);
  }

  /* Cards com sombra rose-gold no hover */
  .cs_product_card.cs_style_3:hover {
    box-shadow: 0 12px 28px rgba(184, 138, 122, 0.22);
  }

  /* Categoria do card em rose-gold (em vez de cinza) */
  .cs_product_category a { color: var(--el-rose-gold); }

  /* Banner area com fundo blush sutil */
  .cs_banner_list_1 { background-color: #F5E4DD; padding: 24px; border-radius: 12px; }

  /* Filtros com accent rose-gold */
  .cs_custom_checkbox input:checked + span { color: var(--el-rose-gold); }
</style>
```

Esses são overrides **conservadores**. Se algum seletor não bater visualmente (depende de como o `style.css` do Glowify renderiza), o ChatGPT pode ajustar **dentro do mesmo bloco `<style>`**, sem mexer em arquivos externos.

#### 1.3 Copy oficial dos 8 produtos placeholder

Ordem do grid (linha ~283 em diante, 8 cards):

| # | Título | Preço | Avaliação |
|---|---|---|---|
| 1 | Base Sérum Champagne | R$ 189,00 | 4.8 |
| 2 | Batom Líquido Vinho Rosé | R$ 119,00 | 4.9 |
| 3 | Paleta Sombras Nude Élevra | R$ 229,00 | 4.7 |
| 4 | Iluminador Champagne Glow | R$ 149,00 | 4.6 |
| 5 | Máscara para Cílios Volume | R$ 99,00 | 4.5 |
| 6 | Hidratante Facial Glow Diário | R$ 169,00 | 4.8 |
| 7 | Eau de Parfum Rosé Élevra | R$ 379,00 | 5.0 |
| 8 | Pincel Multifuncional Rosé Gold | R$ 89,00 | 4.7 |

**Não inventar avaliações de clientes (depoimentos), número de reviews, "+1.000 vendidos", selo "best seller" sem aprovação.** Manter o componente de rating (estrelas) com o `data-rating` indicado, mas o número de reviews ao lado pode ficar vazio ou em branco como já está no `fit.html`.

#### 1.4 Imagens — placeholders e TODOs

A pasta `assets/images/make/` existe mas está **vazia**. Não há `make_hero.jpeg` nem `make_banner_*.png`.

**Estratégia:** o HTML deve apontar para os caminhos finais (`assets/images/make_hero.jpeg`, `assets/images/banner/make_banner_01.png`, `assets/images/make/produto_NN.png`) e adicionar comentário HTML na primeira ocorrência de cada caminho:

```html
<!-- TODO Guilherme: adicionar assets/images/make_hero.jpeg (hero da página Make) -->
```

Isso documenta o que falta sem corromper o HTML. Quebra de imagem é aceitável nesta fase — o foco é estrutura.

**Lista TODO completa para o dono:**
- `assets/images/make_hero.jpeg` (hero, formato landscape ~1920×600)
- `assets/images/banner/make_banner_01.png` (banner topo do grid)
- `assets/images/banner/make_banner_02.png` (banner topo do grid)
- `assets/images/make/produto_01.png` … `produto_08.png` (8 produtos)

#### 1.5 Sincronizar header / footer / cart-drawer das 4 páginas-âncora

Após criar make.html, fazer auditoria:

- **Fonte da verdade:** `index.html`
- **Comparar com:** `moda.html`, `fit.html`, `make.html`
- **Blocos a sincronizar:** `<header>...</header>`, `<div class="cs_cart_card_wrap">...</div>`, `<footer>...</footer>`

Se houver divergência (qualquer): copiar de `index.html`. Não inventar variações por página.

**Nota:** o link do menu para "Sobre" e "Blog" deve permanecer `href="#"` em todas as 4 páginas (Fase 7 está em standby; F6 ainda não rodou).

#### 1.6 Notas de implementação — transformação per-card

**Contexto do problema:** os 8 cards de produto têm markup denso e quebras de linha inconsistentes (especialmente o `<svg>` do ícone de hover, que é volumoso). Substituição campo-a-campo via search/replace global tem alto risco de emparelhar errado e corromper só parte de um card.

**Técnica recomendada:** **transformação mecânica por card**. Em vez de trocar campos isolados, opere sobre o bloco inteiro de cada card e reescreva os campos editáveis.

**Boundary do card:** cada um dos 8 cards está envolvido por `<div class="cs_grid_col">…</div>`, dentro de `<div class="cs_grid_style_2 cs_products_view cs_style_1 cs_type_1">`. Use `cs_grid_col` como âncora — 8 ocorrências sequenciais, sem ambiguidade no `fit.html` original.

**Campos editáveis por card** (e somente estes):
| Campo | Seletor / texto a localizar | Substituição |
|---|---|---|
| Imagem do produto | `<img src="assets/images/fit/produto_NN.png" alt="...">` | `assets/images/make/produto_NN.png` + alt da copy oficial §1.3 |
| Link de categoria (href) | `<a href="fit.html">` dentro de `cs_product_category` | `<a href="make.html">` |
| Texto de categoria | `ÉLEVRA FIT` | `ÉLEVRA MAKE` |
| Título do produto | `<h2 class="cs_product_title …">…</h2>` | título de §1.3 |
| Preço | `<p class="cs_product_price …">R$ …</p>` | preço de §1.3 |
| Rating | `data-rating="X.X"` | valor de §1.3 |
| Número de reviews | conteúdo de `<div class="cs_rating_number …">…</div>` | **vazio** (manter o `<div>` com texto vazio dentro) |

**Campos a NÃO mexer:**
- Bloco `<span class="cs_hover_icon cs_accent_color">` com seu `<svg>` interno (ícone de zoom). Volumoso, intocado.
- Estrutura de classes do card (`cs_product_card cs_style_3 cs_radius_12`, `cs_product_thumb cs_center`, `cs_product_info`, etc.).
- Botões/ícones de wishlist e cart-add se existirem dentro do card.

**Ordem dos cards:** preservar a ordem do `fit.html` (1 a 8) e mapear na mesma ordem para os produtos da tabela §1.3 (Base Sérum Champagne = card 1, Batom Líquido = card 2, etc.).

**Padrão reutilizável:** essa técnica de "transformação per-block ancorado em wrapper único" será reusada nas próximas fases sempre que houver markup repetido (Fase 2 vitrine, blog grid em F6, etc.). Não tratar isso como exclusivo de Make.

#### 1.7 Critérios de aceite (Fase 1)

Espelha §5 mais específicos da Make:

- [ ] `make.html` existe em `Glowify - Template/`
- [ ] Abrir `make.html` no browser: zero erros no console
- [ ] `<head>` carrega `elevra-theme.css` **depois** de `style.css` e o bloco `<style>` rosa blush vem **depois** do link do elevra-theme.css
- [ ] Header de `make.html` é byte-a-byte idêntico ao header de `index.html` (exceto se índice tiver header próprio — usar index como referência)
- [ ] Footer idem
- [ ] Cart drawer presente, com CTAs "Explorar Moda" + "Explorar Fit"
- [ ] Menu nav: clicar em "Make" a partir de qualquer página vai para `make.html` (não 404)
- [ ] Breadcrumb mostra "Início › Make"
- [ ] Sidebar tem 4 widgets: Categorias (Make), Tipo de Pele, Faixa de Preço, Avaliação
- [ ] Grid renderiza 8 cards (imagens vão aparecer quebradas — OK, há TODOs)
- [ ] Cada card mostra "ÉLEVRA MAKE" no badge de categoria
- [ ] Título da página: `Élevra Make — Beleza autoral, do skincare ao perfume`
- [ ] Tom da página visivelmente mais rosado que `moda`/`fit` (background, hover de cards, accents nos checkboxes)
- [ ] Scripts no final: jquery → slick → select2 → main.js (mesma ordem das outras)
- [ ] Nenhuma menção a "Glowify", "Laralink", "Privelle" no HTML visível ou em metadata
- [ ] Texto 100% pt-BR
- [ ] Auditoria de sincronia das 4 páginas (§1.5) feita; arquivos divergentes ajustados pelo padrão de `index.html`
- [ ] Atualizar a tabela da §2 deste plano: `make.html` ❌ → ✅; e adicionar entrada no histórico §8.
- [ ] Aplicar a técnica per-card de §1.6 nos 8 cards de produto — não fazer search/replace por campo isolado.

---

### Fase 2 — Vitrine (coração comercial) ✅ COMPLETA
**Objetivo:** adaptar a vitrine geral (`shop.html`) e a página de produto (`product-details.html`) ao padrão Élevra. `shop.html` vira **vitrine agregada** das 3 verticais com filtro adicional de Vertical.

**Arquivos que serão tocados:**
- ✏️ Editar: `Glowify - Template/shop.html` (1736 linhas → reduz após remoções)
- ✏️ Editar: `Glowify - Template/product-details.html` (1167 linhas → reduz após remoções)

**Arquivos NÃO tocar nesta fase:** `elevra-theme.css`, `style.css`, `index.html`, `moda.html`, `fit.html`, `make.html` (já estão no padrão; só serão re-auditadas em §2.6).

**Decisões da fase (aprovadas 2026-05-08):**
1. `shop.html` = vitrine agregada (Moda + Fit + Make misturados, com filtro extra "Vertical").
2. PDP **sem** vouchers/cupons (remover blocos `cs_voucher_*` e `cs_voucher_card_1`).
3. PDP **sem** "Sold count" e "Reviews count" hardcoded (remover, manter só estrelas).
4. Top-bar do header (idiomas + endereço + Help Center) **removido** em ambas — usar `el-header-minimal` igual às 4 páginas-âncora.
5. Newsletter no fim do `shop.html` **removido** por ora.

---

#### 2.1 Setup geral comum às 2 páginas

**`<head>`:** seguir §3.1.
- Título shop.html: `Élevra — Curadoria completa: Moda, Fit, Make`
- Título product-details.html: `Élevra — {placeholder do nome do produto}` (usar nome do produto definido em §2.4.3)
- `lang="pt-BR"`, `<meta name="author" content="Élevra">` (substituir o "Laralink" original).
- Favicon: `assets/images/favicon.png`.
- Em `product-details.html`, manter referência a `assets/css/select2.min.css` no `<head>` (para o select de quantity/sort).

**Header / cart drawer / footer:** copiar **byte-a-byte de `index.html`** (§3.2/3.3/3.4). O header atual de shop/PDP é diferente (tem top-bar, mega-menu Glowify) — substituir tudo pelo `el-header-minimal`.

**Scripts no fim do `<body>`:** seguir §3.5.
- `shop.html`: jquery, slick, select2, main.js (mesmo padrão das 4 páginas).
- `product-details.html`: **adicionar `jquery.zoom.js`** após `jquery-3.6.0.min.js` para o zoom da galeria. Ordem final: jquery → jquery.zoom → slick → select2 → main.

---

#### 2.2 `shop.html` — substituições estruturais

##### 2.2.1 Remoções

Apagar completamente os seguintes blocos:

| Bloco | Localização (~linha original) | Por quê |
|---|---|---|
| Header inteiro (top-bar + main-header + bottom-header com mega-menu) | linhas 20-426 | Substituir pelo `el-header-minimal` de `index.html`. |
| Mega-menus de "Shop Layouts", "Home Variants", "Product Details V2/V3/V4" | dentro do header | As variantes foram apagadas na limpeza de 2026-05-08 — links quebrados. |
| Bloco `cs_top_header` (idiomas Eng/Ar, Help Center, endereço fake) | linhas ~22-76 | Decisão #4 — sem top-bar. |
| Newsletter (bloco `cs_newsletter` + container) | linhas ~1617-1627 | Decisão #5. |
| Footer Glowify | linhas 1616-1729 | Substituir pelo footer de `index.html`. |
| Cs_drower_logo (logo cor-de-rosa pink Glowify dentro do drawer de filtros) | linha ~450 | Substituir pelo logo Élevra (`elevra-logo.svg`) ou remover se ficar redundante. **Default: remover** — o drawer mobile de filtros não precisa de logo. |

##### 2.2.2 Breadcrumb hero

Substituir o bloco atual (linhas 427-440):
```html
<!-- Antes -->
<div class="cs_breadcamp_wrap cs_style_1 cs_type_1 cs_accent_light_bg cs_bg_filed cs_radius_8" data-src="assets/images/breadcamp_bg_2.jpeg">
  <div>
    <h1 class="cs_breadcamp_title cs_fs_54 cs_semibold">Discover Our Beauty Collection</h1>
    <ol class="breadcrumb cs_fs_18 mb-0">
      <li class="breadcrumb-item"><a href="home-v2.html">Home</a></li>
      <li class="breadcrumb-item active">Products</li>
    </ol>
  </div>
</div>
```

Pelo padrão `cs_breadcamp_wrap cs_style_2` (igual ao usado em `moda`/`fit`/`make`):
```html
<!-- TODO Guilherme: adicionar assets/images/shop_hero.jpeg (hero da vitrine geral) -->
<div class="cs_breadcamp_wrap cs_style_2 cs_bg_filed" data-src="assets/images/shop_hero.jpeg">
  <div class="container">
    <div class="cs_breadcamp_in">
      <h1 class="cs_breadcamp_title cs_fs_36 cs_semibold cs_white_color">Curadoria Élevra</h1>
      <ol class="breadcrumb cs_fs_18 mb-0 cs_white_color">
        <li class="breadcrumb-item"><a href="index.html">Início</a></li>
        <li class="breadcrumb-item active">Curadoria</li>
      </ol>
    </div>
  </div>
</div>
```

(Removido o wrapper `<div class="container">` externo + `cs_height_40 cs_height_lg_30` para casar 1:1 com o estilo das outras páginas.)

##### 2.2.3 Filtros sidebar — reduzir de 21 widgets para 5

Manter apenas estes 5 widgets, na ordem (substituir o bloco `cs_filter_widgets` inteiro):

| Widget | Tipo | Opções |
|---|---|---|
| **Vertical** | checkbox | Moda · Fit · Make |
| **Categorias** | checkbox | Roupas · Activewear · Bases · Lábios · Olhos · Skincare · Perfumaria · Acessórios |
| **Faixa de Preço** | range com 2 inputs (Mínimo / Máximo) | Min `R$ 0`, Max `R$ 1.000`, botão `FILTRAR` |
| **Tamanho** | checkbox | PP · P · M · G · GG · Único |
| **Avaliação** | checkbox com `cs_rating data-rating="N"` | 5 / 4 / 3 |

**Apagar:** widgets de Brands (com nomes Glowify), Reviews, Skin Type já dedicado (vai para PDP), Discount %, Color, Material, Shipping, e quaisquer outros do template.

**Estrutura de cada widget:** copiar o padrão do `moda.html` (linhas ~140-247) — `<div class="cs_filter_widget">` com `cs_filter_widget_title` + `cs_filter_widget_content` + `<ul class="cs_filter_widget_list">`. **Não** usar o `cs_filter_icon` SVG cor-de-rosa do shop.html original (é Glowify pink #E61F7F — quebra a paleta Élevra).

##### 2.2.4 Filter heading + grid de produtos

**Filter heading** (acima do grid, "Ordenar por" + view toggle): copiar literal o de `moda.html` (linhas ~255-277). Trocar "Exibindo N produtos" para `Exibindo 12 produtos`.

**Grid:** reduzir de 20 para **12 cards** (4 de cada vertical: Moda, Fit, Make). Usar exatamente o mesmo markup de card do `moda.html`/`fit.html`/`make.html` (`cs_grid_col` → `cs_product_card cs_style_3 cs_radius_12`).

**Copy oficial dos 12 produtos** (manter consistência com nomes já em uso em moda/fit/make):

| # | Vertical | Título | Preço | Rating |
|---|---|---|---|---|
| 1 | MODA | Vestido Midi Champagne | R$ 549,00 | 4.9 |
| 2 | MODA | Blazer Estruturado Vinho Rosé | R$ 689,00 | 4.8 |
| 3 | MODA | Calça Alfaiataria Bege | R$ 459,00 | 4.7 |
| 4 | MODA | Camisa Seda Marfim | R$ 389,00 | 4.8 |
| 5 | FIT | Top Canelado Vinho Rosé | R$ 169,00 | 4.8 |
| 6 | FIT | Legging Sculpt Nude | R$ 229,00 | 4.7 |
| 7 | FIT | Conjunto Studio Champagne | R$ 379,00 | 4.9 |
| 8 | FIT | Jaqueta Light Run | R$ 289,00 | 4.6 |
| 9 | MAKE | Base Sérum Champagne | R$ 189,00 | 4.8 |
| 10 | MAKE | Batom Líquido Vinho Rosé | R$ 119,00 | 4.9 |
| 11 | MAKE | Eau de Parfum Rosé Élevra | R$ 379,00 | 5.0 |
| 12 | MAKE | Paleta Sombras Nude Élevra | R$ 229,00 | 4.7 |

**Mapeamento de campos por card** (usar a técnica per-card de §1.6):

| Campo | Valor |
|---|---|
| `<img src>` | `assets/images/{vertical_lowercase}/produto_NN.png` (ex.: `assets/images/moda/produto_01.png`) |
| `alt` | título do produto |
| `<a>` da categoria `href` | `moda.html` / `fit.html` / `make.html` conforme vertical |
| Texto da categoria | `ÉLEVRA MODA` / `ÉLEVRA FIT` / `ÉLEVRA MAKE` |
| Título | da tabela acima |
| Preço | da tabela acima |
| `data-rating` | da tabela acima |
| `cs_rating_number` | manter `<span>(X.X/5)</span>` (consistência com make.html — ver §1.6 nota) |
| Botão "Adicionar" | manter o pattern (svg cart_white + texto **Adicionar**) |
| Link do card | `<a href="product-details.html" class="cs_product_link"></a>` (todos apontam para a mesma PDP por enquanto) |

##### 2.2.5 Imagens TODO

Como `shop.html` reusa imagens já existentes em `assets/images/moda/`, `assets/images/fit/` e `assets/images/make/`:
- Produtos 1-4 (Moda): caminhos finais `assets/images/moda/produto_01.png`…`produto_04.png` — **já existem** ✅
- Produtos 5-8 (Fit): `assets/images/fit/produto_01.png`…`produto_04.png` — **já existem** ✅
- Produtos 9-12 (Make): `assets/images/make/produto_01.png`…`produto_04.png` — pendentes (TODO da F1)
- Hero: `assets/images/shop_hero.jpeg` — **NÃO existe** → comentário TODO antes do bloco breadcrumb

**Sem TODO de banner** (decidimos não usar banners no shop agregado; layout limpo).

---

#### 2.3 `product-details.html` — substituições estruturais

##### 2.3.1 Remoções

| Bloco | Localização (~linha original) | Por quê |
|---|---|---|
| Header inteiro (top-bar + mega-menu) | linhas 20-426 | Substituir por `el-header-minimal` |
| Vouchers/cupons (`cs_voucher_heading_1` + 2× `cs_voucher_card_1` + `cs_height` antes/depois) | linhas ~535-606 | Decisão #2. |
| `<li><span>143</span> Reviews</li>` e `<li><span>2.3K</span> Sold</li>` da `cs_details_list_1` | linhas 520-521 | Decisão #3. |
| `<div class="cs_discount">` (badge "10% off" + preço riscado) | linha 525 | Sem programa de desconto definido. Remover. |
| Footer Glowify | linhas 1046-1159 | Substituir pelo de `index.html` |
| Botão "BUY NOW" (segundo CTA) | linha 636 | Manter só **"Adicionar à sacola"** (cs_btn cs_style_2) e o botão wishlist heart. Sem fluxo de compra rápida no MVP placeholder. |
| Barras de distribuição de reviews (`cs_review_list` com 50/83/10/0/0) | linhas 698-741 | Números inventados — substituir por estado vazio (ver §2.3.5). |

##### 2.3.2 Breadcrumb

Trocar (linha 430-434):
```html
<!-- Antes -->
<li class="breadcrumb-item"><a href="home-v2.html">Home</a></li>
<li class="breadcrumb-item"><a href="shop.html">Shop</a></li>
<li class="breadcrumb-item active">Details</li>
```
Por:
```html
<li class="breadcrumb-item"><a href="index.html">Início</a></li>
<li class="breadcrumb-item"><a href="shop.html">Curadoria</a></li>
<li class="breadcrumb-item active">{nome do produto}</li>
```

##### 2.3.3 Galeria (coluna esquerda)

Manter a estrutura `cs_single_product_slider_1` com 4 thumbs principais + 4 thumbs mini (reduzir de 6 para 4 — repetir não traz valor). Caminhos finais:

| Posição | Caminho |
|---|---|
| Thumb principal 1 | `assets/images/details/produto_principal_01.png` |
| Thumb principal 2 | `assets/images/details/produto_principal_02.png` |
| Thumb principal 3 | `assets/images/details/produto_principal_03.png` |
| Thumb principal 4 | `assets/images/details/produto_principal_04.png` |
| Thumbs mini | mesmas 4 imagens, ordem idêntica |

Comentário `<!-- TODO Guilherme: adicionar assets/images/details/produto_principal_NN.png (galeria PDP) -->` antes da primeira ocorrência de cada path.

**Share links** (linhas ~493-502): manter, só **trocar `<i class="fa-brands fa-x-twitter">` por `<i class="fa-brands fa-pinterest">`** (Pinterest faz mais sentido para marca de moda/beleza que X). Manter Facebook, WhatsApp, Messenger.

##### 2.3.4 Coluna info (direita)

**Produto-âncora desta página** (placeholder usado em todos os links das outras páginas → `product-details.html`):

| Campo | Valor |
|---|---|
| Categoria badge | `ÉLEVRA MODA` (link → `moda.html`) |
| Título | `Vestido Midi Champagne` |
| Rating estrelas | `data-rating="4.9"` |
| `cs_rating_number` | `<span>(4.9/5)</span>` (sem reviews count) |
| Preço | `R$ 549,00` em `cs_product_price cs_fs_54 cs_semibold cs_accent_color` (sem desconto) |
| Brief Description | `Modelagem em viscose champagne, comprimento midi, alfaiataria leve. Ideal para eventos diurnos e composições atemporais.` |
| Size | `36, 38, 40, 42, 44` (texto simples no `cs_details_list_2`) |
| Stock | remover linha de `Stock: 152` (sem sistema real) |

**Quantity selector:** manter como está (linhas ~608-624), só trocar valor inicial `0` para `1`.

**CTAs:** apenas 1 botão + wishlist heart:
```html
<button class="cs_btn cs_style_1 cs_fs_18 cs_medium">
  <img src="assets/images/icons/cart_white.svg" alt="">
  ADICIONAR À SACOLA
</button>
<button class="cs_like_btn cs_center cs_accent_color">…SVG heart…</button>
```

##### 2.3.5 Tabs

Trocar os 3 tabs (`Description / Ingredients / How to Use`) por:

| Tab | ID | Conteúdo |
|---|---|---|
| Descrição | `tab_1` | (texto longo do produto — usar a Brief Description ampliada: 3-4 frases sobre tecido, modelagem, ocasiões de uso, cuidados) |
| Composição | `tab_2` | Lista `<ul class="cs_product_desc_list">` com 4 itens placeholder: `Tecido principal: 95% Viscose, 5% Elastano` · `Forro: 100% Algodão` · `Procedência: Brasil` · `Costura artesanal e acabamentos premium` |
| Cuidados | `tab_3` | Lista com 4 itens: `Lavagem à mão em água fria` · `Não usar alvejante` · `Secagem natural à sombra` · `Passar a ferro morno do avesso` |

##### 2.3.6 Reviews section

Substituir o bloco `cs_review_card_1` inteiro por estado vazio:
```html
<div class="cs_review_card_wrap_1">
  <div class="cs_review_card_1">
    <div class="cs_review_card_left">
      <h3 class="cs_secondary_font cs_medium cs_fs_24 mb-0">Avaliações</h3>
      <div class="cs_height_10 cs_height_lg_10"></div>
      <p class="cs_fs_24 cs_light cs_ternary_color mb-0" style="font-style: italic;">Ainda não há avaliações para este produto.</p>
      <div class="cs_height_24 cs_height_lg_24"></div>
      <p class="cs_fs_14 cs_light">Seja a primeira a compartilhar sua experiência.</p>
    </div>
  </div>
</div>
```

Apagar também o bloco `cs_sort_by_wrap` + lista de reviews completa (linhas ~748-836) — sem reviews para listar. Remove também os botões "Sort by" e formulário de novo review (ver bloco `Start Product Reviews` até `End Product Reviews`).

##### 2.3.7 Related Products

Reduzir de 5 para **4 cards**, todos com card `cs_product_card cs_style_1 cs_radius_12` (mesmo template do template original — `cs_style_1` é mais compacto e funciona melhor em related).

**Copy:** 4 produtos da mesma vertical do produto principal (Moda, já que produto-âncora é vestido):

| # | Categoria | Título | Preço | Rating | Imagem (path final) |
|---|---|---|---|---|---|
| 1 | ÉLEVRA MODA | Blazer Estruturado Vinho Rosé | R$ 689,00 | 4.8 | `assets/images/moda/produto_02.png` |
| 2 | ÉLEVRA MODA | Calça Alfaiataria Bege | R$ 459,00 | 4.7 | `assets/images/moda/produto_03.png` |
| 3 | ÉLEVRA MODA | Camisa Seda Marfim | R$ 389,00 | 4.8 | `assets/images/moda/produto_04.png` |
| 4 | ÉLEVRA MODA | Saia Plissada Champagne | R$ 329,00 | 4.6 | `assets/images/moda/produto_05.png` |

**`cs_rating_number`:** manter `<span>(X.X/5)</span>` (igual ao padrão pós-Make), **remover** o segundo `<span> | NNN Reviews</span>`.

**Título da seção:** trocar `Related Products` por `Você também pode gostar`.

**Container do grid:** alterar `cs_grid_5_column` para `cs_grid_4_column` (se a classe não existir, usar `cs_grid_style_2` que já está em uso nas outras páginas).

##### 2.3.8 Imagens TODO

```
TODO Guilherme:
- assets/images/details/produto_principal_01.png
- assets/images/details/produto_principal_02.png
- assets/images/details/produto_principal_03.png
- assets/images/details/produto_principal_04.png
- assets/images/moda/produto_05.png (related #4 — produtos 01-04 já existem)
```

---

#### 2.4 Sincronização e ajustes nas páginas-âncora

Após editar shop e PDP:

- [ ] Conferir em `index.html` que o link "Descubra a curadoria" (CTA principal) aponta para `shop.html` (atual: confirmar). Se ainda aponta para `#`, trocar.
- [ ] Conferir que os cards de produto em `index.html`, `moda.html`, `fit.html`, `make.html` apontam para `product-details.html` (atual: já apontam — só validar com grep).
- [ ] Re-rodar diff de header/cart/footer entre as 6 páginas (index, moda, fit, make, shop, product-details). **Obrigatório resultado: zero diff.**

---

#### 2.5 Notas de implementação

Aplicar a técnica **per-block transform** de §1.6:
- **shop.html grid:** boundary `<div class="cs_grid_col">` × 12.
- **product-details.html related products:** boundary `<div class="cs_grid_col">` × 4.
- **Galeria PDP:** boundary `<div class="cs_single_product_thumb_item cs_product_zoom">` × 4 (principal) + `<div class="cs_single_product_thumb_mini">` × 4 (mini).

**Atenção especial em PDP:** o bloco `cs_btn_group_1` tem 3 elementos (ADD TO BAG, BUY NOW, wishlist). Spec diz remover BUY NOW — mas o markup tem inline-flex, então remover sem ajustar pode quebrar layout. **Verificar visualmente** que o ADD TO BAG fica com largura adequada (não esticado por toda a row); se necessário, adicionar `style="max-width: 320px;"` no botão.

**Não tocar:** `<svg>` internos dos botões (heart, cart, sort, etc.) — manter intactos.

---

#### 2.6 Critérios de aceite (Fase 2)

**shop.html:**
- [ ] `<head>` carrega `elevra-theme.css` depois de `style.css`
- [ ] Header byte-a-byte idêntico ao de `index.html` (sem top-bar, sem mega-menu)
- [ ] Cart drawer presente
- [ ] Footer byte-a-byte idêntico
- [ ] Breadcrumb hero "Curadoria Élevra" com bg `shop_hero.jpeg`
- [ ] Sidebar com exatamente 5 widgets na ordem: Vertical, Categorias, Faixa de Preço, Tamanho, Avaliação
- [ ] Grid com **12 cards** (4 Moda + 4 Fit + 4 Make)
- [ ] Cada card aponta para `product-details.html`
- [ ] Categoria badge linka para a vertical correta (`moda.html`, `fit.html`, `make.html`)
- [ ] Título: `Élevra — Curadoria completa: Moda, Fit, Make`
- [ ] Bloco newsletter removido
- [ ] Nenhum link para `home-v2.html`, `shop-v2.html`, etc.
- [ ] Zero erro no console (imagens 404 OK conforme TODO)

**product-details.html:**
- [ ] `<head>` carrega `elevra-theme.css` depois de `style.css`
- [ ] Inclui `jquery.zoom.js` no fim
- [ ] Header e footer byte-a-byte idênticos a `index.html`
- [ ] Cart drawer presente
- [ ] Breadcrumb: Início › Curadoria › Vestido Midi Champagne
- [ ] Galeria com 4 thumbs principais + 4 mini, com classe `cs_product_zoom`
- [ ] Coluna info: categoria `ÉLEVRA MODA`, título `Vestido Midi Champagne`, rating 4.9, preço R$ 549,00 sem desconto
- [ ] **Sem** "Reviews count", "Sold count", "Discount badge", vouchers, BUY NOW
- [ ] Quantity selector inicia em `1`
- [ ] CTA único "ADICIONAR À SACOLA" + heart wishlist
- [ ] Tabs: Descrição · Composição · Cuidados (não Ingredients/How to Use)
- [ ] Reviews section: estado vazio "Ainda não há avaliações"
- [ ] Sem lista de reviews + sem form de novo review + sem distribuição 5/4/3/2/1 stars
- [ ] Related Products: 4 cards Moda, título "Você também pode gostar"
- [ ] Título da página: `Élevra — Vestido Midi Champagne`
- [ ] Zero erro no console

**Sincronização (todas as 6 páginas):**
- [ ] `diff` de bloco `<header>`: 0 linhas entre todas as combinações
- [ ] `diff` de bloco `<div class="cs_cart_card_wrap">`: 0 linhas
- [ ] `diff` de bloco `<footer>`: 0 linhas
- [ ] CTA "Descubra a curadoria" do `index.html` aponta para `shop.html`

**Limpeza geral:**
- [ ] Nenhuma menção a `Glowify`, `Laralink`, `Privelle`, `GLOW15`, `BEAUTY20`, `glow_*`, `Discover Our Beauty Collection` em shop.html ou product-details.html
- [ ] Texto 100% pt-BR
- [ ] Atualizar tabela §2: `shop.html` 🟡 → ✅ e `product-details.html` 🟡 → ✅
- [ ] Adicionar entrada no histórico §8

---

### Fase 3 — Acesso e wishlist ✅ COMPLETA
**Objetivo:** adaptar `login.html`, `signup.html` e `wishlist.html` ao padrão Élevra. Front pronto para auth real, sem backend (placeholders documentados como TODO).

**Arquivos que serão tocados:**
- ✏️ Editar: `Glowify - Template/login.html` (590 linhas → reduz)
- ✏️ Editar: `Glowify - Template/signup.html` (595 linhas → reduz)
- ✏️ Editar: `Glowify - Template/wishlist.html` (764 linhas → reduz drasticamente, vai virar estado vazio)

**Arquivos NÃO tocar:** `elevra-theme.css`, `style.css`, `main.js`, qualquer outro `.html`.

**Decisões da fase (aprovadas 2026-05-08):**
1. **Login social:** botões "Continuar com Google" e "Continuar com Facebook" em login.html e signup.html. **Apenas visuais** (sem OAuth, sem JS funcional). TODO de backend documentado.
2. **Wishlist:** estado vazio puro. Sem cards pré-favoritados, sem mock de "5 produtos".
3. **Reset de senha:** modal inline em `login.html` (não cria página nova). Submit visual mostra mensagem de sucesso fake ("Se este email estiver cadastrado, você receberá um link em instantes"). TODO backend.
4. **Estratégia geral de auth:** front 100% pronto, todos os submits e botões sociais com `data-todo="backend-auth"` para o backend posterior conectar facilmente.

---

#### 3.1 Setup geral comum às 3 páginas

**`<head>`:** seguir §3.1.
- Title login: `Élevra — Entrar na sua conta`
- Title signup: `Élevra — Criar conta`
- Title wishlist: `Élevra — Meus Favoritos`
- `lang="pt-BR"`, `<meta name="author" content="Élevra">`, favicon padrão.

**Header / cart drawer / footer:** copiar **byte-a-byte de `index.html`** (§3.2/3.3/3.4). O footer atual de login/signup/wishlist é `cs_footer cs_style_2 cs_type_1` (Glowify escuro) — substituir pelo `cs_footer cs_style_1 ... cs_white_bg` do index.

**Scripts:** padrão §3.5 (jquery, slick, select2, main.js). Não precisa de zoom.

---

#### 3.2 `login.html`

##### 3.2.1 Remoções

| Bloco | Localização (~linha) | Por quê |
|---|---|---|
| Header inteiro (top-bar + bottom-header) | 20-426 | Substituir por `el-header-minimal` |
| Breadcrumb hero "Member Login" com bg | 427-437 | Substituir por hero compacto §3.2.2 |
| Imagem lateral do card (`<img src="login_img.jpeg">`) e seu wrapper col-lg-7 | ~442-444 | Layout vai virar centralizado de coluna única (mais elegante para form de login) |
| Footer escuro Glowify | 480-583 | Substituir pelo footer Élevra |

##### 3.2.2 Hero

```html
<!-- TODO Guilherme: adicionar assets/images/login_hero.jpeg (hero compacto) -->
<div class="cs_breadcamp_wrap cs_style_2 cs_bg_filed" data-src="assets/images/login_hero.jpeg">
  <div class="container">
    <div class="cs_breadcamp_in">
      <h1 class="cs_breadcamp_title cs_fs_36 cs_semibold cs_white_color">Bem-vinda de volta</h1>
      <ol class="breadcrumb cs_fs_18 mb-0 cs_white_color">
        <li class="breadcrumb-item"><a href="index.html">Início</a></li>
        <li class="breadcrumb-item active">Entrar</li>
      </ol>
    </div>
  </div>
</div>
```

##### 3.2.3 Card de login (coluna única centralizada)

Substituir o bloco `cs_login_card` inteiro por:

```html
<div class="cs_height_80 cs_height_lg_80"></div>
<div class="container">
  <div class="cs_login_card cs_radius_10" style="max-width: 480px; margin: 0 auto; padding: 48px 40px; background: #fff; box-shadow: 0 4px 24px rgba(110,77,85,0.08);">
    <h2 class="cs_fs_36 cs_medium cs_primary_color text-center" style="margin-bottom: 8px;">Entrar</h2>
    <p class="cs_light text-center mb-0">Acesse sua conta Élevra</p>
    <div class="cs_height_30 cs_height_lg_20"></div>

    <form action="#" data-todo="backend-auth-login">
      <label class="cs_semibold">E-mail<span class="cs_accent_color">*</span></label>
      <input type="email" class="cs_form_field" placeholder="seu@email.com" required>
      <div class="cs_height_20 cs_height_lg_20"></div>

      <label class="cs_semibold">Senha<span class="cs_accent_color">*</span></label>
      <div class="cs_password">
        <input type="password" class="cs_password_input cs_form_field" required>
        <button class="cs_eye_btn" type="button">
          <!-- preserve SVG do eye toggle do template original -->
        </button>
      </div>

      <div class="cs_height_24 cs_height_lg_20"></div>
      <div class="cs_login_card_row_1 cs_light">
        <div class="cs_custom_checkbox cs_style_1">
          <input type="checkbox" id="remember">
          <span>Lembrar de mim</span>
        </div>
        <a href="#" class="cs_accent_color cs_semibold" id="forgot_password_trigger">Esqueceu sua senha?</a>
      </div>

      <div class="cs_height_30 cs_height_lg_30"></div>
      <button type="submit" class="cs_btn cs_style_1 cs_fs_18 cs_medium w-100">ENTRAR</button>
    </form>

    <!-- Divider OU -->
    <div class="cs_height_30 cs_height_lg_30"></div>
    <div style="display: flex; align-items: center; gap: 16px;">
      <span style="flex: 1; height: 1px; background: rgba(110,77,85,0.15);"></span>
      <span class="cs_light cs_ternary_color cs_fs_14">ou</span>
      <span style="flex: 1; height: 1px; background: rgba(110,77,85,0.15);"></span>
    </div>
    <div class="cs_height_24 cs_height_lg_20"></div>

    <!-- Botões sociais — placeholder visual, sem OAuth -->
    <button type="button" class="cs_btn cs_style_2 cs_fs_16 cs_medium w-100" data-todo="backend-auth-google" style="display: flex; align-items: center; justify-content: center; gap: 12px; background: #fff; border: 1px solid rgba(110,77,85,0.2); color: var(--el-preto);">
      <svg width="18" height="18" viewBox="0 0 18 18" xmlns="http://www.w3.org/2000/svg">
        <path d="M17.64 9.2c0-.637-.057-1.251-.164-1.84H9v3.481h4.844c-.209 1.125-.843 2.078-1.796 2.717v2.258h2.908c1.702-1.567 2.684-3.874 2.684-6.615z" fill="#4285F4"/>
        <path d="M9 18c2.43 0 4.467-.806 5.956-2.18l-2.908-2.259c-.806.54-1.837.86-3.048.86-2.344 0-4.328-1.584-5.036-3.711H.957v2.332C2.438 15.983 5.482 18 9 18z" fill="#34A853"/>
        <path d="M3.964 10.71A5.41 5.41 0 0 1 3.682 9c0-.593.102-1.17.282-1.71V4.958H.957A8.996 8.996 0 0 0 0 9c0 1.452.348 2.827.957 4.042l3.007-2.332z" fill="#FBBC05"/>
        <path d="M9 3.58c1.321 0 2.508.454 3.44 1.345l2.582-2.58C13.463.891 11.426 0 9 0 5.482 0 2.438 2.017.957 4.958L3.964 7.29C4.672 5.163 6.656 3.58 9 3.58z" fill="#EA4335"/>
      </svg>
      Continuar com Google
    </button>
    <div class="cs_height_12 cs_height_lg_12"></div>
    <button type="button" class="cs_btn cs_style_2 cs_fs_16 cs_medium w-100" data-todo="backend-auth-facebook" style="display: flex; align-items: center; justify-content: center; gap: 12px; background: #1877F2; border: 1px solid #1877F2; color: #fff;">
      <svg width="18" height="18" viewBox="0 0 24 24" fill="#fff" xmlns="http://www.w3.org/2000/svg">
        <path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/>
      </svg>
      Continuar com Facebook
    </button>

    <div class="cs_height_30 cs_height_lg_30"></div>
    <p class="mb-0 cs_light cs_primary_color text-center">Ainda não tem conta? <a href="signup.html" class="cs_accent_color cs_semibold">Cadastre-se</a></p>
  </div>
</div>
<div class="cs_height_120 cs_height_lg_80"></div>
```

##### 3.2.4 Modal "Esqueci minha senha"

Adicionar **antes do `</body>`** (depois do footer, antes dos scripts):

```html
<!-- Modal Esqueci minha senha -->
<div id="forgot_password_modal" style="display: none; position: fixed; inset: 0; z-index: 9999; background: rgba(30,27,28,0.6); align-items: center; justify-content: center; padding: 20px;">
  <div style="background: #fff; max-width: 460px; width: 100%; border-radius: 10px; padding: 40px 32px; position: relative; box-shadow: 0 12px 40px rgba(0,0,0,0.2);">
    <button type="button" id="forgot_password_close" style="position: absolute; top: 16px; right: 16px; background: none; border: none; font-size: 24px; color: var(--el-preto); cursor: pointer; line-height: 1;">&times;</button>

    <div id="forgot_password_form_wrap">
      <h3 class="cs_fs_24 cs_medium cs_primary_color" style="margin-bottom: 8px;">Recuperar senha</h3>
      <p class="cs_light cs_fs_14" style="margin-bottom: 24px;">Informe o e-mail cadastrado e enviaremos um link para redefinir sua senha.</p>
      <form id="forgot_password_form" data-todo="backend-auth-forgot">
        <label class="cs_semibold">E-mail<span class="cs_accent_color">*</span></label>
        <input type="email" class="cs_form_field" placeholder="seu@email.com" required>
        <div class="cs_height_24 cs_height_lg_20"></div>
        <button type="submit" class="cs_btn cs_style_1 cs_fs_16 cs_medium w-100">ENVIAR LINK DE RECUPERAÇÃO</button>
      </form>
    </div>

    <div id="forgot_password_success" style="display: none; text-align: center;">
      <div style="font-size: 48px; color: var(--el-rose-gold); margin-bottom: 12px;">✓</div>
      <h3 class="cs_fs_24 cs_medium cs_primary_color" style="margin-bottom: 12px;">Verifique seu e-mail</h3>
      <p class="cs_light cs_fs_14" style="margin-bottom: 24px;">Se este e-mail estiver cadastrado, você receberá um link de recuperação em instantes.</p>
      <button type="button" id="forgot_password_done" class="cs_btn cs_style_2 cs_fs_16 cs_medium w-100">FECHAR</button>
    </div>
  </div>
</div>

<script>
  // Modal de recuperação de senha — placeholder front-only.
  // TODO backend: trocar o handler do submit por POST /api/auth/forgot-password
  (function() {
    var modal = document.getElementById('forgot_password_modal');
    var trigger = document.getElementById('forgot_password_trigger');
    var closeBtn = document.getElementById('forgot_password_close');
    var doneBtn = document.getElementById('forgot_password_done');
    var formWrap = document.getElementById('forgot_password_form_wrap');
    var successWrap = document.getElementById('forgot_password_success');
    var form = document.getElementById('forgot_password_form');

    function open() { modal.style.display = 'flex'; document.body.style.overflow = 'hidden'; }
    function close() { modal.style.display = 'none'; document.body.style.overflow = ''; formWrap.style.display = 'block'; successWrap.style.display = 'none'; form.reset(); }

    if (trigger) trigger.addEventListener('click', function(e) { e.preventDefault(); open(); });
    if (closeBtn) closeBtn.addEventListener('click', close);
    if (doneBtn) doneBtn.addEventListener('click', close);
    modal.addEventListener('click', function(e) { if (e.target === modal) close(); });
    if (form) form.addEventListener('submit', function(e) {
      e.preventDefault();
      formWrap.style.display = 'none';
      successWrap.style.display = 'block';
    });
  })();
</script>
```

##### 3.2.5 Imagens TODO em login.html

- `assets/images/login_hero.jpeg` (hero compacto)

---

#### 3.3 `signup.html`

##### 3.3.1 Remoções

Mesmo padrão de §3.2.1: header Glowify, breadcrumb hero gigante, imagem lateral do card (`signup_img.jpeg` está no `data-src` do wrap — remover wrapper e simplificar para coluna única), footer escuro.

**Atenção:** o template original tem o botão final do form com texto `LOG IN` (typo do Glowify). Trocar por `CRIAR CONTA`.

##### 3.3.2 Hero

```html
<!-- TODO Guilherme: adicionar assets/images/signup_hero.jpeg -->
<div class="cs_breadcamp_wrap cs_style_2 cs_bg_filed" data-src="assets/images/signup_hero.jpeg">
  <div class="container">
    <div class="cs_breadcamp_in">
      <h1 class="cs_breadcamp_title cs_fs_36 cs_semibold cs_white_color">Crie sua conta Élevra</h1>
      <ol class="breadcrumb cs_fs_18 mb-0 cs_white_color">
        <li class="breadcrumb-item"><a href="index.html">Início</a></li>
        <li class="breadcrumb-item active">Cadastrar</li>
      </ol>
    </div>
  </div>
</div>
```

##### 3.3.3 Card de cadastro

Mesmo padrão visual de §3.2.3 (coluna única `max-width: 480px`, centralizado, mesma `box-shadow`), com form:

```html
<form action="#" data-todo="backend-auth-signup">
  <label class="cs_semibold">Nome completo<span class="cs_accent_color">*</span></label>
  <input type="text" class="cs_form_field" required>
  <div class="cs_height_20 cs_height_lg_20"></div>

  <label class="cs_semibold">E-mail<span class="cs_accent_color">*</span></label>
  <input type="email" class="cs_form_field" placeholder="seu@email.com" required>
  <div class="cs_height_20 cs_height_lg_20"></div>

  <label class="cs_semibold">Senha<span class="cs_accent_color">*</span></label>
  <div class="cs_password">
    <input type="password" class="cs_password_input cs_form_field" required minlength="8">
    <button class="cs_eye_btn" type="button"><!-- SVG eye --></button>
  </div>
  <p class="cs_light cs_fs_14 cs_ternary_color" style="margin-top: 6px;">Mínimo 8 caracteres.</p>

  <div class="cs_height_20 cs_height_lg_20"></div>
  <label class="cs_semibold">Confirmar senha<span class="cs_accent_color">*</span></label>
  <div class="cs_password">
    <input type="password" class="cs_password_input cs_form_field" required>
    <button class="cs_eye_btn" type="button"><!-- SVG eye --></button>
  </div>

  <div class="cs_height_24 cs_height_lg_20"></div>
  <div class="cs_custom_checkbox cs_style_1 cs_light">
    <input type="checkbox" id="terms_accept" required>
    <span>Li e aceito os <a href="#" class="cs_accent_color">Termos de Uso</a> e a <a href="#" class="cs_accent_color">Política de Privacidade</a></span>
  </div>

  <div class="cs_height_16 cs_height_lg_16"></div>
  <div class="cs_custom_checkbox cs_style_1 cs_light">
    <input type="checkbox" id="newsletter_optin">
    <span>Quero receber novidades, lançamentos e ofertas exclusivas Élevra</span>
  </div>

  <div class="cs_height_30 cs_height_lg_30"></div>
  <button type="submit" class="cs_btn cs_style_1 cs_fs_18 cs_medium w-100">CRIAR CONTA</button>
</form>
```

Após o form, **mesmo bloco de divider "ou" + 2 botões sociais de §3.2.3** (Google + Facebook). Texto dos botões pode ser idêntico ("Continuar com Google" / "Continuar com Facebook") — funciona tanto para login quanto signup.

Link no final: `Já tem conta? <a href="login.html">Entrar</a>`.

##### 3.3.4 Imagens TODO em signup.html

- `assets/images/signup_hero.jpeg`

---

#### 3.4 `wishlist.html`

##### 3.4.1 Remoções (massivas)

| Bloco | Localização (~linha) | Por quê |
|---|---|---|
| Header inteiro (top-bar + bottom-header) | 20-426 | Substituir por `el-header-minimal` |
| Breadcrumb hero "Your Glowify Wish List" | 427-440 | Substituir por hero compacto §3.4.2 |
| Cabeçalho `MY WISHLIST (5)` | ~443 | Substituir por título Élevra §3.4.3 |
| Grid `cs_grid_5_column` inteiro com 5 cards e botões REMOVE | 444 até início do footer (~653) | Decisão #2: estado vazio |
| Footer escuro Glowify | 654-757 | Substituir pelo footer Élevra |

##### 3.4.2 Hero

```html
<!-- TODO Guilherme: adicionar assets/images/wishlist_hero.jpeg -->
<div class="cs_breadcamp_wrap cs_style_2 cs_bg_filed" data-src="assets/images/wishlist_hero.jpeg">
  <div class="container">
    <div class="cs_breadcamp_in">
      <h1 class="cs_breadcamp_title cs_fs_36 cs_semibold cs_white_color">Meus Favoritos</h1>
      <ol class="breadcrumb cs_fs_18 mb-0 cs_white_color">
        <li class="breadcrumb-item"><a href="index.html">Início</a></li>
        <li class="breadcrumb-item active">Favoritos</li>
      </ol>
    </div>
  </div>
</div>
```

##### 3.4.3 Estado vazio

```html
<div class="cs_height_120 cs_height_lg_80"></div>
<div class="container">
  <div style="text-align: center; max-width: 480px; margin: 0 auto;">
    <!-- Ícone coração grande em rose-gold -->
    <svg width="80" height="72" viewBox="0 0 80 72" fill="none" xmlns="http://www.w3.org/2000/svg" style="opacity: 0.45;">
      <path d="M40 71.5489C38.8611 71.5489 37.7631 71.1369 36.9074 70.3873C33.6755 67.5613 30.5597 64.9056 27.8107 62.5631L27.7967 62.5507C19.7369 55.6829 12.7771 49.7512 7.93455 43.9085C2.52137 37.3764 0 31.1831 0 24.4174C0 17.8439 2.25403 11.7794 6.34643 7.34033C10.4877 2.84876 16.17 0.375 22.3486 0.375C26.9666 0.375 31.1957 1.83496 34.9182 4.71401C36.7969 6.16723 38.4998 7.94579 40 10.0205C41.5008 7.94579 43.2031 6.16723 45.0824 4.71401C48.8049 1.83496 53.034 0.375 57.652 0.375C63.83 0.375 69.5128 2.84876 73.6541 7.34033C77.7465 11.7794 80 17.8439 80 24.4174C80 31.1831 77.4791 37.3764 72.0659 43.9082C67.2238 49.7512 60.2643 55.6826 52.2061 62.5495C49.452 64.8961 46.331 67.5571 43.0921 70.3886C42.2369 71.1369 41.1383 71.5489 40 71.5489Z" fill="#B88A7A"/>
    </svg>
    <div class="cs_height_24 cs_height_lg_24"></div>
    <h2 class="cs_fs_36 cs_medium cs_primary_color" style="margin-bottom: 12px;">Sua lista de favoritos está vazia</h2>
    <p class="cs_light cs_fs_18">Salve aqui as peças que você quer guardar para depois.</p>
    <div class="cs_height_30 cs_height_lg_24"></div>
    <a href="shop.html" class="cs_btn cs_style_1 cs_fs_18 cs_medium" style="display: inline-block; padding: 16px 40px;">EXPLORAR CURADORIA</a>
  </div>
</div>
<div class="cs_height_150 cs_height_lg_80"></div>
```

##### 3.4.4 Imagens TODO em wishlist.html

- `assets/images/wishlist_hero.jpeg`

---

#### 3.5 Notas de implementação

- **`cs_form_field`** já existe no `style.css` do Glowify. Não inventar nova classe.
- **`cs_password` + `cs_eye_btn`** já tem JS no `main.js` (toggle visibility). Preservar exatamente o SVG do template — não substituir.
- **`data-todo="backend-auth-*"`** é a convenção desta fase para marcar pontos de integração: `login`, `signup`, `forgot`, `google`, `facebook`. O backend de auth (fase futura) usa um grep `data-todo=` para encontrar todos os pontos de plug.
- **Botões sociais:** usar exatamente os SVG fornecidos em §3.2.3 (multicolor para Google, monocromático branco sobre fundo `#1877F2` para Facebook). Não substituir por ícones FontAwesome — eles ficam genéricos demais para login social premium.
- **Modal:** o JS é vanilla puro, ~30 linhas. Não depende de jQuery. Pode ser inline (como mostrado) ou movido para um `<script>` separado se preferir, mas inline mantém o modal autocontido em `login.html`.
- **Sincronização:** após F3, **9 páginas** terão header/cart/footer idênticos (index, moda, fit, make, shop, product-details, login, signup, wishlist). Re-rodar o diff de §1.5.

---

#### 3.6 Critérios de aceite (Fase 3)

**login.html:**
- [ ] `<head>` carrega `elevra-theme.css` depois de `style.css`
- [ ] Header / cart drawer / footer byte-a-byte idênticos a `index.html`
- [ ] Hero compacto `cs_breadcamp_wrap cs_style_2` com título "Bem-vinda de volta"
- [ ] Card centralizado coluna única (sem imagem lateral)
- [ ] Form: e-mail + senha (com eye toggle preservado) + Lembrar de mim + Esqueceu sua senha?
- [ ] Botão "ENTRAR" full width
- [ ] Divider "ou"
- [ ] Botão Google (SVG colorido oficial) e Facebook (SVG branco em fundo azul oficial)
- [ ] Atributos `data-todo="backend-auth-login"`, `data-todo="backend-auth-google"`, `data-todo="backend-auth-facebook"` presentes
- [ ] Link "Cadastre-se" → `signup.html`
- [ ] Modal `#forgot_password_modal` presente no DOM (display:none por default)
- [ ] Trigger "Esqueceu sua senha?" abre o modal
- [ ] Submit do modal mostra estado de sucesso fake
- [ ] Tecla Esc / clique fora / × fecha o modal
- [ ] Title: `Élevra — Entrar na sua conta`

**signup.html:**
- [ ] Mesmas validações de header/footer/cart/hero
- [ ] Form: Nome completo + E-mail + Senha (mín 8) + Confirmar senha (ambos com eye toggle)
- [ ] Checkbox obrigatório "Aceito Termos e Política"
- [ ] Checkbox opcional "Receber novidades"
- [ ] Botão "CRIAR CONTA" (não "LOG IN")
- [ ] Botões sociais idênticos aos do login
- [ ] Link "Entrar" → `login.html`
- [ ] Title: `Élevra — Criar conta`

**wishlist.html:**
- [ ] Mesmas validações de header/footer/cart/hero
- [ ] Hero "Meus Favoritos" com breadcrumb Início › Favoritos
- [ ] Estado vazio centralizado: ícone coração rose-gold + título + subtítulo + CTA
- [ ] Botão "EXPLORAR CURADORIA" → `shop.html`
- [ ] **Zero** cards de produto na página
- [ ] Title: `Élevra — Meus Favoritos`

**Sincronização (9 páginas):**
- [ ] `diff` de bloco `<header>`: 0 linhas em todas as 8 comparações com `index.html`
- [ ] `diff` de bloco `<div class="cs_cart_card_wrap">`: 0 linhas
- [ ] `diff` de bloco `<footer>`: 0 linhas

**Limpeza geral:**
- [ ] Nenhuma menção a `Glowify`, `Laralink`, `Privelle`, `Member Login`, `Sign-Up for a Radiant`, `Your Glowify Wish List`, `MY WISHLIST`, `WELCOME BACK`, `Don't have an account`, `Login Here`, `LOG IN` (botão signup), `MAKEUP TOOLS`, `Pro-Blend Makeup Brushes`
- [ ] Texto 100% pt-BR
- [ ] Atualizar tabela §2: `login.html`, `signup.html`, `wishlist.html` 🟡 → ✅
- [ ] Adicionar entrada no histórico §8

---

### Fase 4 — Carrinho e checkout ✅ COMPLETA 🚨 ZONA CRÍTICA

> **Atenção (`AGENTS.md` §Checkout/Pagamentos):** alterações aqui exigem cuidado extra. Sem backend, **tudo é placeholder visual** — não simular gateway, não calcular frete real, não persistir nada. O front fica pronto para o backend conectar via convenção `data-todo="backend-checkout-*"`.

**Objetivo:** adaptar `cart.html` (preenchido com 3 produtos placeholder) e `checkout.html` (single-page Brasil-specific com Pix/Cartão/Boleto). Botão final "Finalizar compra" aponta para `#`.

**Arquivos que serão tocados:**
- ✏️ Editar: `Glowify - Template/cart.html` (855 linhas → reduz)
- ✏️ Editar: `Glowify - Template/checkout.html` (719 linhas → reduz)

**Arquivos NÃO tocar:** `elevra-theme.css`, `style.css`, `main.js`, qualquer outro `.html`.

**Decisões da fase (aprovadas 2026-05-08):**
1. **Carrinho preenchido** com 3 produtos (1 Moda + 1 Fit + 1 Make) — UX revisável.
2. **Cálculo de frete:** campo CEP + botão "Calcular" no carrinho com `data-todo="backend-shipping"`.
3. **Cupom:** campo "Aplicar cupom" no carrinho, sem códigos hardcoded, com `data-todo="backend-coupon"`.
4. **Métodos de pagamento:** Pix + Cartão de Crédito (até 6× sem juros) + Boleto Bancário (radio buttons).
5. **Estrutura checkout:** single page com seções Endereço → Pagamento → Resumo (lateral fixa).
6. **Confirmação pós-compra:** **não criar** `order-confirmation.html` agora. Botão "Finalizar compra" → `#` com `data-todo="backend-checkout-submit"`.
7. **CPF obrigatório, endereço completo BR, sem campo País** (assumido BR).
8. **Subtotal/Total estáticos** (números coerentes hardcoded).
9. **Quantidade nos itens:** botões + / − funcionam visualmente, **sem recalcular totais** (data-todo).
10. **Botão "Remover" por item:** JS pequeno apenas esconde o item (`display: none`), sem recalcular.
11. **Remover seleção parcial** ("select all" + checkbox por item) — todos os itens vão para checkout. Manter só botão "Limpar carrinho" no topo.

---

#### 4.1 Setup geral comum às 2 páginas

**`<head>`:** seguir §3.1.
- Title cart: `Élevra — Sua sacola`
- Title checkout: `Élevra — Finalizar pedido`
- `lang="pt-BR"`, `<meta name="author" content="Élevra">`, favicon padrão.

**Header / cart drawer / footer:** copiar **byte-a-byte de `index.html`** (§3.2/3.3/3.4). Cuidado especial: o footer atual de cart/checkout é `cs_footer cs_style_2` (escuro, com newsletter) — substituir pelo `cs_footer cs_style_1 ... cs_white_bg` do index.

**Scripts:** padrão §3.5 (sem zoom).

---

#### 4.2 `cart.html`

##### 4.2.1 Remoções

| Bloco | Localização (~linha) | Por quê |
|---|---|---|
| Header inteiro (Glowify) | 20-426 | Substituir por `el-header-minimal` |
| Hero "Your Glowify Cart" | 427-440 | Substituir por hero compacto §4.2.2 |
| `cs_cart_list_top` (select all + delete batch) | 447-455 | Decisão #11 — sem seleção parcial |
| Checkbox individual de cada item (`cs_custom_checkbox cs_style_1 cs_type_1` antes de cada `cs_product_card cs_style_11`) | dentro de cada `<li>` | Decisão #11 |
| Botão wishlist (`cs_like_btn`) dentro de cada item | dentro de cada `cs_product_card_right` | Manter funcional só no resumo, no carrinho desnecessário (cliente já decidiu comprar) |
| 2 últimos itens do carrinho (deixar só 3) | linhas ~601-697 | Decisão #1 — 3 itens |
| `Have a Promo Code?` + subtitle Glowify | ~702-703 | Substituir por copy pt-BR Élevra §4.2.4 |
| Linha "Total Item Values" do price list | 718-721 | Duplicação inútil de Subtotal |
| Linha "Total Discount" do price list | 722-725 | Sem desconto aplicado por default |
| Footer escuro Glowify | 745-848 | Substituir por footer Élevra padrão |

##### 4.2.2 Hero

```html
<!-- TODO Guilherme: adicionar assets/images/cart_hero.jpeg -->
<div class="cs_breadcamp_wrap cs_style_2 cs_bg_filed" data-src="assets/images/cart_hero.jpeg">
  <div class="container">
    <div class="cs_breadcamp_in">
      <h1 class="cs_breadcamp_title cs_fs_36 cs_semibold cs_white_color">Sua sacola</h1>
      <ol class="breadcrumb cs_fs_18 mb-0 cs_white_color">
        <li class="breadcrumb-item"><a href="index.html">Início</a></li>
        <li class="breadcrumb-item active">Sacola</li>
      </ol>
    </div>
  </div>
</div>
```

##### 4.2.3 Coluna esquerda — itens do carrinho (3 itens)

**Header da seção:**
```html
<div style="display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 16px;">
  <h2 class="cs_fs_36 cs_secondary_font cs_medium mb-0">Minha sacola <span class="cs_accent_color cs_fs_24">(3 itens)</span></h2>
  <button type="button" id="cart_clear_all" class="cs_delete_btn" data-todo="backend-cart-clear" style="background: none; border: none; color: var(--el-rose-gold); cursor: pointer; font-size: 14px; display: flex; align-items: center; gap: 6px;">
    <i class="fa-regular fa-trash-can"></i> Limpar sacola
  </button>
</div>
<div class="cs_height_40 cs_height_lg_40"></div>
```

**Lista de itens** — `<ul class="cs_cart_list cs_mp_0">` com 3 `<li>`:

| # | Vertical | Categoria badge | Título | Tamanho | Preço unit. | Qty | Imagem (path final) |
|---|---|---|---|---|---|---|---|
| 1 | Moda | ÉLEVRA MODA | Vestido Midi Champagne | 38 | R$ 549,00 | 1 | `assets/images/moda/produto_01.png` |
| 2 | Fit | ÉLEVRA FIT | Top Canelado Vinho Rosé | M | R$ 169,00 | 2 | `assets/images/fit/produto_01.png` |
| 3 | Make | ÉLEVRA MAKE | Base Sérum Champagne | Único | R$ 189,00 | 1 | `assets/images/make/produto_01.png` |

**Template per-item** (técnica per-block §1.6 — boundary `<li>` × 3):

```html
<li>
  <div class="cs_product_card cs_style_11 cs_radius_10">
    <a href="product-details.html" class="cs_product_thumb">
      <img src="{path-imagem}" alt="{título}">
    </a>
    <div class="cs_product_card_right">
      <div class="cs_product_category text-uppercase cs_fs_14 cs_light">
        <a href="{moda|fit|make}.html">{ÉLEVRA VERTICAL}</a>
      </div>
      <h2 class="cs_product_title cs_fs_24 cs_medium cs_secondary_font">
        <a href="product-details.html">{título}</a>
      </h2>
      <p class="cs_light cs_primary_color mb-0">Tamanho: {tamanho}</p>
      <p class="cs_product_price cs_fs_24 cs_primary_color cs_medium cs_accent_color">{preço}</p>
      <div class="cs_quantity cs_style_1" data-todo="backend-cart-quantity">
        <button class="cs_quantity_button cs_decrement"><!-- SVG menos --></button>
        <span class="cs_quantity_input cs_primary_color cs_medium">{qty}</span>
        <button class="cs_quantity_button cs_increment"><!-- SVG mais --></button>
      </div>
      <button type="button" class="cs_product_card_close cart_remove_btn" data-todo="backend-cart-remove" aria-label="Remover item">
        <!-- SVG × -->
      </button>
    </div>
  </div>
</li>
```

##### 4.2.4 Coluna direita — order card

**Substituir o bloco `cs_order_card` inteiro por:**

```html
<form action="checkout.html" class="cs_order_card cs_accent_light_bg cs_radius_10" data-todo="backend-cart-checkout">
  <h3 class="cs_order_card_title cs_fs_24 cs_medium cs_secondary_font">Resumo do pedido</h3>

  <!-- CEP / Frete -->
  <h4 class="cs_coupon_title cs_semibold cs_fs_16 cs_secondary_font">Calcular frete</h4>
  <p class="cs_coupon_subtitle cs_light">Informe seu CEP para ver opções de entrega.</p>
  <div class="cs_coupon_form">
    <input type="text" class="cs_coupon_input cs_light" placeholder="00000-000" id="cep_input" maxlength="9" data-todo="backend-shipping">
    <button class="cs_btn cs_style_1 cs_fs_18 cs_coupon_btn cs_medium" type="button" id="cep_calc_btn"><span>Calcular</span></button>
  </div>
  <p class="cs_light cs_fs_14 cs_ternary_color" style="margin-top: 8px;"><a href="#" class="cs_accent_color">Não sei meu CEP</a></p>

  <div class="cs_height_30 cs_height_lg_24"></div>

  <!-- Cupom -->
  <h4 class="cs_coupon_title cs_semibold cs_fs_16 cs_secondary_font">Cupom de desconto</h4>
  <p class="cs_coupon_subtitle cs_light">Insira seu código promocional.</p>
  <div class="cs_coupon_form">
    <input type="text" class="cs_coupon_input cs_light" placeholder="Digite seu cupom" data-todo="backend-coupon">
    <button class="cs_btn cs_style_2 cs_fs_18 cs_coupon_btn cs_medium" type="button"><span>Aplicar</span></button>
  </div>

  <div class="cs_height_40 cs_height_lg_30"></div>

  <!-- Resumo de valores -->
  <ul class="cs_card_price_list cs_mp_0">
    <li>
      <span class="cs_light">Subtotal (4 itens)</span>
      <span class="cs_semibold cs_primary_color">R$ 1.076,00</span>
    </li>
    <li>
      <span class="cs_light">Frete</span>
      <span class="cs_semibold cs_primary_color" id="shipping_value">A calcular</span>
    </li>
    <li class="cs_total_price">
      <span class="cs_medium cs_fs_24 cs_primary_color">Total</span>
      <span class="cs_medium cs_fs_24 cs_primary_color" id="total_value">R$ 1.076,00</span>
    </li>
  </ul>

  <div class="cs_height_30 cs_height_lg_24"></div>

  <!-- Notas opcionais -->
  <details style="margin-bottom: 24px;">
    <summary class="cs_light cs_primary_color" style="cursor: pointer; font-weight: 500;">Adicionar observação ao pedido (opcional)</summary>
    <textarea cols="30" rows="3" class="cs_order_note_input cs_light" placeholder="Instruções de entrega, mensagem para presente, etc." style="margin-top: 12px;"></textarea>
  </details>

  <button class="cs_btn cs_style_1 cs_fs_18 w-100" type="submit"><span>IR PARA CHECKOUT</span></button>
  <div class="cs_height_16 cs_height_lg_16"></div>
  <a href="shop.html" class="cs_text_btn cs_accent_color cs_medium" style="display: block; text-align: center; font-size: 14px;">← Continuar comprando</a>
</form>
```

**Cálculo:** Vestido R$ 549 + (Top R$ 169 × 2) + Base R$ 189 = R$ 549 + R$ 338 + R$ 189 = **R$ 1.076,00**. Subtotal exibe "(4 itens)" porque qty total = 1+2+1 = 4. Frete = "A calcular" (placeholder até o usuário clicar Calcular).

##### 4.2.5 JS inline para Remover item e Limpar sacola

Adicionar **antes do `</body>`**, depois dos scripts globais:

```html
<script>
  // Remover item da sacola — placeholder front-only.
  // TODO backend: trocar handler por DELETE /api/cart/items/:id e recalcular subtotal/frete/total via response.
  (function() {
    var removeButtons = document.querySelectorAll('.cart_remove_btn');
    removeButtons.forEach(function(btn) {
      btn.addEventListener('click', function() {
        var li = btn.closest('li');
        if (li) li.style.display = 'none';
      });
    });

    var clearBtn = document.getElementById('cart_clear_all');
    if (clearBtn) {
      clearBtn.addEventListener('click', function() {
        if (confirm('Tem certeza que deseja limpar sua sacola?')) {
          document.querySelectorAll('.cs_cart_list > li').forEach(function(li) {
            li.style.display = 'none';
          });
        }
      });
    }

    // CEP — máscara visual simples
    var cepInput = document.getElementById('cep_input');
    if (cepInput) {
      cepInput.addEventListener('input', function(e) {
        var v = e.target.value.replace(/\D/g, '');
        if (v.length > 5) v = v.slice(0, 5) + '-' + v.slice(5, 8);
        e.target.value = v;
      });
    }
  })();
</script>
```

##### 4.2.6 Imagens TODO em cart.html

- `assets/images/cart_hero.jpeg`

(Imagens dos produtos reaproveitam paths existentes de `moda/`, `fit/`, `make/`.)

---

#### 4.3 `checkout.html`

##### 4.3.1 Remoções

| Bloco | Localização (~linha) | Por quê |
|---|---|---|
| Header inteiro (Glowify) | 20-426 | Substituir |
| Hero "Complete Your Beauty Order" | 427-440 | Substituir §4.3.2 |
| Form Billing Details inteiro (First/Last Name, Email, Phone, Address textarea, City, State, ZIP, Country) | 444-499 | Substituir por form Brasil §4.3.3 |
| Seção "SHIPPING ADDRESS" + checkbox "Ship to a different address?" | 500-509 | Substituir por checkbox em pt-BR §4.3.3 |
| Linhas Order Summary com produtos Glowify (5 itens) | 514-555 | Substituir por 3 itens iguais ao carrinho §4.3.5 |
| 4 Payment Methods (Credit Card, PayPal, Google Pay, Cash on Delivery) | 576-601 | Substituir por Pix + Cartão + Boleto §4.3.6 |
| Footer escuro | 609-712 | Substituir |

##### 4.3.2 Hero

```html
<!-- TODO Guilherme: adicionar assets/images/checkout_hero.jpeg -->
<div class="cs_breadcamp_wrap cs_style_2 cs_bg_filed" data-src="assets/images/checkout_hero.jpeg">
  <div class="container">
    <div class="cs_breadcamp_in">
      <h1 class="cs_breadcamp_title cs_fs_36 cs_semibold cs_white_color">Finalizar pedido</h1>
      <ol class="breadcrumb cs_fs_18 mb-0 cs_white_color">
        <li class="breadcrumb-item"><a href="index.html">Início</a></li>
        <li class="breadcrumb-item"><a href="cart.html">Sacola</a></li>
        <li class="breadcrumb-item active">Finalizar</li>
      </ol>
    </div>
  </div>
</div>
```

##### 4.3.3 Coluna esquerda — Endereço de entrega + identificação

```html
<div class="col-lg-7">
  <form id="checkout_form" data-todo="backend-checkout-submit">
    <!-- Identificação -->
    <h2 class="cs_fs_36 cs_secondary_font cs_medium mb-0">Identificação</h2>
    <div class="cs_height_16 cs_height_lg_16"></div>
    <p class="cs_light cs_primary_color mb-0">Já tem conta? <a href="login.html" class="cs_accent_color cs_semibold">Entrar</a></p>
    <div class="cs_height_35 cs_height_lg_30"></div>

    <div class="row">
      <div class="col-lg-12">
        <label class="cs_semibold">Nome completo<span class="cs_accent_color">*</span></label>
        <input type="text" class="cs_form_field" required>
        <div class="cs_height_30 cs_height_lg_20"></div>
      </div>
      <div class="col-lg-6">
        <label class="cs_semibold">CPF<span class="cs_accent_color">*</span></label>
        <input type="text" class="cs_form_field" id="cpf_input" placeholder="000.000.000-00" maxlength="14" required>
        <div class="cs_height_30 cs_height_lg_20"></div>
      </div>
      <div class="col-lg-6">
        <label class="cs_semibold">Telefone<span class="cs_accent_color">*</span></label>
        <input type="tel" class="cs_form_field" id="phone_input" placeholder="(11) 99999-9999" maxlength="15" required>
        <div class="cs_height_30 cs_height_lg_20"></div>
      </div>
      <div class="col-lg-12">
        <label class="cs_semibold">E-mail<span class="cs_accent_color">*</span></label>
        <input type="email" class="cs_form_field" placeholder="seu@email.com" required>
        <div class="cs_height_30 cs_height_lg_20"></div>
      </div>
    </div>

    <div class="cs_height_30 cs_height_lg_20"></div>

    <!-- Endereço -->
    <h2 class="cs_fs_36 cs_secondary_font cs_medium mb-0">Endereço de entrega</h2>
    <div class="cs_height_35 cs_height_lg_30"></div>

    <div class="row">
      <div class="col-lg-4">
        <label class="cs_semibold">CEP<span class="cs_accent_color">*</span></label>
        <input type="text" class="cs_form_field" id="checkout_cep_input" placeholder="00000-000" maxlength="9" required data-todo="backend-cep-autocomplete">
        <p class="cs_light cs_fs_14 cs_ternary_color" style="margin-top: 6px;"><a href="#" class="cs_accent_color">Não sei meu CEP</a></p>
        <div class="cs_height_30 cs_height_lg_20"></div>
      </div>
      <div class="col-lg-8">
        <label class="cs_semibold">Rua / Avenida<span class="cs_accent_color">*</span></label>
        <input type="text" class="cs_form_field" required>
        <div class="cs_height_30 cs_height_lg_20"></div>
      </div>
      <div class="col-lg-4">
        <label class="cs_semibold">Número<span class="cs_accent_color">*</span></label>
        <input type="text" class="cs_form_field" required>
        <div class="cs_height_30 cs_height_lg_20"></div>
      </div>
      <div class="col-lg-8">
        <label class="cs_semibold">Complemento</label>
        <input type="text" class="cs_form_field" placeholder="Apto, bloco, referência">
        <div class="cs_height_30 cs_height_lg_20"></div>
      </div>
      <div class="col-lg-6">
        <label class="cs_semibold">Bairro<span class="cs_accent_color">*</span></label>
        <input type="text" class="cs_form_field" required>
        <div class="cs_height_30 cs_height_lg_20"></div>
      </div>
      <div class="col-lg-4">
        <label class="cs_semibold">Cidade<span class="cs_accent_color">*</span></label>
        <input type="text" class="cs_form_field" required>
        <div class="cs_height_30 cs_height_lg_20"></div>
      </div>
      <div class="col-lg-2">
        <label class="cs_semibold">UF<span class="cs_accent_color">*</span></label>
        <select class="cs_form_field" required>
          <option value="">UF</option>
          <option>AC</option><option>AL</option><option>AP</option><option>AM</option>
          <option>BA</option><option>CE</option><option>DF</option><option>ES</option>
          <option>GO</option><option>MA</option><option>MT</option><option>MS</option>
          <option>MG</option><option>PA</option><option>PB</option><option>PR</option>
          <option>PE</option><option>PI</option><option>RJ</option><option>RN</option>
          <option>RS</option><option>RO</option><option>RR</option><option>SC</option>
          <option>SP</option><option>SE</option><option>TO</option>
        </select>
        <div class="cs_height_30 cs_height_lg_20"></div>
      </div>
    </div>

    <div class="cs_custom_checkbox cs_style_1 cs_light">
      <input type="checkbox" id="billing_same_address">
      <span>Endereço de cobrança é o mesmo do entrega</span>
    </div>
  </form>
</div>
```

##### 4.3.4 Coluna direita — Order card

Estrutura geral:

```html
<div class="col-xxl-4 col-lg-5 offset-xxl-1">
  <div class="cs_order_card cs_accent_light_bg cs_radius_10">
    <h3 class="cs_fs_24 cs_medium cs_secondary_font mb-0">Resumo do pedido</h3>
    <div class="cs_height_8 cs_height_lg_8"></div>
    <p class="cs_light cs_fs_14 mb-0">3 produtos · 4 itens</p>
    <div class="cs_height_24 cs_height_lg_20"></div>

    <!-- Lista de itens (§4.3.5) -->
    <ul class="cs_mp_0 cs_order_summary">
      … 3 <li> …
    </ul>

    <div class="cs_height_30 cs_height_lg_24"></div>

    <!-- Totais -->
    <ul class="cs_card_price_list cs_type_1 cs_mp_0">
      <li>
        <span class="cs_light">Subtotal</span>
        <span class="cs_semibold cs_primary_color">R$ 1.076,00</span>
      </li>
      <li>
        <span class="cs_light">Frete (PAC, 5-7 dias úteis)</span>
        <span class="cs_semibold cs_primary_color">R$ 24,90</span>
      </li>
      <li class="cs_total_price">
        <span class="cs_fs_18 cs_primary_color cs_medium">Total</span>
        <span class="cs_fs_18 cs_primary_color cs_medium">R$ 1.100,90</span>
      </li>
    </ul>

    <div class="cs_height_50 cs_height_lg_40"></div>

    <!-- Pagamento (§4.3.6) -->
    <h3 class="cs_secondary_font cs_fs_24 cs_medium mb-0">Pagamento</h3>
    <div class="cs_height_8 cs_height_lg_8"></div>
    <p class="mb-0 cs_light">Escolha sua forma de pagamento:</p>
    <div class="cs_height_20 cs_height_lg_20"></div>
    <ul class="cs_payment_method_list cs_mp_0">
      … 3 <li> com radios e formulários condicionais …
    </ul>

    <div class="cs_height_40 cs_height_lg_30"></div>
    <button type="button" class="cs_btn cs_style_1 cs_fs_18 w-100" id="finalize_order_btn" data-todo="backend-checkout-submit"><span>FINALIZAR COMPRA</span></button>
    <div class="cs_height_16 cs_height_lg_12"></div>
    <p class="cs_light cs_fs_14 cs_ternary_color text-center mb-0">Ao finalizar, você concorda com nossos <a href="#" class="cs_accent_color">Termos de Uso</a>.</p>
  </div>
</div>
```

##### 4.3.5 Items do Order Summary (3 itens)

Mesmos 3 produtos do `cart.html`:

```html
<li>
  <div class="cs_order_summary_list_title">
    <h3 class="mb-0 cs_secondary_font cs_semibold cs_fs_16">Vestido Midi Champagne</h3>
    <h3 class="mb-0 cs_secondary_font cs_semibold cs_fs_16 cs_accent_color">R$ 549,00</h3>
  </div>
  <p>Tamanho: <span class="cs_primary_color">38</span></p>
  <p>Quantidade: 1</p>
</li>
<li>
  <div class="cs_order_summary_list_title">
    <h3 class="mb-0 cs_secondary_font cs_semibold cs_fs_16">Top Canelado Vinho Rosé</h3>
    <h3 class="mb-0 cs_secondary_font cs_semibold cs_fs_16 cs_accent_color">R$ 338,00</h3>
  </div>
  <p>Tamanho: <span class="cs_primary_color">M</span></p>
  <p>Quantidade: 2</p>
</li>
<li>
  <div class="cs_order_summary_list_title">
    <h3 class="mb-0 cs_secondary_font cs_semibold cs_fs_16">Base Sérum Champagne</h3>
    <h3 class="mb-0 cs_secondary_font cs_semibold cs_fs_16 cs_accent_color">R$ 189,00</h3>
  </div>
  <p>Tamanho: <span class="cs_primary_color">Único</span></p>
  <p>Quantidade: 1</p>
</li>
```

(Preço do Top: R$ 169 × 2 = R$ 338. Subtotal = 549 + 338 + 189 = R$ 1.076,00.)

##### 4.3.6 Métodos de pagamento (3 opções com forms condicionais)

```html
<ul class="cs_payment_method_list cs_mp_0">
  <!-- Pix -->
  <li style="border: 1px solid rgba(110,77,85,0.18); border-radius: 8px; padding: 16px; margin-bottom: 12px;">
    <div class="cs_custom_checkbox cs_style_1 cs_light">
      <input name="paymentMethod" type="radio" id="pay_pix" value="pix" checked>
      <span style="display: flex; align-items: center; gap: 10px;">
        <svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
          <path d="M5.283 18.36a3.5 3.5 0 0 0 2.493-1.032l3.6-3.6a.673.673 0 0 1 .926 0l3.617 3.617a3.474 3.474 0 0 0 2.493 1.032h.71l-4.56 4.56a3.616 3.616 0 0 1-5.085 0L4.913 18.36h.37zm13.13-12.992a3.5 3.5 0 0 0-2.493 1.032l-3.617 3.617a.685.685 0 0 1-.926 0L7.776 6.4A3.5 3.5 0 0 0 5.283 5.368h-.37l4.555-4.555a3.616 3.616 0 0 1 5.085 0l4.555 4.555h-.694zM2.04 9.51a3.617 3.617 0 0 0 0 5.085l4.555 4.555h.694a3.5 3.5 0 0 0 2.493-1.032l3.617-3.617a.685.685 0 0 1 .926 0l3.6 3.6a3.5 3.5 0 0 0 2.493 1.032h.694l4.555-4.555a3.617 3.617 0 0 0 0-5.085L20.107 4.95h-.694a3.5 3.5 0 0 0-2.493 1.032l-3.6 3.6a.673.673 0 0 1-.926 0l-3.617-3.617A3.5 3.5 0 0 0 6.284 4.93H5.59L2.04 9.51z" fill="#32BCAD"/>
        </svg>
        <span>
          <strong>Pix</strong>
          <span class="cs_light cs_fs_14" style="display: block; color: var(--ternary);">Aprovação imediata · sem taxas</span>
        </span>
      </span>
    </div>
  </li>

  <!-- Cartão -->
  <li style="border: 1px solid rgba(110,77,85,0.18); border-radius: 8px; padding: 16px; margin-bottom: 12px;">
    <div class="cs_custom_checkbox cs_style_1 cs_light">
      <input name="paymentMethod" type="radio" id="pay_card" value="card">
      <span style="display: flex; align-items: center; gap: 10px;">
        <i class="fa-regular fa-credit-card" style="color: var(--el-vinho); font-size: 22px;"></i>
        <span>
          <strong>Cartão de crédito</strong>
          <span class="cs_light cs_fs_14" style="display: block; color: var(--ternary);">Em até 6× sem juros</span>
        </span>
      </span>
    </div>
    <!-- Form do cartão (revelado quando radio selecionado) -->
    <div id="card_form_wrap" style="display: none; margin-top: 16px; padding-top: 16px; border-top: 1px solid rgba(110,77,85,0.12);" data-todo="backend-payment-card">
      <label class="cs_semibold cs_fs_14">Número do cartão</label>
      <input type="text" class="cs_form_field" placeholder="0000 0000 0000 0000" maxlength="19">
      <div class="cs_height_16 cs_height_lg_12"></div>
      <label class="cs_semibold cs_fs_14">Nome impresso no cartão</label>
      <input type="text" class="cs_form_field" placeholder="Como está escrito no cartão">
      <div class="cs_height_16 cs_height_lg_12"></div>
      <div class="row">
        <div class="col-6">
          <label class="cs_semibold cs_fs_14">Validade</label>
          <input type="text" class="cs_form_field" placeholder="MM/AA" maxlength="5">
        </div>
        <div class="col-6">
          <label class="cs_semibold cs_fs_14">CVV</label>
          <input type="text" class="cs_form_field" placeholder="000" maxlength="4">
        </div>
      </div>
      <div class="cs_height_16 cs_height_lg_12"></div>
      <label class="cs_semibold cs_fs_14">Parcelamento</label>
      <select class="cs_form_field">
        <option>1× R$ 1.100,90 (à vista)</option>
        <option>2× R$ 550,45 sem juros</option>
        <option>3× R$ 366,97 sem juros</option>
        <option>4× R$ 275,23 sem juros</option>
        <option>5× R$ 220,18 sem juros</option>
        <option>6× R$ 183,48 sem juros</option>
      </select>
    </div>
  </li>

  <!-- Boleto -->
  <li style="border: 1px solid rgba(110,77,85,0.18); border-radius: 8px; padding: 16px;">
    <div class="cs_custom_checkbox cs_style_1 cs_light">
      <input name="paymentMethod" type="radio" id="pay_boleto" value="boleto">
      <span style="display: flex; align-items: center; gap: 10px;">
        <i class="fa-solid fa-barcode" style="color: var(--el-vinho); font-size: 22px;"></i>
        <span>
          <strong>Boleto bancário</strong>
          <span class="cs_light cs_fs_14" style="display: block; color: var(--ternary);">Compensação em até 3 dias úteis</span>
        </span>
      </span>
    </div>
  </li>
</ul>
```

##### 4.3.7 JS inline para máscaras + toggle do form de cartão

Adicionar antes do `</body>`:

```html
<script>
  // Máscaras de campos brasileiros + toggle do form de cartão.
  // TODO backend: trocar handler do submit por POST /api/checkout
  (function() {
    function mask(input, formatter) {
      if (!input) return;
      input.addEventListener('input', function(e) {
        e.target.value = formatter(e.target.value);
      });
    }

    mask(document.getElementById('cpf_input'), function(v) {
      v = v.replace(/\D/g, '').slice(0, 11);
      if (v.length > 9) return v.replace(/(\d{3})(\d{3})(\d{3})(\d{1,2})/, '$1.$2.$3-$4');
      if (v.length > 6) return v.replace(/(\d{3})(\d{3})(\d{1,3})/, '$1.$2.$3');
      if (v.length > 3) return v.replace(/(\d{3})(\d{1,3})/, '$1.$2');
      return v;
    });

    mask(document.getElementById('phone_input'), function(v) {
      v = v.replace(/\D/g, '').slice(0, 11);
      if (v.length > 10) return v.replace(/(\d{2})(\d{5})(\d{1,4})/, '($1) $2-$3');
      if (v.length > 6) return v.replace(/(\d{2})(\d{4})(\d{1,4})/, '($1) $2-$3');
      if (v.length > 2) return v.replace(/(\d{2})(\d+)/, '($1) $2');
      return v;
    });

    mask(document.getElementById('checkout_cep_input'), function(v) {
      v = v.replace(/\D/g, '').slice(0, 8);
      if (v.length > 5) return v.slice(0, 5) + '-' + v.slice(5);
      return v;
    });

    // Toggle do form de cartão
    var cardWrap = document.getElementById('card_form_wrap');
    document.querySelectorAll('input[name="paymentMethod"]').forEach(function(radio) {
      radio.addEventListener('change', function() {
        if (cardWrap) cardWrap.style.display = (radio.id === 'pay_card' && radio.checked) ? 'block' : 'none';
      });
    });

    // Botão finalizar — placeholder
    var finalizeBtn = document.getElementById('finalize_order_btn');
    if (finalizeBtn) {
      finalizeBtn.addEventListener('click', function(e) {
        e.preventDefault();
        alert('Em breve: integração com gateway de pagamento.');
      });
    }
  })();
</script>
```

##### 4.3.8 Imagens TODO em checkout.html

- `assets/images/checkout_hero.jpeg`

---

#### 4.4 Sincronização

Após F4, **11 páginas** terão header/cart/footer idênticos (index, moda, fit, make, shop, product-details, login, signup, wishlist, cart, checkout). Re-rodar diff de §1.5 — esperado: 0 linhas em todas as 10 comparações vs index.

---

#### 4.5 Notas de implementação

- **Per-block transform** (§1.6): aplicar nos 3 itens do carrinho (`<li>`), nos 3 itens do order summary do checkout, nos 3 métodos de pagamento (`<li>`). Não confundir o ícone × de remover item com o × de fechar do header (são SVGs diferentes).
- **Convenção `data-todo`** estendida nesta fase:
  - `backend-cart-quantity` — botões + / − dos itens
  - `backend-cart-remove` — botão × de cada item
  - `backend-cart-clear` — "Limpar sacola"
  - `backend-cart-checkout` — form do `cart.html` que aponta para `checkout.html`
  - `backend-shipping` — campo CEP do carrinho
  - `backend-cep-autocomplete` — campo CEP do checkout (deve buscar Rua/Bairro/Cidade/UF via ViaCEP)
  - `backend-coupon` — campo cupom
  - `backend-payment-card` — form do cartão (tokenizar antes de mandar)
  - `backend-checkout-submit` — botão "Finalizar compra"
- **NUNCA armazenar dados de cartão em `localStorage` ou enviar em texto puro.** Quando o backend chegar, o número/CVV devem ser tokenizados pelo gateway (Stripe, Pagar.me, Mercado Pago) antes de qualquer envio. Marcar essa restrição no comentário do `<script>` da §4.3.7.
- **JS vanilla:** não introduzir libs novas. Máscaras simples são suficientes — quando entrar em produção, considerar `imask.js` para validações mais robustas.
- **Botão "Finalizar compra"** mostra `alert()` placeholder — propositalmente óbvio para não confundir testadores. Quando o backend chegar, troca por chamada real.
- **Seleção do Pix por default** (`checked` no radio): Pix é o método mais usado no Brasil e tem aprovação imediata. Reduz fricção.

---

#### 4.6 Critérios de aceite (Fase 4)

**cart.html:**
- [ ] `<head>` com `elevra-theme.css` depois de `style.css`
- [ ] Header / cart drawer / footer byte-a-byte idênticos a `index.html`
- [ ] Title: `Élevra — Sua sacola`
- [ ] Hero "Sua sacola" com breadcrumb Início › Sacola
- [ ] **Zero** "select all" / checkbox por item / botão wishlist por item
- [ ] **3 itens** no carrinho (Vestido Midi, Top Canelado x2, Base Sérum)
- [ ] Cada item: thumb, categoria correta linkada, título, tamanho em pt-BR, preço R$, quantity selector, botão × remover
- [ ] Botão "Limpar sacola" no topo
- [ ] Order card: título "Resumo do pedido", campo CEP com máscara, campo cupom, ambos com `data-todo`
- [ ] Price list: Subtotal R$ 1.076,00 (4 itens), Frete "A calcular", Total R$ 1.076,00
- [ ] `<details>` para "Adicionar observação ao pedido (opcional)"
- [ ] Botão "IR PARA CHECKOUT" → `checkout.html`
- [ ] Link "← Continuar comprando" → `shop.html`
- [ ] JS de remover/limpar/máscara CEP funciona

**checkout.html:**
- [ ] Mesmo padrão de header/cart/footer/elevra-theme
- [ ] Title: `Élevra — Finalizar pedido`
- [ ] Hero "Finalizar pedido" com breadcrumb Início › Sacola › Finalizar
- [ ] Identificação: Nome completo + CPF (com máscara) + Telefone (com máscara) + E-mail
- [ ] Endereço: CEP (com máscara + `data-todo="backend-cep-autocomplete"`) + Rua + Número + Complemento + Bairro + Cidade + UF (select com 27 estados BR)
- [ ] **Sem** campo País (assume BR)
- [ ] Checkbox "Endereço de cobrança é o mesmo da entrega"
- [ ] Order summary: 3 itens iguais aos do carrinho, com Tamanho e Quantidade em pt-BR
- [ ] Subtotal R$ 1.076,00 + Frete R$ 24,90 (PAC) + Total R$ 1.100,90
- [ ] **3 métodos de pagamento** (radios): Pix, Cartão de crédito, Boleto bancário — Pix `checked` por default
- [ ] Pix: SVG verde + descrição "Aprovação imediata · sem taxas"
- [ ] Cartão: ícone + descrição "Em até 6× sem juros" + form condicional (Número, Nome, Validade, CVV, Parcelamento) que aparece quando selecionado
- [ ] Boleto: ícone barcode + descrição "Compensação em até 3 dias úteis"
- [ ] Botão "FINALIZAR COMPRA" com `data-todo="backend-checkout-submit"`, mostra `alert()` placeholder
- [ ] **Nenhuma** menção a PayPal, Google Pay, Cash on Delivery, Stripe, Country dropdown, ZIP code

**Sincronização (11 páginas):**
- [ ] `diff` header/cart/footer = 0 linhas em todas as 10 comparações vs index

**Limpeza geral:**
- [ ] Nenhuma menção a `Glowify`, `Laralink`, `Privelle`, `Have a Promo Code`, `Total Item Values`, `Total Discount`, `Silk Lash`, `Vitamin C Serum`, `Hyaluronic Acid Serum`, `Dewy Finish Foundation`, `Curl Defining Cream`, `BILLING DETAILS`, `SHIPPING ADDRESS`, `Country`, `State/Province`, `ZIP/Postal Code`, `PayPal`, `Google Pay`, `Cash on Delevery`, `PROCEED TO CHECKOUT`, `PLACE ORDER`, `Subscribe to Our Newsletter`, `MY CART`
- [ ] Texto 100% pt-BR
- [ ] Atualizar tabela §2: `cart.html` e `checkout.html` 🟡 → ✅
- [ ] Adicionar entrada no histórico §8

---

### Fase 5 — Área do cliente ✅ COMPLETA
**Objetivo:** adaptar as 7 páginas de conta do cliente. Padrão: **sidebar fixa** Élevra (idêntica byte-a-byte nas 7) + conteúdo à direita. Mocks coerentes com persona "Maria Élevra".

**Arquivos que serão tocados:**
- ✏️ Editar: `my-account.html` (653 linhas → reduz)
- ✏️ Editar: `account-details.html` (626)
- ✏️ Editar: `address.html` (616)
- ✏️ Editar: `add-address.html` (643)
- ✏️ Editar: `update-address.html` (643)
- ✏️ Editar: `orders.html` (759)
- ✏️ Editar: `order-details.html` (635)

**Arquivos NÃO tocar:** `elevra-theme.css`, `style.css`, `main.js`, qualquer outro `.html`.

**Decisões da fase (aprovadas 2026-05-08):**
1. Layout = **sidebar fixa à esquerda** + conteúdo à direita.
2. **Mocks preenchidos** com persona "Maria Élevra".
3. `my-account.html` = dashboard com saudação + 4 tiles + último pedido em destaque.
4. `account-details.html` = Nome, E-mail, Telefone, CPF, Data nascimento, alteração de senha (atual + nova + confirmar). **Sem** gênero, **sem** foto.
5. **3 pedidos placeholder** com status variados (Entregue, Em trânsito, Aguardando pagamento).
6. **2 endereços placeholder** (1 marcado como principal).
7. Botão "Sair" no fim da sidebar com `data-todo="backend-auth-logout"`.
8. Senha atual + nova + confirmar nova; link "Esqueci minha senha" reusa o modal de F3 (apenas aciona `window.location.href = 'login.html#forgot'` — modal não atravessa páginas).
9. **Status do pedido** = badge colorido + linha do tempo na PDP (`order-details.html`).
10. PDP de pedido detalhada = pedido âncora **#ELV-2025-0118 "Em trânsito"**, com timeline + endereço + lista de itens + total + ações "Rastrear" e "Comprar novamente".

---

#### 5.1 Persona-âncora "Maria Élevra"

**Dados pessoais (usados em todas as 7 páginas):**

| Campo | Valor |
|---|---|
| Nome completo | Maria Beatriz Élevra |
| Display name | Maria |
| E-mail | maria.elevra@email.com |
| Telefone | (11) 99876-5432 |
| CPF | 123.456.789-09 |
| Data de nascimento | 14/03/1990 |
| Saudação no header da sidebar | `Olá,` (linha de cima) + `Maria Beatriz` (linha de baixo) |
| Foto avatar | `assets/images/elevra/avatar_maria.jpeg` (TODO — fallback: `assets/images/avatar_1.jpeg` existente) |

**Endereço principal (default):**

```
Rua das Flores, 287 - Apto 32
Jardim Europa
São Paulo / SP — 01401-000
```

**Endereço alternativo:**

```
Av. Paulista, 1500 - 8º andar
Bela Vista
São Paulo / SP — 01310-200
```

**3 pedidos placeholder:**

| ID | Data | Status | Total | Conteúdo |
|---|---|---|---|---|
| ELV-2025-0042 | 14/03/2026 | Entregue | R$ 549,00 | 1× Vestido Midi Champagne |
| **ELV-2025-0118** | 28/04/2026 | **Em trânsito** | R$ 458,00 | 1× Top Canelado Vinho Rosé + 1× Legging Sculpt Nude |
| ELV-2025-0231 | 09/05/2026 | Aguardando pagamento | R$ 189,00 | 1× Base Sérum Champagne |

(O pedido **#ELV-2025-0118** é o âncora detalhado em `order-details.html` — escolhido por ter status "Em trânsito" que mostra timeline parcial + 2 itens.)

---

#### 5.2 Setup geral comum às 7 páginas

**`<head>`:** seguir §3.1.

| Page | Title |
|---|---|
| `my-account.html` | `Élevra — Minha conta` |
| `account-details.html` | `Élevra — Meus dados` |
| `address.html` | `Élevra — Meus endereços` |
| `add-address.html` | `Élevra — Adicionar endereço` |
| `update-address.html` | `Élevra — Editar endereço` |
| `orders.html` | `Élevra — Meus pedidos` |
| `order-details.html` | `Élevra — Pedido ELV-2025-0118` |

**Header / cart drawer / footer:** copiar **byte-a-byte de `index.html`**. O footer atual das 7 páginas é `cs_footer cs_style_2 cs_type_1` (escuro, com newsletter) — substituir.

**Scripts:** padrão §3.5.

**Breadcrumb compacto** (não hero — área de conta usa breadcrumb inline pequeno):

```html
<div class="container">
  <div class="cs_height_45 cs_height_lg_45"></div>
  <ol class="breadcrumb cs_fs_18 mb-0">
    <li class="breadcrumb-item"><a href="index.html">Início</a></li>
    <li class="breadcrumb-item"><a href="my-account.html">Minha Conta</a></li>
    <li class="breadcrumb-item active">{nome da página}</li>
  </ol>
  <div class="cs_height_30 cs_height_lg_30"></div>
</div>
```

Em `my-account.html` o breadcrumb termina em `<li class="breadcrumb-item active">Minha Conta</li>` (sem o link intermediário).

---

#### 5.3 Sidebar Élevra — fonte da verdade (replicar nas 7 páginas)

**Snippet literal** que vai dentro de `<div class="cs_account_wrap">` como primeiro filho. Cada página altera **somente** a classe `active` no `<li>` correspondente:

```html
<div class="cs_account_nav cs_radius_10">
  <div class="cs_account_avatar">
    <!-- TODO Guilherme: adicionar assets/images/elevra/avatar_maria.jpeg -->
    <img src="assets/images/elevra/avatar_maria.jpeg" alt="Avatar Maria">
    <h3 class=""><span>Olá,</span> <br>Maria Beatriz</h3>
  </div>
  <ul class="cs_account_nav_list cs_mp_0">
    <li{ACTIVE_DASHBOARD}>
      <a href="my-account.html"><span>Minha Conta</span></a>
    </li>
    <li{ACTIVE_ORDERS}>
      <a href="orders.html"><span>Meus pedidos</span></a>
    </li>
    <li{ACTIVE_ADDRESS}>
      <a href="address.html"><span>Endereços</span></a>
    </li>
    <li{ACTIVE_DETAILS}>
      <a href="account-details.html"><span>Meus dados</span></a>
    </li>
    <li{ACTIVE_WISHLIST}>
      <a href="wishlist.html"><span>Favoritos</span></a>
    </li>
    <li>
      <a href="login.html" data-todo="backend-auth-logout" id="logout_link"><span>Sair</span></a>
    </li>
  </ul>
</div>
```

**Como aplicar `class="active"`:**

| Página | Item ativo |
|---|---|
| `my-account.html` | Minha Conta |
| `orders.html` + `order-details.html` | Meus pedidos |
| `address.html` + `add-address.html` + `update-address.html` | Endereços |
| `account-details.html` | Meus dados |

(Wishlist nunca fica `active` na sidebar — é só atalho. A sidebar não vai ser usada em `wishlist.html` em si, que já está pronta da F3 sem sidebar.)

**Validação byte-a-byte:** após F5, rodar diff da sidebar (bloco `<div class="cs_account_nav cs_radius_10">…</div>`) entre as 7 páginas e confirmar **0 diff** com a única exceção da `class="active"` movida.

---

#### 5.4 `my-account.html` (dashboard)

##### 5.4.1 Remoções
- Header inteiro (Glowify) → substituir por `el-header-minimal`
- Footer escuro → substituir por footer Élevra
- Bloco `cs_account_card` "Personal Profile" + bloco "Your Orders" (table) → substituir por dashboard novo §5.4.2

##### 5.4.2 Conteúdo

```html
<div class="cs_account_content">

  <!-- Saudação -->
  <div class="cs_account_card cs_radius_10" style="padding: 32px;">
    <h2 class="cs_fs_36 cs_medium cs_primary_font cs_secondary_font" style="margin-bottom: 8px;">Olá, Maria Beatriz ✨</h2>
    <p class="cs_light cs_fs_18 mb-0">Aqui está um resumo da sua conta Élevra.</p>
  </div>

  <div class="cs_height_30 cs_height_lg_24"></div>

  <!-- Tiles 4 atalhos -->
  <div class="row cs_gap_y_20">
    <div class="col-md-6 col-lg-3">
      <a href="orders.html" class="cs_account_tile" style="display: block; padding: 28px 20px; background: #fff; border-radius: 10px; text-align: center; transition: all 0.3s; box-shadow: 0 2px 12px rgba(110,77,85,0.06);">
        <div style="font-size: 32px; color: var(--el-rose-gold); margin-bottom: 12px;">📦</div>
        <h3 class="cs_secondary_font cs_fs_18 cs_medium cs_primary_color mb-0">Meus pedidos</h3>
        <p class="cs_light cs_fs_14 cs_ternary_color mb-0" style="margin-top: 4px;">3 pedidos</p>
      </a>
    </div>
    <div class="col-md-6 col-lg-3">
      <a href="address.html" class="cs_account_tile" style="display: block; padding: 28px 20px; background: #fff; border-radius: 10px; text-align: center; transition: all 0.3s; box-shadow: 0 2px 12px rgba(110,77,85,0.06);">
        <div style="font-size: 32px; color: var(--el-rose-gold); margin-bottom: 12px;">📍</div>
        <h3 class="cs_secondary_font cs_fs_18 cs_medium cs_primary_color mb-0">Endereços</h3>
        <p class="cs_light cs_fs_14 cs_ternary_color mb-0" style="margin-top: 4px;">2 cadastrados</p>
      </a>
    </div>
    <div class="col-md-6 col-lg-3">
      <a href="account-details.html" class="cs_account_tile" style="display: block; padding: 28px 20px; background: #fff; border-radius: 10px; text-align: center; transition: all 0.3s; box-shadow: 0 2px 12px rgba(110,77,85,0.06);">
        <div style="font-size: 32px; color: var(--el-rose-gold); margin-bottom: 12px;">👤</div>
        <h3 class="cs_secondary_font cs_fs_18 cs_medium cs_primary_color mb-0">Meus dados</h3>
        <p class="cs_light cs_fs_14 cs_ternary_color mb-0" style="margin-top: 4px;">Editar perfil</p>
      </a>
    </div>
    <div class="col-md-6 col-lg-3">
      <a href="wishlist.html" class="cs_account_tile" style="display: block; padding: 28px 20px; background: #fff; border-radius: 10px; text-align: center; transition: all 0.3s; box-shadow: 0 2px 12px rgba(110,77,85,0.06);">
        <div style="font-size: 32px; color: var(--el-rose-gold); margin-bottom: 12px;">♡</div>
        <h3 class="cs_secondary_font cs_fs_18 cs_medium cs_primary_color mb-0">Favoritos</h3>
        <p class="cs_light cs_fs_14 cs_ternary_color mb-0" style="margin-top: 4px;">Lista de desejos</p>
      </a>
    </div>
  </div>

  <div class="cs_height_30 cs_height_lg_24"></div>

  <!-- Último pedido em destaque -->
  <div class="cs_account_card cs_radius_10">
    <div class="cs_account_card_head">
      <h3 class="cs_fs_18 mb-0 cs_semibold">Último pedido</h3>
      <a class="cs_text_btn cs_accent_color cs_medium" href="orders.html">
        <span>Ver todos →</span>
      </a>
    </div>
    <div class="cs_plr_25" style="padding-top: 20px; padding-bottom: 28px;">
      <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 16px;">
        <div>
          <p class="mb-0 cs_light cs_ternary_color cs_fs_14">Pedido</p>
          <p class="mb-0 cs_primary_color cs_semibold cs_fs_18">#ELV-2025-0231</p>
          <p class="mb-0 cs_light cs_fs_14" style="margin-top: 4px;">09/05/2026 · R$ 189,00</p>
        </div>
        <div>
          <span class="cs_account_status_badge" style="background: #FFF4E6; color: #B86E1F; padding: 6px 14px; border-radius: 20px; font-size: 13px; font-weight: 500;">Aguardando pagamento</span>
        </div>
        <div>
          <a href="order-details.html" class="cs_btn cs_style_2 cs_medium cs_size_md"><span>Ver detalhes</span></a>
        </div>
      </div>
    </div>
  </div>

</div>
```

---

#### 5.5 `account-details.html`

##### 5.5.1 Remoções
- Header / footer (substituir)
- Form atual: First Name, Last Name, Display Name, Email, Thumbnail (input file) → substituir
- "Password Change" com 2 campos → expandir para 3

##### 5.5.2 Conteúdo

```html
<div class="cs_account_content">
  <div class="cs_account_card cs_radius_10">
    <div class="cs_account_card_head cs_type_1">
      <h3 class="cs_fs_18 mb-0">Meus dados</h3>
    </div>
    <div class="cs_plr_25">
      <hr>
      <div class="cs_height_25 cs_height_lg_25"></div>

      <form data-todo="backend-account-update">
        <div class="row cs_gap_y_20">
          <div class="col-lg-12">
            <label class="cs_medium">Nome completo <span class="cs_accent_color">*</span></label>
            <input type="text" class="cs_form_field" value="Maria Beatriz Élevra">
          </div>
          <div class="col-lg-6">
            <label class="cs_medium">E-mail <span class="cs_accent_color">*</span></label>
            <input type="email" class="cs_form_field" value="maria.elevra@email.com" disabled>
            <p class="cs_light cs_fs_14 cs_ternary_color" style="margin-top: 6px;">Para alterar o e-mail, entre em contato com o atendimento.</p>
          </div>
          <div class="col-lg-6">
            <label class="cs_medium">Telefone <span class="cs_accent_color">*</span></label>
            <input type="tel" class="cs_form_field" id="account_phone" value="(11) 99876-5432" maxlength="15">
          </div>
          <div class="col-lg-6">
            <label class="cs_medium">CPF <span class="cs_accent_color">*</span></label>
            <input type="text" class="cs_form_field" value="123.456.789-09" disabled>
            <p class="cs_light cs_fs_14 cs_ternary_color" style="margin-top: 6px;">CPF não pode ser alterado.</p>
          </div>
          <div class="col-lg-6">
            <label class="cs_medium">Data de nascimento</label>
            <input type="text" class="cs_form_field" id="account_birth" value="14/03/1990" maxlength="10" placeholder="DD/MM/AAAA">
          </div>
        </div>

        <div class="cs_height_40 cs_height_lg_30"></div>
        <h3 class="cs_fs_18 cs_semibold mb-0">Alterar senha</h3>
        <p class="cs_light cs_fs_14 cs_ternary_color" style="margin-top: 6px;">Não lembra sua senha atual? <a href="login.html" class="cs_accent_color">Recuperar via e-mail</a></p>
        <div class="cs_height_15 cs_height_lg_15"></div>
        <div class="row cs_gap_y_20">
          <div class="col-lg-4">
            <label class="cs_medium">Senha atual</label>
            <input type="password" class="cs_form_field">
          </div>
          <div class="col-lg-4">
            <label class="cs_medium">Nova senha</label>
            <input type="password" class="cs_form_field" minlength="8">
          </div>
          <div class="col-lg-4">
            <label class="cs_medium">Confirmar nova senha</label>
            <input type="password" class="cs_form_field" minlength="8">
          </div>
        </div>

        <div class="cs_height_40 cs_height_lg_30"></div>
        <button type="submit" class="cs_btn cs_style_1 cs_type_1"><span>Salvar alterações</span></button>
        <div class="cs_height_50 cs_height_lg_40"></div>
        <hr>
        <div class="cs_height_30 cs_height_lg_24"></div>
        <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 12px;">
          <div>
            <h3 class="cs_fs_18 cs_semibold mb-0" style="color: #C0392B;">Excluir conta</h3>
            <p class="cs_light cs_fs_14 cs_ternary_color mb-0" style="margin-top: 4px;">Esta ação é permanente e não pode ser desfeita.</p>
          </div>
          <button type="button" class="cs_btn cs_style_2 cs_medium" data-todo="backend-account-delete" style="border-color: #C0392B; color: #C0392B;"><span>Excluir minha conta</span></button>
        </div>
      </form>

      <div class="cs_height_30 cs_height_lg_30"></div>
    </div>
  </div>
</div>

<!-- JS inline para máscaras -->
<script>
  (function() {
    function mask(el, fn) { if (el) el.addEventListener('input', function(e) { e.target.value = fn(e.target.value); }); }
    mask(document.getElementById('account_phone'), function(v) {
      v = v.replace(/\D/g, '').slice(0, 11);
      if (v.length > 10) return v.replace(/(\d{2})(\d{5})(\d{1,4})/, '($1) $2-$3');
      if (v.length > 6) return v.replace(/(\d{2})(\d{4})(\d{1,4})/, '($1) $2-$3');
      if (v.length > 2) return v.replace(/(\d{2})(\d+)/, '($1) $2');
      return v;
    });
    mask(document.getElementById('account_birth'), function(v) {
      v = v.replace(/\D/g, '').slice(0, 8);
      if (v.length > 4) return v.replace(/(\d{2})(\d{2})(\d{1,4})/, '$1/$2/$3');
      if (v.length > 2) return v.replace(/(\d{2})(\d+)/, '$1/$2');
      return v;
    });
  })();
</script>
```

---

#### 5.6 `address.html`

##### 5.6.1 Remoções
- Header / footer
- Bloco `cs_account_card` com "Billing address" (US fields) + "Shipping address" (estado vazio) → substituir por 2 cards Élevra §5.6.2

##### 5.6.2 Conteúdo

```html
<div class="cs_account_content">
  <div class="cs_account_card cs_radius_10">
    <div class="cs_account_card_head cs_type_1">
      <h3 class="cs_fs_18 mb-0 cs_semibold">Endereços salvos</h3>
      <a href="add-address.html" class="cs_btn cs_style_2 cs_medium cs_size_md"><span>+ Adicionar endereço</span></a>
    </div>
    <div class="cs_plr_25">
      <div class="cs_height_30 cs_height_lg_24"></div>
      <div class="row cs_gap_y_20">

        <!-- Endereço principal -->
        <div class="col-md-6">
          <div class="cs_address_card cs_radius_5" style="position: relative;">
            <span style="position: absolute; top: 16px; right: 16px; background: var(--el-rose-gold); color: #fff; padding: 4px 12px; border-radius: 12px; font-size: 11px; font-weight: 500; letter-spacing: 0.06em; text-transform: uppercase;">Principal</span>
            <h3 class="cs_fs_24 cs_semibold">Casa</h3>
            <p>
              Rua das Flores, 287 — Apto 32<br>
              Jardim Europa<br>
              São Paulo / SP — 01401-000<br>
              <span class="cs_primary_color">Recebedora:</span> Maria Beatriz Élevra<br>
              <span class="cs_primary_color">Telefone:</span> (11) 99876-5432
            </p>
            <div style="display: flex; gap: 8px; flex-wrap: wrap;">
              <a href="update-address.html" class="cs_btn cs_style_2 cs_medium cs_size_md"><span>Editar</span></a>
              <button type="button" class="cs_btn cs_style_2 cs_medium cs_size_md" data-todo="backend-address-delete" disabled style="opacity: 0.4; cursor: not-allowed;"><span>Remover</span></button>
            </div>
            <p class="cs_light cs_fs_14 cs_ternary_color mb-0" style="margin-top: 8px;">Endereço principal não pode ser removido.</p>
          </div>
        </div>

        <!-- Endereço alternativo -->
        <div class="col-md-6">
          <div class="cs_address_card cs_radius_5">
            <h3 class="cs_fs_24 cs_semibold">Trabalho</h3>
            <p>
              Av. Paulista, 1500 — 8º andar<br>
              Bela Vista<br>
              São Paulo / SP — 01310-200<br>
              <span class="cs_primary_color">Recebedora:</span> Maria Beatriz Élevra<br>
              <span class="cs_primary_color">Telefone:</span> (11) 99876-5432
            </p>
            <div style="display: flex; gap: 8px; flex-wrap: wrap;">
              <a href="update-address.html" class="cs_btn cs_style_2 cs_medium cs_size_md"><span>Editar</span></a>
              <button type="button" class="cs_btn cs_style_2 cs_medium cs_size_md" data-todo="backend-address-delete"><span>Remover</span></button>
              <button type="button" class="cs_btn cs_style_2 cs_medium cs_size_md" data-todo="backend-address-set-primary"><span>Tornar principal</span></button>
            </div>
          </div>
        </div>

      </div>
      <div class="cs_height_30 cs_height_lg_30"></div>
    </div>
  </div>
</div>
```

---

#### 5.7 `add-address.html` e `update-address.html`

São praticamente idênticas — diferem apenas no:
- Title
- Header da seção ("Adicionar endereço" vs "Editar endereço")
- Pré-preenchimento dos campos: `add` vazio; `update` populado com endereço alternativo (Av. Paulista)
- Texto do botão final

##### 5.7.1 Remoções
- Header / footer
- Form atual (US fields) → substituir por form Brasil §5.7.2

##### 5.7.2 Conteúdo (template comum)

```html
<div class="cs_account_content">
  <div class="cs_account_card cs_radius_10">
    <div class="cs_account_card_head cs_type_1">
      <h3 class="cs_fs_18 mb-0">{TÍTULO}</h3>
      <a href="address.html" class="cs_text_btn cs_accent_color cs_medium"><span>← Voltar</span></a>
    </div>
    <div class="cs_plr_25">
      <hr>
      <div class="cs_height_25 cs_height_lg_25"></div>

      <form data-todo="{DATA_TODO}">
        <div class="row cs_gap_y_20">
          <div class="col-lg-12">
            <label class="cs_medium">Apelido do endereço <span class="cs_accent_color">*</span></label>
            <input type="text" class="cs_form_field" placeholder="Ex.: Casa, Trabalho, Casa da mãe" value="{NICKNAME}">
          </div>
          <div class="col-lg-4">
            <label class="cs_medium">CEP <span class="cs_accent_color">*</span></label>
            <input type="text" class="cs_form_field" id="addr_cep" placeholder="00000-000" maxlength="9" value="{CEP}" required data-todo="backend-cep-autocomplete">
            <p class="cs_light cs_fs_14 cs_ternary_color" style="margin-top: 6px;"><a href="#" class="cs_accent_color">Não sei meu CEP</a></p>
          </div>
          <div class="col-lg-8">
            <label class="cs_medium">Rua / Avenida <span class="cs_accent_color">*</span></label>
            <input type="text" class="cs_form_field" value="{RUA}" required>
          </div>
          <div class="col-lg-4">
            <label class="cs_medium">Número <span class="cs_accent_color">*</span></label>
            <input type="text" class="cs_form_field" value="{NUMERO}" required>
          </div>
          <div class="col-lg-8">
            <label class="cs_medium">Complemento</label>
            <input type="text" class="cs_form_field" value="{COMPLEMENTO}" placeholder="Apto, bloco, referência">
          </div>
          <div class="col-lg-6">
            <label class="cs_medium">Bairro <span class="cs_accent_color">*</span></label>
            <input type="text" class="cs_form_field" value="{BAIRRO}" required>
          </div>
          <div class="col-lg-4">
            <label class="cs_medium">Cidade <span class="cs_accent_color">*</span></label>
            <input type="text" class="cs_form_field" value="{CIDADE}" required>
          </div>
          <div class="col-lg-2">
            <label class="cs_medium">UF <span class="cs_accent_color">*</span></label>
            <select class="cs_form_field" required>
              <!-- 27 estados, com {UF_SELECTED} marcando o option correto -->
            </select>
          </div>
          <div class="col-lg-12">
            <label class="cs_medium">Recebedora <span class="cs_accent_color">*</span></label>
            <input type="text" class="cs_form_field" value="Maria Beatriz Élevra" required>
          </div>
          <div class="col-lg-6">
            <label class="cs_medium">Telefone para contato <span class="cs_accent_color">*</span></label>
            <input type="tel" class="cs_form_field" id="addr_phone" value="(11) 99876-5432" maxlength="15" required>
          </div>
          <div class="col-lg-12">
            <div class="cs_custom_checkbox cs_style_1 cs_light">
              <input type="checkbox" id="addr_set_primary">
              <span>Definir como endereço principal</span>
            </div>
          </div>
        </div>

        <div class="cs_height_40 cs_height_lg_30"></div>
        <button type="submit" class="cs_btn cs_style_1 cs_type_1"><span>{BOTÃO}</span></button>
        <a href="address.html" class="cs_btn cs_style_2 cs_medium" style="margin-left: 12px;"><span>Cancelar</span></a>
      </form>

      <div class="cs_height_30 cs_height_lg_30"></div>
    </div>
  </div>
</div>

<!-- JS inline máscaras -->
<script>
  (function() {
    function mask(el, fn) { if (el) el.addEventListener('input', function(e) { e.target.value = fn(e.target.value); }); }
    mask(document.getElementById('addr_cep'), function(v) {
      v = v.replace(/\D/g, '').slice(0, 8);
      if (v.length > 5) return v.slice(0, 5) + '-' + v.slice(5);
      return v;
    });
    mask(document.getElementById('addr_phone'), function(v) {
      v = v.replace(/\D/g, '').slice(0, 11);
      if (v.length > 10) return v.replace(/(\d{2})(\d{5})(\d{1,4})/, '($1) $2-$3');
      if (v.length > 6) return v.replace(/(\d{2})(\d{4})(\d{1,4})/, '($1) $2-$3');
      if (v.length > 2) return v.replace(/(\d{2})(\d+)/, '($1) $2');
      return v;
    });
  })();
</script>
```

##### 5.7.3 Substituições por página

| Placeholder | `add-address.html` | `update-address.html` |
|---|---|---|
| `{TÍTULO}` | `Adicionar endereço` | `Editar endereço` |
| `{DATA_TODO}` | `data-todo="backend-address-create"` | `data-todo="backend-address-update"` |
| `{NICKNAME}` | (vazio) | `Trabalho` |
| `{CEP}` | (vazio) | `01310-200` |
| `{RUA}` | (vazio) | `Av. Paulista` |
| `{NUMERO}` | (vazio) | `1500` |
| `{COMPLEMENTO}` | (vazio) | `8º andar` |
| `{BAIRRO}` | (vazio) | `Bela Vista` |
| `{CIDADE}` | (vazio) | `São Paulo` |
| `{UF_SELECTED}` | (nenhum option `selected`) | `SP` com `selected` |
| `{BOTÃO}` | `Adicionar endereço` | `Salvar alterações` |

---

#### 5.8 `orders.html`

##### 5.8.1 Remoções
- Header / footer
- Tabela atual (Glowify) → substituir por lista de cards de pedido §5.8.2

##### 5.8.2 Conteúdo

```html
<div class="cs_account_content">
  <div class="cs_account_card cs_radius_10">
    <div class="cs_account_card_head cs_type_1">
      <h3 class="cs_fs_18 mb-0">Meus pedidos</h3>
      <select class="cs_form_field" style="max-width: 220px;">
        <option value="all">Todos os pedidos</option>
        <option value="pending">Aguardando pagamento</option>
        <option value="processing">Em separação</option>
        <option value="shipped">Em trânsito</option>
        <option value="delivered">Entregue</option>
        <option value="canceled">Cancelado</option>
      </select>
    </div>
    <div class="cs_plr_25">
      <div class="cs_height_30 cs_height_lg_24"></div>

      <!-- 3 cards de pedido (per-block transform) -->

      <!-- Pedido 1: Aguardando pagamento -->
      <div class="cs_address_card cs_radius_5" style="margin-bottom: 16px;">
        <div style="display: flex; justify-content: space-between; align-items: flex-start; flex-wrap: wrap; gap: 16px; margin-bottom: 12px;">
          <div>
            <p class="mb-0 cs_light cs_ternary_color cs_fs_14">Pedido #ELV-2025-0231 · 09/05/2026</p>
            <h3 class="cs_fs_18 cs_semibold mb-0" style="margin-top: 4px;">1× Base Sérum Champagne</h3>
          </div>
          <span class="cs_account_status_badge" style="background: #FFF4E6; color: #B86E1F; padding: 6px 14px; border-radius: 20px; font-size: 13px; font-weight: 500;">Aguardando pagamento</span>
        </div>
        <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 12px; padding-top: 12px; border-top: 1px solid rgba(110,77,85,0.1);">
          <p class="mb-0 cs_primary_color cs_semibold cs_fs_18">R$ 189,00</p>
          <div style="display: flex; gap: 8px; flex-wrap: wrap;">
            <a href="order-details.html" class="cs_btn cs_style_2 cs_medium cs_size_md"><span>Ver detalhes</span></a>
            <a href="checkout.html" class="cs_btn cs_style_1 cs_medium cs_size_md"><span>Pagar agora</span></a>
          </div>
        </div>
      </div>

      <!-- Pedido 2: Em trânsito (âncora) -->
      <div class="cs_address_card cs_radius_5" style="margin-bottom: 16px;">
        <div style="display: flex; justify-content: space-between; align-items: flex-start; flex-wrap: wrap; gap: 16px; margin-bottom: 12px;">
          <div>
            <p class="mb-0 cs_light cs_ternary_color cs_fs_14">Pedido #ELV-2025-0118 · 28/04/2026</p>
            <h3 class="cs_fs_18 cs_semibold mb-0" style="margin-top: 4px;">1× Top Canelado Vinho Rosé + 1× Legging Sculpt Nude</h3>
          </div>
          <span class="cs_account_status_badge" style="background: #E0F0FF; color: #1A5C9A; padding: 6px 14px; border-radius: 20px; font-size: 13px; font-weight: 500;">Em trânsito</span>
        </div>
        <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 12px; padding-top: 12px; border-top: 1px solid rgba(110,77,85,0.1);">
          <p class="mb-0 cs_primary_color cs_semibold cs_fs_18">R$ 458,00</p>
          <div style="display: flex; gap: 8px; flex-wrap: wrap;">
            <a href="order-details.html" class="cs_btn cs_style_2 cs_medium cs_size_md"><span>Ver detalhes</span></a>
            <a href="#" class="cs_btn cs_style_2 cs_medium cs_size_md" data-todo="backend-order-track"><span>Rastrear</span></a>
          </div>
        </div>
      </div>

      <!-- Pedido 3: Entregue -->
      <div class="cs_address_card cs_radius_5" style="margin-bottom: 16px;">
        <div style="display: flex; justify-content: space-between; align-items: flex-start; flex-wrap: wrap; gap: 16px; margin-bottom: 12px;">
          <div>
            <p class="mb-0 cs_light cs_ternary_color cs_fs_14">Pedido #ELV-2025-0042 · 14/03/2026</p>
            <h3 class="cs_fs_18 cs_semibold mb-0" style="margin-top: 4px;">1× Vestido Midi Champagne</h3>
          </div>
          <span class="cs_account_status_badge" style="background: #E6F4EA; color: #2E7D32; padding: 6px 14px; border-radius: 20px; font-size: 13px; font-weight: 500;">Entregue</span>
        </div>
        <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 12px; padding-top: 12px; border-top: 1px solid rgba(110,77,85,0.1);">
          <p class="mb-0 cs_primary_color cs_semibold cs_fs_18">R$ 549,00</p>
          <div style="display: flex; gap: 8px; flex-wrap: wrap;">
            <a href="order-details.html" class="cs_btn cs_style_2 cs_medium cs_size_md"><span>Ver detalhes</span></a>
            <a href="product-details.html" class="cs_btn cs_style_1 cs_medium cs_size_md"><span>Comprar de novo</span></a>
          </div>
        </div>
      </div>

      <div class="cs_height_30 cs_height_lg_30"></div>
    </div>
  </div>
</div>
```

---

#### 5.9 `order-details.html`

Pedido âncora: **#ELV-2025-0118 (Em trânsito)**.

##### 5.9.1 Remoções
- Header / footer
- Bloco "Order ID + Pending status" + price list Glowify + delivery address Glowify → substituir por estrutura completa §5.9.2

##### 5.9.2 Conteúdo

```html
<div class="cs_account_content">
  <div class="cs_account_card cs_radius_10">

    <!-- Header do pedido -->
    <div class="cs_account_card_head cs_type_1">
      <div>
        <h3 class="cs_fs_18 mb-0 cs_semibold">Pedido #ELV-2025-0118</h3>
        <p class="cs_light cs_fs_14 cs_ternary_color mb-0" style="margin-top: 4px;">Realizado em 28/04/2026</p>
      </div>
      <span class="cs_account_status_badge" style="background: #E0F0FF; color: #1A5C9A; padding: 6px 14px; border-radius: 20px; font-size: 13px; font-weight: 500;">Em trânsito</span>
    </div>

    <div class="cs_plr_25">

      <!-- Timeline -->
      <div class="cs_height_30 cs_height_lg_24"></div>
      <h4 class="cs_fs_18 cs_semibold cs_primary_color" style="margin-bottom: 20px;">Acompanhamento</h4>
      <div class="cs_order_timeline" style="display: flex; justify-content: space-between; position: relative; padding: 0 20px;">
        <!-- Linha de fundo -->
        <div style="position: absolute; top: 16px; left: 40px; right: 40px; height: 2px; background: rgba(110,77,85,0.15); z-index: 0;"></div>
        <!-- Linha preenchida (75% para "Em trânsito") -->
        <div style="position: absolute; top: 16px; left: 40px; width: calc(75% - 60px); height: 2px; background: var(--el-rose-gold); z-index: 0;"></div>

        <!-- Step: Confirmado -->
        <div style="position: relative; z-index: 1; text-align: center; flex: 1;">
          <div style="width: 32px; height: 32px; border-radius: 50%; background: var(--el-rose-gold); color: #fff; margin: 0 auto 8px; display: flex; align-items: center; justify-content: center; font-size: 14px;">✓</div>
          <p class="cs_fs_14 cs_semibold cs_primary_color mb-0">Confirmado</p>
          <p class="cs_fs_14 cs_light cs_ternary_color mb-0">28/04</p>
        </div>
        <!-- Step: Pago -->
        <div style="position: relative; z-index: 1; text-align: center; flex: 1;">
          <div style="width: 32px; height: 32px; border-radius: 50%; background: var(--el-rose-gold); color: #fff; margin: 0 auto 8px; display: flex; align-items: center; justify-content: center; font-size: 14px;">✓</div>
          <p class="cs_fs_14 cs_semibold cs_primary_color mb-0">Pago</p>
          <p class="cs_fs_14 cs_light cs_ternary_color mb-0">28/04</p>
        </div>
        <!-- Step: Em separação -->
        <div style="position: relative; z-index: 1; text-align: center; flex: 1;">
          <div style="width: 32px; height: 32px; border-radius: 50%; background: var(--el-rose-gold); color: #fff; margin: 0 auto 8px; display: flex; align-items: center; justify-content: center; font-size: 14px;">✓</div>
          <p class="cs_fs_14 cs_semibold cs_primary_color mb-0">Em separação</p>
          <p class="cs_fs_14 cs_light cs_ternary_color mb-0">29/04</p>
        </div>
        <!-- Step: Em trânsito (atual) -->
        <div style="position: relative; z-index: 1; text-align: center; flex: 1;">
          <div style="width: 32px; height: 32px; border-radius: 50%; background: var(--el-rose-gold); color: #fff; margin: 0 auto 8px; display: flex; align-items: center; justify-content: center; font-size: 14px; box-shadow: 0 0 0 4px rgba(184,138,122,0.25);">●</div>
          <p class="cs_fs_14 cs_semibold cs_primary_color mb-0">Em trânsito</p>
          <p class="cs_fs_14 cs_light cs_ternary_color mb-0">02/05</p>
        </div>
        <!-- Step: Entregue (futuro) -->
        <div style="position: relative; z-index: 1; text-align: center; flex: 1;">
          <div style="width: 32px; height: 32px; border-radius: 50%; background: rgba(110,77,85,0.15); color: var(--ternary); margin: 0 auto 8px; display: flex; align-items: center; justify-content: center; font-size: 14px;">○</div>
          <p class="cs_fs_14 cs_light cs_ternary_color mb-0">Entregue</p>
          <p class="cs_fs_14 cs_light cs_ternary_color mb-0">prev. 06/05</p>
        </div>
      </div>

      <div class="cs_height_30 cs_height_lg_24"></div>
      <div style="background: var(--accent-light); padding: 16px; border-radius: 8px; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 12px;">
        <p class="mb-0 cs_light"><strong class="cs_primary_color">Código de rastreio:</strong> BR123456789ELV</p>
        <a href="#" class="cs_btn cs_style_2 cs_medium cs_size_md" data-todo="backend-order-track"><span>Acompanhar nos Correios</span></a>
      </div>

      <div class="cs_height_40 cs_height_lg_30"></div>
      <hr>
      <div class="cs_height_30 cs_height_lg_24"></div>

      <!-- Itens do pedido -->
      <h4 class="cs_fs_18 cs_semibold cs_primary_color" style="margin-bottom: 16px;">Itens do pedido</h4>
      <ul class="cs_card_price_list cs_mp_0">
        <li class="cs_card_price_list_seperator_head cs_primary_color">
          <span class="cs_medium">Produto</span>
          <span class="cs_medium">Subtotal</span>
        </li>
        <li>
          <span class="cs_light">1× Top Canelado Vinho Rosé · Tamanho M</span>
          <span class="cs_light">R$ 169,00</span>
        </li>
        <li>
          <span class="cs_light">1× Legging Sculpt Nude · Tamanho M</span>
          <span class="cs_light">R$ 229,00</span>
        </li>
        <li class="cs_card_price_list_seperator_up">
          <span class="cs_light">Subtotal</span>
          <span class="cs_semibold cs_primary_color">R$ 398,00</span>
        </li>
        <li>
          <span class="cs_light">Frete (PAC)</span>
          <span class="cs_semibold cs_primary_color">R$ 24,90</span>
        </li>
        <li>
          <span class="cs_light">Cupom (FRETE-NA-CASA)</span>
          <span class="cs_semibold cs_primary_color">— R$ 24,90</span>
        </li>
        <li class="cs_total_price">
          <span class="cs_medium cs_fs_24 cs_primary_color">Total pago</span>
          <span class="cs_medium cs_fs_24 cs_primary_color">R$ 398,00</span>
        </li>
      </ul>

      <div class="cs_height_40 cs_height_lg_30"></div>
      <hr>
      <div class="cs_height_30 cs_height_lg_24"></div>

      <!-- Endereço + pagamento -->
      <div class="row cs_gap_y_20">
        <div class="col-md-6">
          <h4 class="cs_fs_18 cs_semibold cs_primary_color" style="margin-bottom: 12px;">Entrega em</h4>
          <p class="cs_light mb-0">
            Maria Beatriz Élevra<br>
            Rua das Flores, 287 — Apto 32<br>
            Jardim Europa<br>
            São Paulo / SP — 01401-000<br>
            (11) 99876-5432
          </p>
        </div>
        <div class="col-md-6">
          <h4 class="cs_fs_18 cs_semibold cs_primary_color" style="margin-bottom: 12px;">Pagamento</h4>
          <p class="cs_light mb-0">
            <strong class="cs_primary_color">Pix</strong> — aprovado em 28/04/2026 às 14:32<br>
            R$ 398,00
          </p>
        </div>
      </div>

      <div class="cs_height_40 cs_height_lg_30"></div>
      <hr>
      <div class="cs_height_30 cs_height_lg_24"></div>

      <!-- Ações -->
      <div style="display: flex; gap: 12px; flex-wrap: wrap;">
        <a href="orders.html" class="cs_btn cs_style_2 cs_medium"><span>← Voltar para pedidos</span></a>
        <a href="product-details.html" class="cs_btn cs_style_1 cs_medium"><span>Comprar de novo</span></a>
        <a href="#" class="cs_text_btn cs_accent_color cs_medium" data-todo="backend-order-invoice" style="margin-left: auto; align-self: center;"><span>Baixar nota fiscal</span></a>
      </div>

      <div class="cs_height_30 cs_height_lg_30"></div>
    </div>
  </div>
</div>
```

---

#### 5.10 Notas de implementação

- **Sidebar:** após escrever a primeira página, copiar o bloco `<div class="cs_account_nav cs_radius_10">…</div>` literal e usar como fonte da verdade. Trocar apenas a `class="active"` por página. **Validar com diff.**
- **Per-block transform** (§1.6): aplicar nos 3 cards de pedido em `orders.html` (boundary `cs_address_card`).
- **Status badges** — paleta consistente:
  - Aguardando pagamento: `#FFF4E6` bg / `#B86E1F` text (laranja-suave)
  - Em separação: `#FFF8DC` bg / `#9C7A00` text (amarelo-suave)
  - Em trânsito: `#E0F0FF` bg / `#1A5C9A` text (azul-suave)
  - Entregue: `#E6F4EA` bg / `#2E7D32` text (verde-suave)
  - Cancelado: `#FBE9E7` bg / `#B71C1C` text (vermelho-suave)
- **Convenção `data-todo`** estendida nesta fase:
  - `backend-auth-logout` — link "Sair"
  - `backend-account-update` — form de meus dados
  - `backend-account-delete` — botão "Excluir minha conta"
  - `backend-address-create` — form add-address
  - `backend-address-update` — form update-address
  - `backend-address-delete` — botão "Remover" endereço
  - `backend-address-set-primary` — botão "Tornar principal"
  - `backend-cep-autocomplete` — campos CEP (já em uso na F4)
  - `backend-order-track` — botão "Rastrear"
  - `backend-order-invoice` — link "Baixar nota fiscal"
- **JS vanilla puro** com máscaras (CPF não pode ser editado, CEP/Telefone/Data sim).
- **Avatar TODO:** `assets/images/elevra/avatar_maria.jpeg` ainda não existe. Como fallback aceitável durante TODO, usar `assets/images/avatar_1.jpeg` que já está no template (está em uso desde o Glowify). Adicionar comentário HTML `<!-- TODO Guilherme: substituir por avatar_maria.jpeg -->`.
- **Sincronização final:** após F5, **17 páginas** terão header/cart/footer idênticos (as 11 atuais + 6 novas — wishlist não tem sidebar, mas as 6 da área do cliente sim).

---

#### 5.11 Critérios de aceite (Fase 5)

**Comum a todas as 7 páginas:**
- [ ] `<head>` com `elevra-theme.css` depois de `style.css`
- [ ] Header / cart drawer / footer byte-a-byte idênticos a `index.html`
- [ ] Title segue padrão `Élevra — …`
- [ ] Breadcrumb compacto Início › Minha Conta › {página} (exceto my-account que termina em "Minha Conta" active)
- [ ] Sidebar `cs_account_nav` presente com 6 links na ordem: Minha Conta · Meus pedidos · Endereços · Meus dados · Favoritos · Sair
- [ ] Sidebar avatar + saudação "Olá, Maria Beatriz"
- [ ] `class="active"` correta no `<li>` da página atual
- [ ] Link "Sair" com `data-todo="backend-auth-logout"`
- [ ] Footer escuro substituído por footer Élevra padrão

**Sidebar byte-a-byte (sync das 6 páginas com sidebar):**
- [ ] `diff` do bloco `cs_account_nav` entre as 6 páginas (my-account, account-details, address, add-address, update-address, orders, order-details) = só `class="active"` muda

**`my-account.html`:**
- [ ] Saudação "Olá, Maria Beatriz ✨"
- [ ] 4 tiles: Meus pedidos (3 pedidos) · Endereços (2) · Meus dados · Favoritos
- [ ] Card "Último pedido" com #ELV-2025-0231 R$ 189,00 status "Aguardando pagamento"

**`account-details.html`:**
- [ ] Form com Nome, E-mail (disabled), Telefone (com máscara), CPF (disabled), Data nascimento (com máscara)
- [ ] Seção "Alterar senha" com 3 campos (atual, nova, confirmar)
- [ ] Link "Recuperar via e-mail" → `login.html`
- [ ] Botão "Salvar alterações"
- [ ] Seção "Excluir conta" no final (zona vermelha) com `data-todo="backend-account-delete"`

**`address.html`:**
- [ ] 2 cards de endereço: "Casa" (Principal) + "Trabalho"
- [ ] Card principal: badge "PRINCIPAL", botão Remover desabilitado
- [ ] Card alternativo: botões Editar + Remover + "Tornar principal"
- [ ] Botão `+ Adicionar endereço` no header → `add-address.html`

**`add-address.html` e `update-address.html`:**
- [ ] Form completo Brasil (Apelido, CEP, Rua, Nº, Complemento, Bairro, Cidade, UF, Recebedora, Telefone, checkbox principal)
- [ ] add: campos vazios + botão "Adicionar endereço"
- [ ] update: campos preenchidos com endereço Trabalho + botão "Salvar alterações"
- [ ] Máscaras CEP e Telefone funcionando

**`orders.html`:**
- [ ] Filter dropdown com 6 opções (Todos / Aguardando pagto / Em separação / Em trânsito / Entregue / Cancelado)
- [ ] **3 cards de pedido** na ordem: ELV-2025-0231, ELV-2025-0118, ELV-2025-0042
- [ ] Cada card: ID + data, descrição dos itens, badge de status, valor, botão "Ver detalhes" + ação contextual ("Pagar agora" / "Rastrear" / "Comprar de novo")

**`order-details.html`:**
- [ ] Header com `Pedido #ELV-2025-0118` + data + badge "Em trânsito"
- [ ] Timeline com 5 steps: Confirmado ✓ → Pago ✓ → Em separação ✓ → Em trânsito (atual, com glow) → Entregue (cinza)
- [ ] Bloco rastreio com `BR123456789ELV` + botão Correios
- [ ] Lista de itens: Top Canelado R$ 169 + Legging Sculpt R$ 229
- [ ] Resumo: Subtotal R$ 398 + Frete R$ 24,90 + Cupom −R$ 24,90 + **Total R$ 398,00**
- [ ] Endereço de entrega completo
- [ ] Pagamento: "Pix · aprovado em 28/04/2026 às 14:32 · R$ 398,00"
- [ ] Botões: ← Voltar para pedidos · Comprar de novo · Baixar nota fiscal (com `data-todo`)

**Limpeza geral:**
- [ ] Nenhuma menção a `Glowify`, `Laralink`, `Privelle`, `Jhon Bironi`, `jhon.bironi@gmail.com`, `+088123098123`, `Orlando`, `FL 32809`, `203069`, `Country/Region`, `State/Province`, `ZIP Code`, `Cash on Delivery`, `Display Name`, `Thumbnail`, `Pending`, `Subscribe to Our Newsletter`, valores em `$`
- [ ] Texto 100% pt-BR
- [ ] Atualizar tabela §2: as 7 páginas 🟡 → ✅
- [ ] Adicionar entrada no histórico §8

---

### Fase 6 — Blog ✅ COMPLETA
**Objetivo:** transformar `blog-grid.html` em listagem editorial Élevra com 1 featured + 6 posts + pills de filtro; transformar `blog-details.html` em artigo single sem sidebar; apagar `blog.html` e `blog-list.html`. Atualizar links `#` de "Blog" nas 18 páginas para `blog-grid.html`.

**Arquivos que serão tocados:**
- ✏️ Editar: `blog-grid.html` (783 linhas → reduz)
- ✏️ Editar: `blog-details.html` (771 linhas → reduz)
- 🗑 Apagar: `blog.html`, `blog-list.html`
- ✏️ Auditar e atualizar links `<a href="#">Blog</a>`: nav central + footer "Explorar" das 18 páginas Élevra

**Arquivos NÃO tocar:** `elevra-theme.css`, `style.css`, `main.js`, qualquer outro `.html`.

**Decisões da fase (aprovadas 2026-05-12):**
1. **6 posts no grid** (3×2 desktop / 1×6 mobile)
2. **Single column clean** — sem sidebar nem em listagem nem em details
3. **Featured post no topo** do `blog-grid` (1 hero grande + 6 cards abaixo)
4. **Sem comentários** em `blog-details`
5. **4 categorias oficiais:** Moda · Fit · Make · Lifestyle
6. **Pills de filtro** no topo do grid: Todos · Moda · Fit · Make · Lifestyle (sem JS, placeholder)
7. **Apagar `blog.html` e `blog-list.html`** ao final
8. **Autora padrão:** "Equipe Élevra"
9. **CTA final do artigo** linka para a vertical da categoria do post
10. **3 posts relacionados** no fim do `blog-details.html`

---

#### 6.1 Setup geral comum

**`<head>`:** seguir §3.1.
- Title `blog-grid.html`: `Élevra — Diário Élevra: moda, fit, make e lifestyle`
- Title `blog-details.html`: `Élevra — A nova era da alfaiataria leve`

**Header / cart drawer / footer:** copiar **byte-a-byte de `index.html`**. Cuidado com a indentação inicial (4 espaços) das tags `<header>`, `<div class="cs_cart_card_wrap">`, `<footer>` — manter conforme padrão consolidado nas 18 páginas anteriores.

**Scripts:** padrão §3.5.

---

#### 6.2 Catálogo de 7 posts (1 featured + 6 grid)

**Tabela mestra de posts** (ordem editorial — featured primeiro, depois 6 do grid):

| # | Slug | Categoria | Título | Resumo (subtítulo) | Data | Min leitura | Imagem (path) |
|---|---|---|---|---|---|---|---|
| **F** | `alfaiataria-leve` | MODA | A nova era da alfaiataria leve | Tecidos com toque sedoso e modelagens fluidas redefinem o que entendemos por traje formal. | 8 mai 2026 | 6 min | `assets/images/blog/post_1.jpeg` |
| 1 | `pecas-atemporais` | MODA | 5 peças atemporais que valem o investimento | Da camisa branca ao trench coat: o que considerar antes de comprar para décadas. | 2 mai 2026 | 4 min | `assets/images/blog/post_2.jpeg` |
| 2 | `skincare-manha` | MAKE | Skincare de manhã: o ritual de 4 passos | Limpar, tonificar, proteger e hidratar. A rotina que cabe em qualquer agenda. | 28 abr 2026 | 5 min | `assets/images/blog/post_3.jpeg` |
| 3 | `look-monocromatico` | MODA | Como compor um look monocromático em 3 tons | A regra dos três tons da mesma família — e quando vale quebrar. | 22 abr 2026 | 4 min | `assets/images/blog/post_4.jpeg` |
| 4 | `pilates-classico-vs-contemporaneo` | FIT | Pilates clássico vs. contemporâneo: qual escolher | Diferenças de método, equipamento e propósito — com dicas para iniciar. | 15 abr 2026 | 7 min | `assets/images/blog/post_5.jpeg` |
| 5 | `perfumaria-nicho` | MAKE | Perfumaria nicho: como construir seu repertório | Por onde começar, como combinar famílias olfativas e o que evita o arrependimento. | 8 abr 2026 | 8 min | `assets/images/blog/post_6.jpeg` |
| 6 | `neutros-da-estacao` | LIFESTYLE | Os neutros que vão dominar a próxima estação | Nude, champagne, marfim, areia: a paleta calma do verão a 2026. | 1 abr 2026 | 5 min | `assets/images/blog/post_7.jpeg` |

**Imagens existentes:** `post_1.jpeg` até `post_8.jpeg` já estão em `assets/images/blog/`. **Reusar.** Sem TODOs nesta fase.

**Categorias e cores das pills/badges** (ajuste no inline style):

| Categoria | Bg | Cor texto |
|---|---|---|
| MODA | `var(--el-vinho)` (#6E4D55) | #fff |
| FIT | `var(--el-rose-gold)` (#B88A7A) | #fff |
| MAKE | `var(--el-champagne)` (#D7C3A5) | `var(--el-preto)` |
| LIFESTYLE | `var(--el-preto)` (#1E1B1C) | #fff |

---

#### 6.3 `blog-grid.html`

##### 6.3.1 Remoções

| Bloco | Localização (~linha) | Por quê |
|---|---|---|
| Header inteiro | 20-426 | Substituir por `el-header-minimal` |
| Hero "Explore the World of Beauty and Fashion" | 427-440 | Substituir por hero compacto §6.3.2 |
| Grid atual (6 cards copy Glowify) | 441-650 | Substituir por featured + 6 cards Élevra §6.3.3-4 |
| CTA Section antes do footer | 650-672 | Remover totalmente — é newsletter signup Glowify |
| Footer escuro (cs_style_2) | 673-776 | Substituir por footer Élevra |

##### 6.3.2 Hero

```html
<!-- TODO Guilherme: adicionar assets/images/blog_hero.jpeg -->
<div class="cs_breadcamp_wrap cs_style_2 cs_bg_filed" data-src="assets/images/blog_hero.jpeg">
  <div class="container">
    <div class="cs_breadcamp_in">
      <h1 class="cs_breadcamp_title cs_fs_36 cs_semibold cs_white_color">Diário Élevra</h1>
      <ol class="breadcrumb cs_fs_18 mb-0 cs_white_color">
        <li class="breadcrumb-item"><a href="index.html">Início</a></li>
        <li class="breadcrumb-item active">Diário</li>
      </ol>
    </div>
  </div>
</div>
```

##### 6.3.3 Pills de filtro

Logo abaixo do hero, antes do featured:

```html
<div class="cs_height_60 cs_height_lg_50"></div>
<div class="container">
  <div style="display: flex; gap: 8px; flex-wrap: wrap; justify-content: center; margin-bottom: 48px;">
    <a href="#" class="cs_blog_filter_pill active" data-filter="all" style="padding: 8px 20px; border: 1px solid var(--el-vinho); background: var(--el-vinho); color: #fff; border-radius: 999px; font-size: 13px; font-weight: 500; letter-spacing: 0.06em; text-transform: uppercase; text-decoration: none;">Todos</a>
    <a href="#" class="cs_blog_filter_pill" data-filter="moda" style="padding: 8px 20px; border: 1px solid var(--el-vinho); background: transparent; color: var(--el-vinho); border-radius: 999px; font-size: 13px; font-weight: 500; letter-spacing: 0.06em; text-transform: uppercase; text-decoration: none;">Moda</a>
    <a href="#" class="cs_blog_filter_pill" data-filter="fit" style="padding: 8px 20px; border: 1px solid var(--el-vinho); background: transparent; color: var(--el-vinho); border-radius: 999px; font-size: 13px; font-weight: 500; letter-spacing: 0.06em; text-transform: uppercase; text-decoration: none;">Fit</a>
    <a href="#" class="cs_blog_filter_pill" data-filter="make" style="padding: 8px 20px; border: 1px solid var(--el-vinho); background: transparent; color: var(--el-vinho); border-radius: 999px; font-size: 13px; font-weight: 500; letter-spacing: 0.06em; text-transform: uppercase; text-decoration: none;">Make</a>
    <a href="#" class="cs_blog_filter_pill" data-filter="lifestyle" style="padding: 8px 20px; border: 1px solid var(--el-vinho); background: transparent; color: var(--el-vinho); border-radius: 999px; font-size: 13px; font-weight: 500; letter-spacing: 0.06em; text-transform: uppercase; text-decoration: none;">Lifestyle</a>
  </div>
</div>
```

(Pills são placeholders visuais. Filtragem real fica para fase de backend/JS futuro. Atributo `data-filter` deixa o hook pronto.)

##### 6.3.4 Featured post (1 destacado)

Logo após as pills:

```html
<div class="container">
  <a href="blog-details.html" class="cs_blog_featured" style="display: grid; grid-template-columns: 1fr 1fr; gap: 0; background: #fff; border-radius: 12px; overflow: hidden; box-shadow: 0 4px 24px rgba(110,77,85,0.08); text-decoration: none; margin-bottom: 64px;">
    <div class="cs_blog_featured_thumb" style="background-image: url('assets/images/blog/post_1.jpeg'); background-size: cover; background-position: center; min-height: 380px;"></div>
    <div class="cs_blog_featured_info" style="padding: 48px 40px; display: flex; flex-direction: column; justify-content: center;">
      <div style="display: inline-block; padding: 4px 12px; background: var(--el-vinho); color: #fff; border-radius: 999px; font-size: 11px; font-weight: 500; letter-spacing: 0.08em; text-transform: uppercase; align-self: flex-start; margin-bottom: 16px;">Moda</div>
      <h2 class="cs_secondary_font cs_primary_color" style="font-size: 36px; font-weight: 500; line-height: 1.2; margin-bottom: 16px;">A nova era da alfaiataria leve</h2>
      <p class="cs_light cs_fs_18" style="margin-bottom: 24px;">Tecidos com toque sedoso e modelagens fluidas redefinem o que entendemos por traje formal.</p>
      <div class="cs_light cs_fs_14 cs_ternary_color">Equipe Élevra · 8 mai 2026 · 6 min de leitura</div>
    </div>
  </a>
</div>

<style>
  @media (max-width: 767px) {
    .cs_blog_featured { grid-template-columns: 1fr !important; }
    .cs_blog_featured_thumb { min-height: 240px !important; }
    .cs_blog_featured_info { padding: 32px 24px !important; }
    .cs_blog_featured_info h2 { font-size: 28px !important; }
  }
</style>
```

##### 6.3.5 Grid de 6 posts

```html
<div class="container">
  <div class="row cs_gap_y_40">

    <!-- 6 cards (per-block transform) -->
    <!-- Template per-card: -->
    <div class="col-lg-4 col-md-6">
      <div class="cs_post cs_style_2 cs_type_1 cs_radius_8" data-category="{slug-categoria-lower}">
        <a href="blog-details.html" class="cs_post_thumb cs_bg_filed cs_radius_8">
          <img src="{path-imagem}" alt="{título}">
        </a>
        <div class="cs_post_info">
          <div class="cs_post_category text-uppercase cs_light cs_white_color" style="background: {bg-categoria}; color: {cor-texto};">{CATEGORIA}</div>
          <div class="cs_post_meta cs_light cs_primary_color">
            <span>Equipe Élevra</span>
            <span>{data}</span>
          </div>
          <h2 class="cs_post_title cs_fs_24 cs_medium cs_secondary_font"><a href="blog-details.html">{título}</a></h2>
          <p class="cs_light cs_fs_14 cs_ternary_color" style="margin-top: 8px;">{tempo} de leitura</p>
        </div>
      </div>
    </div>

  </div>
  <div class="cs_height_120 cs_height_lg_70"></div>
</div>
```

**Substituições por card** (6 cards na ordem: posts 1-6 da tabela §6.2):

| # | data-category | bg-categoria | cor-texto | path-imagem | data | tempo |
|---|---|---|---|---|---|---|
| 1 | `moda` | `var(--el-vinho)` | `#fff` | `assets/images/blog/post_2.jpeg` | 2 mai 2026 | 4 min |
| 2 | `make` | `var(--el-champagne)` | `var(--el-preto)` | `assets/images/blog/post_3.jpeg` | 28 abr 2026 | 5 min |
| 3 | `moda` | `var(--el-vinho)` | `#fff` | `assets/images/blog/post_4.jpeg` | 22 abr 2026 | 4 min |
| 4 | `fit` | `var(--el-rose-gold)` | `#fff` | `assets/images/blog/post_5.jpeg` | 15 abr 2026 | 7 min |
| 5 | `make` | `var(--el-champagne)` | `var(--el-preto)` | `assets/images/blog/post_6.jpeg` | 8 abr 2026 | 8 min |
| 6 | `lifestyle` | `var(--el-preto)` | `#fff` | `assets/images/blog/post_7.jpeg` | 1 abr 2026 | 5 min |

##### 6.3.6 Imagens TODO em blog-grid.html

- `assets/images/blog_hero.jpeg`

(Imagens dos posts já existem no template; reaproveitar `post_1.jpeg` até `post_7.jpeg`.)

---

#### 6.4 `blog-details.html`

##### 6.4.1 Remoções

| Bloco | Localização (~linha) | Por quê |
|---|---|---|
| Header | 20-426 | Substituir |
| Sidebar inteira (Search + Categories + Recent Posts + Tags) — `<div class="col-lg-4">` envolvendo `<div class="cs_sidebar cs_right_sidebar ...">` | ~440-511 | Decisão #2 — single column clean |
| Wrapper `col-lg-8` do conteúdo | 512 | Substituir por container centralizado §6.4.3 |
| `<i class="fa-solid fa-comment-dots"></i> 354 Comments` no meta | ~521-523 | Decisão #4 — sem comentários |
| Seção de comentários inteira (se existir após o body do artigo) | depois do corpo | Decisão #4 |
| CTA Section antes do footer | 638-660 | Substituir por CTA Élevra contextual §6.4.6 |
| Footer escuro | 661-764 | Substituir por footer Élevra |

##### 6.4.2 Breadcrumb

```html
<div class="container">
  <div class="cs_height_45 cs_height_lg_45"></div>
  <ol class="breadcrumb cs_fs_18 mb-0">
    <li class="breadcrumb-item"><a href="index.html">Início</a></li>
    <li class="breadcrumb-item"><a href="blog-grid.html">Diário</a></li>
    <li class="breadcrumb-item active">A nova era da alfaiataria leve</li>
  </ol>
  <div class="cs_height_30 cs_height_lg_30"></div>
</div>
```

##### 6.4.3 Artigo single column (max-width 800px centralizado)

```html
<div class="container">
  <article class="cs_blog_details cs_light" style="max-width: 800px; margin: 0 auto;">

    <!-- Categoria badge no topo -->
    <div style="text-align: center; margin-bottom: 16px;">
      <span style="display: inline-block; padding: 6px 16px; background: var(--el-vinho); color: #fff; border-radius: 999px; font-size: 12px; font-weight: 500; letter-spacing: 0.08em; text-transform: uppercase;">Moda</span>
    </div>

    <!-- Título -->
    <h1 class="cs_secondary_font cs_primary_color text-center" style="font-size: 48px; font-weight: 500; line-height: 1.15; margin-bottom: 20px;">A nova era da alfaiataria leve</h1>

    <!-- Subtítulo -->
    <p class="cs_light cs_fs_18 text-center" style="max-width: 640px; margin: 0 auto 28px; color: var(--ternary);">Tecidos com toque sedoso e modelagens fluidas redefinem o que entendemos por traje formal.</p>

    <!-- Meta -->
    <div class="cs_post_meta text-center" style="margin-bottom: 48px; color: var(--ternary); font-size: 14px;">
      <span><i class="fa-solid fa-circle-user"></i> Equipe Élevra</span>
      <span style="margin-left: 16px;"><i class="fa-solid fa-clock"></i> 8 mai 2026</span>
      <span style="margin-left: 16px;"><i class="fa-regular fa-eye"></i> 6 min de leitura</span>
    </div>

    <!-- Hero image -->
    <img src="assets/images/blog/post_1.jpeg" alt="A nova era da alfaiataria leve" style="width: 100%; height: auto; border-radius: 8px; margin-bottom: 48px;">

    <!-- Body -->
    <div style="font-size: 17px; line-height: 1.75; color: var(--secondary);">
      <p>Por décadas, alfaiataria foi sinônimo de rigidez: ombros estruturados, cintura marcada, cair impecavelmente reto. A nova alfaiataria leve abandona esses códigos sem perder a sofisticação. Em vez de tecidos pesados, viscose com toque de seda. Em vez de modelagem fechada, caimento solto que se move com o corpo.</p>

      <h2 class="cs_secondary_font cs_primary_color" style="font-size: 28px; font-weight: 500; margin-top: 40px; margin-bottom: 16px;">Os tecidos que estão dominando</h2>
      <p>Viscose com elastano, crepe acetinado e linho misto formam o trio que está reescrevendo as peças de trabalho. Eles compartilham uma característica essencial: drape — a forma como o tecido cai sobre o corpo. Diferente da alfaiataria clássica, que é construída em cima de entretelas e cortes precisos, esses tecidos pedem o oposto: deixar a gravidade fazer o trabalho.</p>
      <p>O resultado é um look que parece formal de longe e confortável de perto — exatamente o que a vida atual exige.</p>

      <img src="assets/images/blog/post_4.jpeg" alt="Detalhe de modelagem leve" style="width: 100%; height: auto; border-radius: 8px; margin: 32px 0;">

      <h2 class="cs_secondary_font cs_primary_color" style="font-size: 28px; font-weight: 500; margin-top: 40px; margin-bottom: 16px;">Como adaptar para o dia a dia</h2>
      <p>O blazer leve substitui o cardigan. A calça com pregas frontais funciona com tênis branco no almoço e com sandália de salto fino à noite. A camisa de manga balão dispensa a necessidade de acessórios. A regra é simples: cada peça precisa funcionar em pelo menos três contextos diferentes.</p>

      <h2 class="cs_secondary_font cs_primary_color" style="font-size: 28px; font-weight: 500; margin-top: 40px; margin-bottom: 16px;">A paleta que sustenta o estilo</h2>
      <p>Champagne, vinho rosé, marfim e nude. A alfaiataria leve casa naturalmente com a paleta neutra-quente — cores que envelhecem bem, combinam entre si e atravessam estações sem parecer datadas. É roupa para guardar, não para descartar no fim do ano.</p>
    </div>

    <!-- Tags -->
    <div style="margin-top: 48px; padding-top: 32px; border-top: 1px solid rgba(110,77,85,0.15);">
      <p class="cs_fs_14 cs_light" style="margin-bottom: 12px;">Tags:</p>
      <div style="display: flex; gap: 8px; flex-wrap: wrap;">
        <a href="blog-grid.html" class="tag-cloud-link" style="padding: 6px 14px; background: var(--accent-light); color: var(--el-vinho); border-radius: 999px; font-size: 13px; text-decoration: none;">Moda</a>
        <a href="blog-grid.html" class="tag-cloud-link" style="padding: 6px 14px; background: var(--accent-light); color: var(--el-vinho); border-radius: 999px; font-size: 13px; text-decoration: none;">Alfaiataria</a>
        <a href="blog-grid.html" class="tag-cloud-link" style="padding: 6px 14px; background: var(--accent-light); color: var(--el-vinho); border-radius: 999px; font-size: 13px; text-decoration: none;">Atemporal</a>
        <a href="blog-grid.html" class="tag-cloud-link" style="padding: 6px 14px; background: var(--accent-light); color: var(--el-vinho); border-radius: 999px; font-size: 13px; text-decoration: none;">Tecidos</a>
      </div>
    </div>

  </article>
</div>
```

##### 6.4.4 CTA contextual fim do artigo

Como o post âncora é categoria **Moda**, CTA aponta para a vitrine de Moda. (Quando criar outros posts no futuro, ajustar para a categoria correspondente.)

```html
<div class="container">
  <div style="max-width: 800px; margin: 64px auto 0; padding: 48px 32px; background: var(--el-vinho); color: #fff; border-radius: 12px; text-align: center;">
    <p class="cs_fs_18" style="margin-bottom: 12px; opacity: 0.85;">Inspirou? Conheça a curadoria.</p>
    <h3 class="cs_secondary_font" style="font-size: 28px; font-weight: 500; margin-bottom: 24px; color: #fff;">Veja peças de alfaiataria leve em Moda</h3>
    <a href="moda.html" class="cs_btn cs_style_1 cs_fs_18 cs_medium" style="background: #fff; color: var(--el-vinho); border: none;">EXPLORAR MODA →</a>
  </div>
</div>
```

##### 6.4.5 3 posts relacionados

```html
<div class="cs_height_120 cs_height_lg_70"></div>
<div class="container">
  <h2 class="cs_secondary_font cs_primary_color text-center" style="font-size: 32px; font-weight: 500; margin-bottom: 48px;">Continue lendo</h2>
  <div class="row cs_gap_y_40">

    <!-- Post relacionado 1 (Moda) -->
    <div class="col-lg-4 col-md-6">
      <div class="cs_post cs_style_2 cs_type_1 cs_radius_8">
        <a href="blog-details.html" class="cs_post_thumb cs_bg_filed cs_radius_8">
          <img src="assets/images/blog/post_2.jpeg" alt="5 peças atemporais que valem o investimento">
        </a>
        <div class="cs_post_info">
          <div class="cs_post_category text-uppercase cs_light" style="background: var(--el-vinho); color: #fff;">Moda</div>
          <div class="cs_post_meta cs_light cs_primary_color">
            <span>Equipe Élevra</span>
            <span>2 mai 2026</span>
          </div>
          <h2 class="cs_post_title cs_fs_24 cs_medium cs_secondary_font"><a href="blog-details.html">5 peças atemporais que valem o investimento</a></h2>
        </div>
      </div>
    </div>

    <!-- Post relacionado 2 (Moda) -->
    <div class="col-lg-4 col-md-6">
      <div class="cs_post cs_style_2 cs_type_1 cs_radius_8">
        <a href="blog-details.html" class="cs_post_thumb cs_bg_filed cs_radius_8">
          <img src="assets/images/blog/post_4.jpeg" alt="Como compor um look monocromático em 3 tons">
        </a>
        <div class="cs_post_info">
          <div class="cs_post_category text-uppercase cs_light" style="background: var(--el-vinho); color: #fff;">Moda</div>
          <div class="cs_post_meta cs_light cs_primary_color">
            <span>Equipe Élevra</span>
            <span>22 abr 2026</span>
          </div>
          <h2 class="cs_post_title cs_fs_24 cs_medium cs_secondary_font"><a href="blog-details.html">Como compor um look monocromático em 3 tons</a></h2>
        </div>
      </div>
    </div>

    <!-- Post relacionado 3 (Lifestyle) -->
    <div class="col-lg-4 col-md-6">
      <div class="cs_post cs_style_2 cs_type_1 cs_radius_8">
        <a href="blog-details.html" class="cs_post_thumb cs_bg_filed cs_radius_8">
          <img src="assets/images/blog/post_7.jpeg" alt="Os neutros que vão dominar a próxima estação">
        </a>
        <div class="cs_post_info">
          <div class="cs_post_category text-uppercase cs_light" style="background: var(--el-preto); color: #fff;">Lifestyle</div>
          <div class="cs_post_meta cs_light cs_primary_color">
            <span>Equipe Élevra</span>
            <span>1 abr 2026</span>
          </div>
          <h2 class="cs_post_title cs_fs_24 cs_medium cs_secondary_font"><a href="blog-details.html">Os neutros que vão dominar a próxima estação</a></h2>
        </div>
      </div>
    </div>

  </div>
</div>
<div class="cs_height_120 cs_height_lg_70"></div>
```

##### 6.4.6 Imagens em blog-details.html

Sem TODOs novos — reusa `post_1.jpeg` (hero) e `post_4.jpeg` (inline body).

---

#### 6.5 Apagar `blog.html` e `blog-list.html`

Após `blog-grid.html` e `blog-details.html` estarem prontos, **apagar os 2 arquivos** do diretório `Glowify - Template/`:

```bash
rm "Glowify - Template/blog.html" "Glowify - Template/blog-list.html"
```

E atualizar tabela §2: linhas de `blog.html` e `blog-list.html` removidas (estavam marcadas 🗑).

---

#### 6.6 Atualizar links "Blog" nas 18 páginas

Auditar e substituir todos os `<li><a href="#">Blog</a></li>` (nav central + footer "Explorar") por `<li><a href="blog-grid.html">Blog</a></li>`.

**Páginas afetadas** (todas as 18 com header/footer Élevra):
- index, moda, fit, make, shop, product-details, login, signup, wishlist, cart, checkout, my-account, account-details, address, add-address, update-address, orders, order-details
- (mais blog-grid e blog-details, mas estes já vão receber o link correto na construção)

Como header e footer são byte-a-byte sincronizados, o ideal é:
1. Atualizar **`index.html` primeiro** (fonte da verdade).
2. Re-rodar diff e propagar a correção em todos onde diff > 0.

**Atenção ao link "Sobre"** no nav central e "Sobre"/"Fale Conosco"/"Envio e Trocas"/"Dúvidas Frequentes" no footer: **continuam `#`** (Fase 7 ainda em standby).

---

#### 6.7 Notas de implementação

- **Per-block transform** (§1.6): aplicar nos 6 cards do grid (boundary `<div class="col-lg-4 col-md-6">`) e nos 3 posts relacionados.
- **Sem `data-todo`** novos nesta fase — blog placeholder não tem hooks de backend além do que poderia surgir num CMS futuro.
- **Sem newsletter signup** no fim do blog (consistente com decisões anteriores).
- **Indentação:** lembrar dos 4 espaços iniciais nas tags `<header>`, `<div class="cs_cart_card_wrap">`, `<footer>` — mesmo problema das F3 e F5.
- **CTA contextual fim do artigo:** quando outros posts forem criados (fase futura/CMS), trocar `moda.html` para a vertical correspondente da categoria do post.
- **Featured post** usa `<a>` envolvendo todo o card — se o filtro de pills for ativado no futuro, o featured pode precisar `data-category="moda"` no wrapper para esconder/mostrar conforme filtro. Adicionar atributo agora para evitar refatoração depois: `<a href="blog-details.html" class="cs_blog_featured" data-category="moda" ...>`.

---

#### 6.8 Critérios de aceite (Fase 6)

**blog-grid.html:**
- [ ] `<head>` com `elevra-theme.css` depois de `style.css`
- [ ] Header / cart drawer / footer byte-a-byte idênticos a `index.html`
- [ ] Title: `Élevra — Diário Élevra: moda, fit, make e lifestyle`
- [ ] Hero "Diário Élevra" com breadcrumb Início › Diário
- [ ] **5 pills** de filtro: Todos (active) · Moda · Fit · Make · Lifestyle, todas com `data-filter`
- [ ] **1 featured post** "A nova era da alfaiataria leve" (Moda) com bg image grande à esquerda + info à direita, com `data-category="moda"`
- [ ] **6 cards** no grid abaixo, cada com badge de categoria com cor correta da paleta:
  - Card 1: Moda — `5 peças atemporais que valem o investimento`
  - Card 2: Make — `Skincare de manhã: o ritual de 4 passos`
  - Card 3: Moda — `Como compor um look monocromático em 3 tons`
  - Card 4: Fit — `Pilates clássico vs. contemporâneo: qual escolher`
  - Card 5: Make — `Perfumaria nicho: como construir seu repertório`
  - Card 6: Lifestyle — `Os neutros que vão dominar a próxima estação`
- [ ] Cada card: imagem, badge, autor "Equipe Élevra", data, título, tempo de leitura
- [ ] Cada card e featured aponta para `blog-details.html`
- [ ] Sem CTA section / newsletter signup antes do footer

**blog-details.html:**
- [ ] Mesmo padrão de header/cart/footer/elevra-theme
- [ ] Title: `Élevra — A nova era da alfaiataria leve`
- [ ] Breadcrumb: Início › Diário › A nova era da alfaiataria leve
- [ ] **Sem sidebar** (single column max-width 800px centralizado)
- [ ] Badge categoria "Moda" centralizada no topo
- [ ] Título centralizado
- [ ] Subtítulo + meta (Equipe Élevra · 8 mai 2026 · 6 min de leitura)
- [ ] **Sem** "354 Comments" / contador de comentários
- [ ] Hero image
- [ ] Body com 3 `<h2>` + parágrafos + 1 `<img>` inline (post_4.jpeg)
- [ ] Tags clicáveis: Moda · Alfaiataria · Atemporal · Tecidos (todas → blog-grid.html)
- [ ] CTA fim com fundo vinho: "Veja peças de alfaiataria leve em Moda" → `moda.html`
- [ ] **3 posts relacionados** abaixo do CTA (Moda, Moda, Lifestyle), título "Continue lendo"

**Apagados:**
- [ ] `blog.html` removido do diretório
- [ ] `blog-list.html` removido do diretório
- [ ] Tabela §2 atualizada: linhas dos 2 arquivos removidas

**Atualização de links Blog (18 páginas):**
- [ ] `<li><a href="#">Blog</a></li>` substituído por `<li><a href="blog-grid.html">Blog</a></li>` no nav central E footer "Explorar" das 18 páginas Élevra
- [ ] `Sobre` continua `#` em todas
- [ ] Sync byte-a-byte das **20 páginas** (index, moda, fit, make, shop, product-details, login, signup, wishlist, cart, checkout, my-account, account-details, address, add-address, update-address, orders, order-details, blog-grid, blog-details) confirmada via diff

**Limpeza geral:**
- [ ] Nenhuma menção a `Glowify`, `Laralink`, `Privelle`, `Lisa Dominic`, `Fabian Wright`, `Diana Jones`, `354 Comments`, `Beauty Tips`, `PureGlow`, `Skincare Tips`, `Summer Beauty Essentials`, `Elevate Your Wardrobe`, `Explore the World of Beauty`, `Search...`, `Recent Posts`
- [ ] Texto 100% pt-BR
- [ ] Atualizar tabela §2: `blog-grid.html` 🟡 → ✅, `blog-details.html` 🟡 → ✅, remover linhas de `blog.html` e `blog-list.html`
- [ ] Adicionar entrada no histórico §8

---

### Fase 7 — Institucionais e 404 ⏸ STANDBY

> **Em pausa por decisão do dono (2026-05-08).** Reativar quando as decisões pendentes em §7 estiverem respondidas (especialmente texto oficial de Sobre, posição sobre loja física, lista de FAQs).
>
> Páginas afetadas: `about.html`, `contact.html`, `faq.html`, `store-location.html`, `404.html`.
>
> Enquanto estiver em standby:
> - Manter os links de "Sobre", "Fale Conosco", "Dúvidas Frequentes", "Envio e Trocas" como `href="#"` no footer das páginas Élevra (já é o estado atual).
> - **Não** apagar nem editar essas 5 HTMLs.
> - `404.html` continua servindo (raw Glowify) como fallback do Vercel — funcional, só não tem identidade Élevra ainda.

---

### Fase 8 — Limpeza final
- [ ] Auditar `Glowify - Template/assets/images/`: remover imagens órfãs (que ficaram no projeto mas nenhuma página referencia mais). Sugerido: gerar lista com grep de cada arquivo de imagem nas HTMLs e CSS, deletar os zerados.
- [ ] Auditar `assets/sass/` — se ninguém compila SASS no projeto, considerar apagar (o `style.css` já está distribuído pronto).
- [ ] Renomear pasta `Glowify - Template/` para `site/` ou `web/` (decisão do dono — mudança grande, exige ajustar o `vercel.json` e qualquer caminho).
- [ ] Substituir `favicon.png` pelo favicon Élevra.
- [ ] Conferir meta tags (description, og:image, og:title) em todas as páginas adaptadas.

---

## 5. Checklist de validação por página adaptada

Para cada página tocada, antes de marcar 🟡 → ✅:

- [ ] `<head>` carrega `elevra-theme.css` **depois** de `style.css`.
- [ ] Header padrão Élevra (`el-header-minimal`) idêntico ao da `index.html`.
- [ ] Footer padrão Élevra idêntico ao da `index.html`.
- [ ] Cart drawer presente logo após o header.
- [ ] Scripts no fim do `<body>` na ordem correta.
- [ ] Title segue padrão `Élevra — ...`.
- [ ] Nenhum link aponta para arquivo deletado (rodar grep dos nomes removidos em §2).
- [ ] Nenhum link aponta para `home-v*`, `shop-v*`, `product-details-v*` etc.
- [ ] Nenhuma menção a Glowify, Laralink, Privelle no HTML visível ou metadata.
- [ ] Texto 100% em pt-BR.
- [ ] Responsivo: testar em ≥1200px (desktop), 768px (tablet), 375px (mobile).
- [ ] Nenhum console error no browser.

---

## 6. Regras para agentes que trabalharem neste plano

1. **Sempre** ler [AGENTS.md](AGENTS.md) antes de tocar em arquivos.
2. **Sempre** classificar a tarefa antes de agir (ver §Fluxo obrigatório do AGENTS.md).
3. **Nunca** editar `style.css` do Glowify — só adicionar regras em `elevra-theme.css`.
4. **Nunca** introduzir framework novo (React, Vue, Tailwind, build tools) sem aprovação explícita.
5. **Nunca** simular backend (fake API, localStorage de carrinho persistente, etc.) sem aprovação — manter placeholders.
6. **Nunca** inventar copy de marca, números (avaliações, vendas, "+10.000 clientes"), produtos reais ou depoimentos.
7. **Sempre** usar a tabela de §2 como fonte da verdade do status — atualizar 🟡 → ✅ ao concluir uma página.
8. **Sempre** preferir copiar header/footer/cart-drawer da `index.html` em vez de reescrever.
9. **Sempre** trabalhar fase por fase. Não pular fase sem alinhar com o dono.
10. **Sempre** listar arquivos alterados e como validou (browser, grep, etc.) ao final da resposta.

---

## 7. Decisões pendentes (precisam do dono antes de avançar)

**Bloqueiam Fase 7 (institucionais — em standby):**
- [ ] `about.html`: texto oficial da marca (manifesto, história).
- [ ] Loja física: manter `store-location.html` ou apagar?
- [ ] Em `faq.html`: 8-12 perguntas reais que a marca quer responder.
- [ ] `contact.html`: endereço/telefone oficiais? Mapa real ou ilustração?

**Bloqueiam outras fases:**
- [x] ~~Make (F1): usar mesma estrutura de `moda.html`/`fit.html` ou layout específico?~~ → **Decidido 2026-05-08:** mesma estrutura, com tom mais carregado em rosa blush (acento `--el-rose-gold` mais presente; backgrounds e detalhes leaning para tons rosados/nude).
- [ ] Em `checkout.html` (F4): lista oficial de métodos de pagamento que a Élevra vai oferecer no MVP.
- [ ] Integração de blog real (CMS) ou tudo HTML estático? (F6)

**Não bloqueiam, mas devem ser respondidas em algum momento:**
- [ ] Renomear `Glowify - Template/` para algo neutro (afeta deploy).
- [ ] Favicon Élevra (PNG/SVG nas dimensões 16/32/180/192/512).
- [ ] Logo opcional para versão escura.

---

## 8. Histórico

| Data | Mudança |
|---|---|
| 2026-05-08 | Documento criado. Limpeza inicial: removidas pastas externas + 28 HTMLs variantes. 26 HTMLs restantes; 3 já em padrão Élevra. |
| 2026-05-08 | Fase 7 (institucionais + 404) movida para standby por decisão do dono — aguarda respostas das decisões pendentes. 5 páginas afetadas marcadas ⏸. |
| 2026-05-08 | Workflow definido: Claude = planner/cérebro, ChatGPT 5.5 = construtor. Adicionada §0. Próxima entrega esperada do planner: `briefs/F1-make.md`. |
| 2026-05-08 | Decisão Make: mesma estrutura de moda/fit, com tom rosa blush mais presente. Pergunta de §7 fechada. |
| 2026-05-08 | Fase 1 detalhada em §4 (specs executáveis, copy oficial, overrides rosa blush, checklist). Pronta para o ChatGPT 5.5 executar. Convenção: detalhar só a fase ativa por vez. |
| 2026-05-08 | Fase 1 executada: criado `make.html` a partir de `fit.html`, aplicada copy oficial Make, TODOs de assets finais, tom rosa blush scoped e sincronização de header/cart/footer nas páginas-âncora. |
| 2026-05-08 | Adicionada §1.6 "Notas de implementação — transformação per-card". Padrão reutilizável para fases futuras com markup repetido (F2 vitrine, F6 blog grid). |
| 2026-05-08 | Fase 1 fechada: link `Make` do footer "Explorar" atualizado para `make.html` em `index.html`, `moda.html`, `fit.html` e `make.html`; `Sobre` e `Blog` permanecem `#`. |
| 2026-05-08 | Fase 2 detalhada em §4 (PLP `shop.html` como vitrine agregada de 12 produtos das 3 verticais + PDP `product-details.html` âncora "Vestido Midi Champagne"). Decisões aprovadas: sem top-bar, sem vouchers, sem sold/reviews count, sem newsletter. |
| 2026-05-08 | Fase 2 executada e fechada: shop reduzido 1736→838 linhas, PDP 1167→481. Sync byte-a-byte das 6 páginas validado. Zero strings proibidas. |
| 2026-05-08 | Fase 3 detalhada em §4 (login/signup com form pt-BR + Google/Facebook visuais + modal forgot-password; wishlist em estado vazio). Estratégia auth: front pronto + `data-todo="backend-auth-*"` para plug futuro do backend. |
| 2026-05-08 | Fase 3 executada: `login.html` e `signup.html` adaptados com auth visual pt-BR, botões sociais e `data-todo="backend-auth-*"`; `login.html` recebeu modal de recuperação de senha; `wishlist.html` virou estado vazio com CTA para curadoria. Header/cart/footer sincronizados com `index.html`. |
| 2026-05-08 | Fase 3 fechada: ajuste cosmético do comentário `<!-- Start Header Section -->` em login/signup/wishlist. Sync byte-a-byte das 9 páginas (incluindo index) confirmada. |
| 2026-05-08 | Fase 4 detalhada em §4 (cart preenchido com 3 itens placeholder + checkout single-page Brasil-specific com Pix/Cartão/Boleto). Decisões aprovadas: sem multi-step, sem confirmação pós-compra, CPF e endereço BR completo, JS vanilla com máscaras + toggle do form de cartão. Convenção `data-todo="backend-checkout-*"` estendida com 9 pontos de plug. |
| 2026-05-08 | Fase 4 fechada: cart 855→402 linhas (-53%), checkout 719→430 (-40%). Sync byte-a-byte das 11 páginas validada. Todos os checks de §4.6 passaram (40+ critérios). Zero strings proibidas. |
| 2026-05-08 | Fase 5 detalhada em §4 (7 páginas da área do cliente: my-account, account-details, address, add-address, update-address, orders, order-details). Persona-âncora "Maria Élevra" definida em §5.1. Sidebar Élevra (§5.3) replicada byte-a-byte com 6 links. Pedido âncora #ELV-2025-0118 "Em trânsito" com timeline 5-steps. Convenção `data-todo` estendida com 9 novos pontos. |
| 2026-05-08 | Fase 4 executada: `cart.html` adaptado como sacola visual com 3 produtos placeholder, CEP/cupom e ações front-only; `checkout.html` adaptado como checkout BR single-page com identificação, endereço, Pix/Cartão/Boleto, máscaras vanilla e `data-todo="backend-*"`. Sem integração real de frete, cupom, pagamento, estoque ou pedido. |
| 2026-05-08 | Fase 1 fechada: link `Make` do footer "Explorar" atualizado para `make.html` em `index.html`, `moda.html`, `fit.html` e `make.html`; `Sobre` e `Blog` permanecem `#`. |
| 2026-05-08 | Fase 2 executada: `shop.html` adaptado como vitrine agregada Moda/Fit/Make com 12 cards e filtros oficiais; `product-details.html` adaptado para `Vestido Midi Champagne`, sem vouchers, contagens inventadas, desconto ou compra rápida. Header/cart/footer sincronizados com `index.html`. |
| 2026-05-12 | Fase 5 executada: 7 páginas da área do cliente adaptadas com persona Maria Beatriz Élevra, sidebar sincronizada, dashboard, dados, endereços, formulários BR, lista de pedidos e detalhe do pedido #ELV-2025-0118. Header/cart/footer sincronizados com `index.html`; pedidos seguem como mocks front-only com `data-todo="backend-*"`. |
| 2026-05-12 | Fase 5 fechada: ajuste cosmético de indentação (4 espaços) nas opening tags `<header>`, `<div class="cs_cart_card_wrap">` e `<footer>` das 7 páginas. Sync byte-a-byte das 18 páginas (incluindo index) confirmada. |
| 2026-05-12 | Fase 6 detalhada em §4 (blog-grid com featured + 6 cards + pills de filtro; blog-details single column max-width 800px com âncora "A nova era da alfaiataria leve"). Decisões: 4 categorias oficiais (Moda/Fit/Make/Lifestyle), sem sidebar, sem comentários, autora "Equipe Élevra". `blog.html` e `blog-list.html` serão apagadas. Atualização de links Blog `#` → `blog-grid.html` nas 18 páginas. |
| 2026-05-12 | Fase 6 executada: `blog-grid.html` adaptado como Diário Élevra com hero, pills, featured e 6 cards; `blog-details.html` adaptado como artigo single column "A nova era da alfaiataria leve" com CTA para Moda e 3 relacionados; `blog.html` e `blog-list.html` removidos; links Blog das 18 páginas Élevra atualizados para `blog-grid.html`. |
| 2026-05-12 | Fase 6 fechada: 100% dos critérios §6.8 passaram. blog-grid 783→346 linhas (-56%), blog-details 771→310 (-60%). Sync byte-a-byte das 19 páginas validada (todas vs index). Estado final do projeto: **20 páginas Élevra ativas** (incluindo index). Próximas fases: F7 em standby, F8 = limpeza final. |
