# Brief de Fotos — E-commerce Élevra

Documento de referência para geração das imagens do e-commerce Élevra
(home + 3 categorias) via Gemini ou outra IA generativa.

> **Como usar este arquivo**
>
> 1. Leia a seção [Brief global](#brief-global) — esse texto entra no início
>    de TODA prompt enviada ao Gemini.
> 2. Crie as pastas listadas em [Estrutura de pastas](#estrutura-de-pastas).
> 3. Para cada foto, copie o **Brief global** + o **bloco de prompt específico**
>    da tabela correspondente e cole no Gemini.
> 4. Salve o arquivo gerado exatamente no caminho indicado em "Arquivo final".
> 5. Use o [Checklist final](#checklist-final) para acompanhar o progresso.

---

## Sumário

1. [Decisões consolidadas](#decisões-consolidadas)
2. [Estrutura de pastas](#estrutura-de-pastas)
3. [Brief global](#brief-global)
4. [1. Globais (logo + breadcrumb)](#1-globais)
5. [2. Home — `index.html`](#2-home)
6. [3. Moda — `moda.html`](#3-moda)
7. [4. Fit — `fit.html`](#4-fit)
8. [5. Make — `make.html`](#5-make)
9. [Strings de UI para PT-BR](#strings-de-ui-para-pt-br)
10. [Workflow recomendado](#workflow-recomendado)
11. [Checklist final](#checklist-final)

---

## Decisões consolidadas

| Item | Definição |
|---|---|
| Idioma do site | PT-BR completo (UI, copy, navegação, nomes de produto, R$). |
| Template das categorias | `Glowify - Template/shop-with-banner.html` (banner topo + filtros + grid). |
| Páginas finais | `index.html` (home), `moda.html`, `fit.html`, `make.html`. |
| Produtos por categoria | 12 únicos (Moda 12 + Fit 12 + Make 12 = 36 PNGs). |
| Home — grid "Mais vendidos" | Reaproveita 12 das categorias (4 + 4 + 4). Sem fotos extras. |
| Total a gerar | ~54 imagens. |
| Paleta obrigatória | Nude `#F3ECE4` · Vinho Rosé `#6E4D55` · Champagne `#D7C3A5` · Rosé Gold `#B88A7A` · Preto Soft `#1E1B1C`. |
| Tipografia (em rótulos visíveis) | Bodoni Moda (display) · DM Sans (UI). |

---

## Estrutura de pastas

Criar **antes** de salvar as fotos:

```
Glowify - Template/assets/images/
├── moda/         <- CRIAR
├── fit/          <- CRIAR
├── make/         <- CRIAR
├── banner/       (já existe — substituir conteúdo)
├── blog/         (já existe — substituir conteúdo)
└── (raiz: substituir hero_bg_1.jpeg, category_img_*.jpeg etc.)
```

---

## Brief global

> **Cole este texto no início de toda prompt do Gemini.**

```
Marca: Élevra — curadoria premium feminina (moda, fit, make).
Público / modelo: mulher madura entre 28 e 45 anos, pele saudável e real,
postura confiante e serena, expressão presente. Sem sorriso de propaganda,
sem joia chamativa, sem tatuagens visíveis.

Paleta única e obrigatória — usar somente estas cores na cena, sem desvios:
- Nude Claro #F3ECE4
- Vinho Rosé Elegante #6E4D55
- Champagne Premium #D7C3A5
- Rosé Gold Digital #B88A7A
- Preto Soft Premium #1E1B1C

Não usar: pink forte, neon, dourado metálico exagerado, fundo branco puro
liso, makeup pesado, óculos espelhados, qualquer tatuagem visível, logos
de marcas reais.

Estética: editorial fashion premium, fotografia 35mm com grão sutil,
luz natural suave (manhã ou hora dourada baixa), muito espaço negativo,
respiração visual. Atmosfera de boutique sofisticada, NUNCA marketplace
genérico ou banco de imagens.

Para fotos de produto (PNG): fundo absolutamente transparente (alpha 0),
apenas o produto centralizado, com sombra natural sutil sob o item.
Sem cenário, sem props, sem packaging extra.

Quando precisar de texto visível em embalagem ou rótulo, usar PT-BR
(ex.: "Vinho Rosé", "Coleção", "Élevra").
```

---

## 1. Globais

Imagens reutilizadas em todas as páginas.

### G01 — Logo wordmark (`logo.svg` + `footer_logo.svg`)

> **Não usar Gemini para isso.** Gere SVG vetorial em editor (Figma,
> Illustrator, ou Inkscape).

- **Caminhos:**
  - `Glowify - Template/assets/images/logo.svg` (header — vinho)
  - `Glowify - Template/assets/images/footer_logo.svg` (footer — nude)
- **Especificações:**
  - Wordmark "**Élevra**" em **Bodoni Moda peso 500**.
  - Logo header: cor `#6E4D55` (vinho), fundo transparente.
  - Logo footer: cor `#F3ECE4` (nude), fundo transparente.
  - Largura ~280px, altura proporcional.

### G02 — Breadcrumb background

```
ESPECÍFICO:
Vista de cima de uma mesa de mármore champagne (#D7C3A5) com pétalas de
rosa nude secas espalhadas, frasco de perfume sem rótulo de vidro
transparente com líquido âmbar, taça de cristal meio cheia. Luz suave de
manhã vinda da direita. Composição clean. Vasta área à direita em tons
nude/champagne para overlay de texto. Aspect 1920x400, paisagem.
```

- **Arquivo final:** `Glowify - Template/assets/images/breadcamp_bg_1.jpeg`
- **Dimensão:** 1920 × 400px (banner faixa fina)

---

## 2. Home

### H01 — Hero principal

```
ESPECÍFICO:
Modelo madura (entre 35 e 42 anos) sentada em poltrona de veludo vinho
rosé (#6E4D55) num living minimalista de paredes nude (#F3ECE4),
vestindo vestido midi de seda em tom champagne. Luz lateral vinda de
janela grande à direita. Pose contemplativa: olhar pensativo para fora
do quadro à esquerda, mão direita tocando suavemente o queixo. Vasta
área à esquerda em sombra suave para overlay de texto editorial.
Atmosfera intimista. Aspect 1920x900, paisagem.
```

- **Arquivo final:** `Glowify - Template/assets/images/hero_bg_1.jpeg`
- **Dimensão:** 1920 × 900px

### H02 — Hero mini (PNG transparente)

```
ESPECÍFICO:
Frasco de perfume Élevra flutuando contra fundo absolutamente
transparente. Vidro retangular minimalista com líquido âmbar champagne,
tampa rosé gold (#B88A7A) acetinada, rótulo discreto em serifa Bodoni
Moda dizendo "Élevra Présence". Halo champagne sutil ao redor do frasco.
Sombra natural suave sob o produto. PNG com alfa transparente.
Aspect 600x800, retrato.
```

- **Arquivo final:** `Glowify - Template/assets/images/hero_mini_img_1.png`
- **Dimensão:** 600 × 800px PNG transparente

### H03 — Card categoria Moda

```
ESPECÍFICO:
Pessoa caminhando em corredor de mármore claro, blazer estruturado
champagne (#D7C3A5) e calça pantalona alfaiataria preto soft (#1E1B1C).
Vista do peito para baixo (anonimato editorial — sem rosto). Sandália
delicada champagne. Luz natural lateral. Atmosfera editorial fashion.
Aspect 800x1000, retrato.
```

- **Arquivo final:** `Glowify - Template/assets/images/category_img_1.jpeg`
- **Dimensão:** 800 × 1000px

### H04 — Card categoria Fit

```
ESPECÍFICO:
Modelo madura (35–42 anos) em estúdio de pilates com paredes nude
(#F3ECE4) e piso de madeira clara, vestindo top esportivo cor vinho rosé
(#6E4D55) e legging cor nude. Postura forte mas serena, alongando-se ou
em transição entre poses. Luz natural difusa. Sem suor exagerado, sem
estética de academia popular. Boutique studio premium.
Aspect 800x1000, retrato.
```

- **Arquivo final:** `Glowify - Template/assets/images/category_img_2.jpeg`
- **Dimensão:** 800 × 1000px

### H05 — Card categoria Make

```
ESPECÍFICO:
Closeup macio de uma mão feminina de pele clara segurando um batom mate
fechado de embalagem rosé gold (#B88A7A) acetinada, sobre uma penteadeira
de mármore champagne (#D7C3A5). Ao fundo desfocado: pétalas e frasco de
perfume. Tons exclusivamente nude/champagne/rosé gold. Foco no detalhe da
textura do batom. Luz suave de janela lateral.
Aspect 800x1000, retrato.
```

- **Arquivo final:** `Glowify - Template/assets/images/category_img_3.jpeg`
- **Dimensão:** 800 × 1000px

### H06 — Banner Moda recortado

```
ESPECÍFICO:
Modelo madura em vestido vinho rosé fluido de seda lavada, mão segurando
bolsa estruturada champagne com alça de corrente fina. Pose 3/4. Recorte
limpo em PNG com fundo absolutamente transparente. Sombra natural sob a
modelo. Aspect 600x800, retrato.
```

- **Arquivo final:** `Glowify - Template/assets/images/banner/banner_img_1.png`
- **Dimensão:** 600 × 800px PNG transparente

### H07 — Banner Fit recortado

```
ESPECÍFICO:
Modelo madura em conjunto fit canelado champagne (top + short), postura
confiante com mãos na cintura, pose frontal. Recortado em PNG com fundo
transparente. Sombra natural sob a modelo. Ar de boutique fitness, sem
estética de academia popular. Aspect 600x800, retrato.
```

- **Arquivo final:** `Glowify - Template/assets/images/banner/banner_img_2.png`
- **Dimensão:** 600 × 800px PNG transparente

### H08 — Banner Make recortado

```
ESPECÍFICO:
Bodegón de produtos de make em PNG transparente: paleta de sombras tons
nude aberta, batom rosé gold em pé, frasco de perfume e pincel kabuki —
tudo agrupado de forma natural sobre superfície champagne (#D7C3A5)
parcialmente visível, recortado limpo. Sombra natural sutil.
Aspect 600x800, retrato.
```

- **Arquivo final:** `Glowify - Template/assets/images/banner/banner_img_3.png`
- **Dimensão:** 600 × 800px PNG transparente

### H09 — Banner promocional "oferta"

```
ESPECÍFICO:
Mulher madura de costas vestindo robe acetinado champagne (#D7C3A5),
diante de um espelho oval com moldura rosé gold (#B88A7A). Reflexo dela
aplicando perfume no pulso. Quarto em tons nude. Luz suave de manhã.
Espaço amplo à direita para overlay de texto. Aspect 1200x600, paisagem.
```

- **Arquivo final:** `Glowify - Template/assets/images/offer.jpeg`
- **Dimensão:** 1200 × 600px

### H10 — CTA full-width

```
ESPECÍFICO:
Tecidos drapeados em vinho rosé (#6E4D55) e champagne (#D7C3A5), textura
macia de seda lavada. Luz dourada lateral baixa. Sem pessoas. Sem objetos.
Apenas tecido, dobras, sombra natural — abstrato editorial.
Aspect 1920x500, paisagem panorâmica.
```

- **Arquivo final:** `Glowify - Template/assets/images/cta_bg.jpeg`
- **Dimensão:** 1920 × 500px

### H11 — Background da Newsletter

```
ESPECÍFICO:
Cantinho aconchegante de mesa lateral em ambiente nude: xícara de café
de cerâmica off-white, pequeno buquê de rosas brancas em vasinho
champagne, livro de mesa marrom com lombada champagne fechado. Luz baixa
de fim de tarde. Atmosfera intimista, contemplativa. Sem pessoas.
Aspect 1200x500, paisagem.
```

- **Arquivo final:** `Glowify - Template/assets/images/newsletter_1.jpeg`
- **Dimensão:** 1200 × 500px

### H12 — Blog post 1

```
ESPECÍFICO:
Mão feminina escrevendo num caderno com capa nude (#F3ECE4) usando uma
caneta cor rosé gold (#B88A7A). Sobre uma mesa de madeira clara. Luz baixa
de fim de tarde vindo da esquerda. Apenas mão e parte do braço, mesa, e
caderno. Aspect 800x600, paisagem.
```

- **Arquivo final:** `Glowify - Template/assets/images/blog/post_1.jpeg`
- **Dimensão:** 800 × 600px

### H13 — Blog post 2

```
ESPECÍFICO:
Still life: três frascos de perfume de vidro transparente com líquido
âmbar de tampas variadas (rosé gold, champagne) e flores secas nude/champagne
dispostos sobre superfície de mármore champagne. Vista de cima ligeiramente
inclinada. Luz suave. Aspect 800x600, paisagem.
```

- **Arquivo final:** `Glowify - Template/assets/images/blog/post_2.jpeg`
- **Dimensão:** 800 × 600px

### H14 — Blog post 3

```
ESPECÍFICO:
Modelo madura de costas vestindo casaco de lã batido cor vinho rosé
(#6E4D55), caminhando sozinha em rua arborizada de outono em fim de
tarde. Folhas no chão. Luz dourada baixa. Aspect 800x600, paisagem.
```

- **Arquivo final:** `Glowify - Template/assets/images/blog/post_3.jpeg`
- **Dimensão:** 800 × 600px

---

## 3. Moda

### MD00 — Hero da página Moda

```
ESPECÍFICO:
Modelo madura (35–42 anos) sentada em banco de veludo nude (#F3ECE4)
num atelier de costura. Ao fundo: tecidos drapeados em rolos verticais nas
cores vinho rosé, champagne e nude. Vestindo conjunto de alfaiataria
champagne (blazer + calça). Luz lateral de janela grande à esquerda.
Vasta área à esquerda em sombra suave para overlay de texto
("Élevra Moda — alfaiataria, sofisticação, presença.").
Aspect 1920x600, paisagem.
```

- **Arquivo final:** `Glowify - Template/assets/images/moda_hero.jpeg`
- **Dimensão:** 1920 × 600px

### Produtos Moda (12 PNGs transparentes 800×1000)

> Todos: fundo absolutamente transparente, sombra natural sob o produto,
> apenas o item, sem cenário.

#### MD01 — Vestido Midi Seda Lavada (R$ 489)

```
ESPECÍFICO:
Vestido midi de seda lavada cor vinho rosé (#6E4D55) pendurado em cabide
de madeira nobre escura. Caimento drapeado natural. PNG fundo transparente.
Sombra suave sob o cabide. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/moda/produto_01.png`

#### MD02 — Blazer Estruturado Champagne (R$ 589)

```
ESPECÍFICO:
Blazer estruturado de alfaiataria cor champagne (#D7C3A5) sobre busto
invisível, vista frontal. Lapelas finas, dois botões discretos. PNG fundo
transparente. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/moda/produto_02.png`

#### MD03 — Calça Pantalona Alfaiataria (R$ 379)

```
ESPECÍFICO:
Calça pantalona de alfaiataria cor preto soft (#1E1B1C), dobrada
elegantemente em retângulo. Vista de cima. PNG fundo transparente.
Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/moda/produto_03.png`

#### MD04 — Saia Plissada Longa Nude (R$ 329)

```
ESPECÍFICO:
Saia plissada longa cor nude (#F3ECE4), capturada em movimento congelado
de leve giro. Plissados visíveis. Sensação de leveza editorial.
PNG fundo transparente. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/moda/produto_04.png`

#### MD05 — Camisa Seda Off-White (R$ 269)

```
ESPECÍFICO:
Camisa de seda cor champagne off-white com leve transparência, espalhada
parcialmente sobre superfície invisível. Botões discretos visíveis.
PNG fundo transparente. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/moda/produto_05.png`

#### MD06 — Bolsa Estruturada Rosé Gold (R$ 689)

```
ESPECÍFICO:
Bolsa estruturada de couro acetinado cor rosé gold (#B88A7A) com alça de
corrente fina dourada, vista 3/4. PNG fundo transparente. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/moda/produto_06.png`

#### MD07 — Tailleur Completo Champagne (R$ 1.190)

```
ESPECÍFICO:
Tailleur completo (jaqueta + calça) cor champagne (#D7C3A5), peças lado
a lado vista frontal sobre busto invisível. Editorial limpo. PNG fundo
transparente. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/moda/produto_07.png`

#### MD08 — Sobretudo Lã Vinho Rosé (R$ 789)

```
ESPECÍFICO:
Sobretudo de lã batida cor vinho rosé (#6E4D55) drapeado em cabide de
madeira nobre, caimento longo até o joelho. PNG fundo transparente.
Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/moda/produto_08.png`

#### MD09 — Vestido Envelope Preto Soft (R$ 449)

```
ESPECÍFICO:
Vestido envelope cor preto soft (#1E1B1C) drapeado verticalmente, decote
em V suave, manga 3/4. PNG fundo transparente. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/moda/produto_09.png`

#### MD10 — Cinto Wide Rosé Gold (R$ 189)

```
ESPECÍFICO:
Cinto largo de couro acetinado cor rosé gold (#B88A7A) com fivela
discreta dourada, enrolado em espiral natural. PNG fundo transparente.
Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/moda/produto_10.png`

#### MD11 — Lenço Seda Estampa Élevra (R$ 219)

```
ESPECÍFICO:
Lenço quadrado de seda com estampa abstrata em tons nude (#F3ECE4),
champagne (#D7C3A5) e rosé gold (#B88A7A). Dobrado parcialmente
mostrando a estampa. PNG fundo transparente. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/moda/produto_11.png`

#### MD12 — Sandália Slingback Champagne (R$ 549)

```
ESPECÍFICO:
Uma sandália slingback de couro champagne (#D7C3A5) com salto fino cor
rosé gold (#B88A7A), vista 3/4. Apenas uma sandália, não o par. PNG
fundo transparente. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/moda/produto_12.png`

---

## 4. Fit

### FT00 — Hero da página Fit

```
ESPECÍFICO:
Modelo madura (35–42 anos) em postura de yoga (warrior pose ou
alongamento sereno) numa sala minimalista de paredes nude (#F3ECE4) e
piso de madeira clara. Vestindo top esportivo cor vinho rosé (#6E4D55) e
legging cor nude. Plantas pequenas decorativas ao fundo. Luz natural
difusa de janela grande. Vasta área à direita em sombra suave para
overlay de texto ("Élevra Fit — força silenciosa.").
Boutique studio, NUNCA academia popular. Aspect 1920x600, paisagem.
```

- **Arquivo final:** `Glowify - Template/assets/images/fit_hero.jpeg`
- **Dimensão:** 1920 × 600px

### Produtos Fit (12 PNGs transparentes 800×1000)

#### FT01 — Top Canelado Vinho Rosé (R$ 169)

```
ESPECÍFICO:
Top esportivo canelado cor vinho rosé (#6E4D55) dobrado simetricamente,
pequena tag de couro rosé gold visível. PNG fundo transparente.
Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/fit/produto_01.png`

#### FT02 — Legging Cintura Alta Nude (R$ 219)

```
ESPECÍFICO:
Legging de cintura alta cor nude (#F3ECE4) estendida verticalmente,
costuras visíveis com sutileza, cós largo. PNG fundo transparente.
Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/fit/produto_02.png`

#### FT03 — Conjunto Fit Champagne (R$ 339)

```
ESPECÍFICO:
Conjunto fit (top esportivo + short) cor champagne (#D7C3A5), peças lado
a lado vista frontal. PNG fundo transparente. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/fit/produto_03.png`

#### FT04 — Garrafa Térmica Rosé Gold (R$ 149)

```
ESPECÍFICO:
Garrafa térmica de aço inox cor rosé gold (#B88A7A) acabamento fosco,
formato cilíndrico clean, com pequena estrela de 4 pontas (símbolo Élevra)
gravada discretamente. Vista frontal. PNG fundo transparente.
Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/fit/produto_04.png`

#### FT05 — Tapete Yoga Vinho Rosé (R$ 289)

```
ESPECÍFICO:
Tapete de yoga enrolado cor vinho rosé (#6E4D55) com alça de couro cor
rosé gold (#B88A7A) presa em volta. Vista 3/4. PNG fundo transparente.
Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/fit/produto_05.png`

#### FT06 — Tênis Training Rosé Gold (R$ 449)

```
ESPECÍFICO:
Tênis feminino de training branco com detalhes (cadarço, sola, logo
discreto) cor rosé gold (#B88A7A). Vista 3/4. Design minimalista.
SEM marca/logo de marca real visível. Apenas um pé, não o par.
PNG fundo transparente. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/fit/produto_06.png`

#### FT07 — Body Manga Longa Vinho Rosé (R$ 199)

```
ESPECÍFICO:
Body de manga longa cor vinho rosé (#6E4D55), gola V suave, sobre busto
invisível. Vista frontal. PNG fundo transparente. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/fit/produto_07.png`

#### FT08 — Short Bike Preto Soft (R$ 149)

```
ESPECÍFICO:
Short bike (estilo ciclista) cor preto soft (#1E1B1C) com faixa de
cintura larga, dobrado em retângulo limpo. PNG fundo transparente.
Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/fit/produto_08.png`

#### FT09 — Top Cropped Champagne (R$ 139)

```
ESPECÍFICO:
Top esportivo cropped cor champagne (#D7C3A5) com costas vazadas, vista
frontal sobre busto invisível. PNG fundo transparente. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/fit/produto_09.png`

#### FT10 — Mochila Esportiva Nude (R$ 379)

```
ESPECÍFICO:
Mochila esportiva cor nude (#F3ECE4) com zíperes e detalhes (alças,
fivelas) cor rosé gold (#B88A7A). Vista frontal. PNG fundo transparente.
Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/fit/produto_10.png`

#### FT11 — Bermuda Alfaiataria Fit (R$ 189)

```
ESPECÍFICO:
Bermuda de alfaiataria fit (esportiva premium) cor preto soft (#1E1B1C),
dobrada em retângulo limpo, costuras finas visíveis. PNG fundo transparente.
Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/fit/produto_11.png`

#### FT12 — Tênis Caminhada Champagne (R$ 359)

```
ESPECÍFICO:
Tênis feminino de caminhada cor nude (#F3ECE4) com detalhes champagne
(#D7C3A5). Perfil lateral. Apenas um pé. SEM marca real visível. PNG
fundo transparente. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/fit/produto_12.png`

---

## 5. Make

### MK00 — Hero da página Make

```
ESPECÍFICO:
Penteadeira de mármore champagne (#D7C3A5) com espelho oval grande de
moldura cor rosé gold (#B88A7A). Sobre a penteadeira, vários produtos de
make alinhados editorialmente: paleta de sombras aberta, batom em pé,
frasco de perfume, pincéis kabuki dispostos diagonalmente. Pequeno buquê
de rosas claras secas em vaso champagne. Luz natural de janela lateral.
SEM modelo no quadro principal — protagonismo dos produtos. Vasta área à
esquerda em sombra suave para overlay de texto ("Élevra Make — beauty
premium."). Aspect 1920x600, paisagem.
```

- **Arquivo final:** `Glowify - Template/assets/images/make_hero.jpeg`
- **Dimensão:** 1920 × 600px

### Produtos Make (12 PNGs transparentes 800×1000)

#### MK01 — Batom Mate Nº 01 Vinho Rosé (R$ 119)

```
ESPECÍFICO:
Batom mate fechado, embalagem cilíndrica cor rosé gold (#B88A7A)
acetinada com base discretamente angular, em pé verticalmente. Pequeno
detalhe gravado "Élevra" em serifa Bodoni Moda. PNG fundo transparente,
sombra natural. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/make/produto_01.png`

#### MK02 — Paleta de Sombras Élevra Nude (R$ 289)

```
ESPECÍFICO:
Paleta de sombras aberta com 9 cores em grid 3x3, exclusivamente nas
cores Élevra: nude, champagne, vinho rosé, rosé gold, preto soft (com
variações de matte e shimmer). Case da paleta com acabamento rosé gold
acetinado. Vista de cima. PNG fundo transparente. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/make/produto_02.png`

#### MK03 — Eau de Parfum Présence 50ml (R$ 299)

```
ESPECÍFICO:
Frasco de perfume retangular minimalista de vidro transparente, líquido
âmbar champagne visível dentro. Tampa cor rosé gold (#B88A7A). Rótulo
discreto frontal em serifa Bodoni Moda dizendo "Élevra Présence" em duas
linhas, cor vinho rosé (#6E4D55). PNG fundo transparente. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/make/produto_03.png`

#### MK04 — Base Líquida Luminosa (R$ 189)

```
ESPECÍFICO:
Base líquida em frasco de vidro transparente alto e fino, com pipeta
conta-gotas dourada. Líquido cor nude/bege visível. Rótulo frontal
discreto "Élevra" em serifa. PNG fundo transparente. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/make/produto_04.png`

#### MK05 — Kit Pincéis Profissional 4 Peças (R$ 269)

```
ESPECÍFICO:
4 pincéis de maquiagem com cabos de madeira nobre escura e ferrolho
metálico cor rosé gold (#B88A7A). Cerdas em tons creme/champagne.
Dispostos diagonalmente lado a lado. PNG fundo transparente.
Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/make/produto_05.png`

#### MK06 — Sérum Facial Dourado (R$ 249)

```
ESPECÍFICO:
Sérum facial em frasco de vidro translúcido âmbar dourado com conta-gotas
de tampa rosé gold. Pequena gota de produto reflexiva pousada na lateral.
Rótulo discreto "Élevra Sérum". PNG fundo transparente. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/make/produto_06.png`

#### MK07 — Iluminador Líquido Champagne (R$ 139)

```
ESPECÍFICO:
Iluminador líquido em frasco fino e alto, líquido cor champagne perolado
visível, tampa rosé gold com aplicador escondido. Rótulo discreto
"Élevra". PNG fundo transparente. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/make/produto_07.png`

#### MK08 — Blush em Pó Tom Rosé (R$ 99)

```
ESPECÍFICO:
Blush compacto aberto, case espelhado cor rosé gold (#B88A7A), pó cor
rosé suave visível com leve textura. Vista 3/4 ligeiramente aberto.
PNG fundo transparente. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/make/produto_08.png`

#### MK09 — Máscara de Cílios Alongadora (R$ 109)

```
ESPECÍFICO:
Máscara de cílios em embalagem cilíndrica cor rosé gold (#B88A7A)
acetinada, com a escova externa visível ao lado. Rótulo "Élevra".
PNG fundo transparente. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/make/produto_09.png`

#### MK10 — Lápis Labial Nude (R$ 79)

```
ESPECÍFICO:
Lápis labial cor nude (#F3ECE4) em forma cilíndrica fina e alta, com
tampa cor rosé gold (#B88A7A). Em pé verticalmente, fechado. PNG fundo
transparente. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/make/produto_10.png`

#### MK11 — Brume Facial Fixadora (R$ 129)

```
ESPECÍFICO:
Brume facial em frasco spray transparente, líquido suavemente rosado/nude
visível dentro, gatilho spray cor rosé gold. Rótulo discreto vertical
"Élevra Brume". PNG fundo transparente. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/make/produto_11.png`

#### MK12 — Hidratante Labial Rosé Gold (R$ 89)

```
ESPECÍFICO:
Hidratante labial em pote de vidro pequeno e baixo, com tampa cor rosé
gold (#B88A7A) acetinada. Conteúdo perolado nude visível através do vidro.
Vista 3/4. PNG fundo transparente. Aspect 800x1000.
```
**Arquivo:** `Glowify - Template/assets/images/make/produto_12.png`

---

## Strings de UI para PT-BR

Strings de interface que serão traduzidas pelo agente quando montar as
páginas finais (não precisa traduzir manualmente).

| Origem (EN) | Tradução (PT-BR) |
|---|---|
| Home / Shop / Pages / Blog / Contact | Início / Loja / Páginas / Blog / Contato |
| Search products… | Buscar produtos… |
| Add to Cart | Adicionar ao Carrinho |
| Buy Now | Comprar Agora |
| Wishlist | Favoritos |
| Cart | Carrinho |
| Featured Products | Em Destaque |
| New Arrivals | Novidades |
| Trending | Mais Procurados |
| Sort by | Ordenar por |
| Show 12 | Mostrar 12 |
| Filter by Price / Color / Size | Filtrar por Preço / Cor / Tamanho |
| Subscribe to our newsletter | Assine nossa curadoria |
| Help Center | Atendimento |
| My Account | Minha Conta |
| Orders | Pedidos |
| All rights reserved | Todos os direitos reservados |
| Customer Reviews | Avaliações |
| Read More | Saiba mais |
| View Details | Ver detalhes |
| Free shipping above $X | Frete grátis acima de R$ X |
| Discover the Latest Trending Product | Descubra a curadoria da estação |

---

## Workflow recomendado

Sequência sugerida para gerar as ~54 fotos sem perder consistência.

### Etapa 1 — Identidade (logo)
1. Gerar G01 manualmente em editor vetorial (Figma/Illustrator). Não usar
   IA generativa para o wordmark — controle tipográfico é crítico.

### Etapa 2 — Globais e referências
2. Gerar G02 (breadcrumb).
3. Gerar H01 (hero principal da home) — esta foto define o tom visual de
   toda a marca. Iterar até ficar perfeito antes de seguir.
4. Salvar essa imagem como **referência visual** ao gerar as próximas.

### Etapa 3 — Cards de categoria
5. H03 (Moda) → H04 (Fit) → H05 (Make).
6. Conferir se as 3 fotos parecem da mesma marca.

### Etapa 4 — Heroes das categorias
7. MD00 → FT00 → MK00.

### Etapa 5 — Banners e PNG transparentes
8. H02, H06, H07, H08 (banners home recortados).
9. H09, H10, H11 (oferta, CTA, newsletter).
10. H12, H13, H14 (blog).

### Etapa 6 — Produtos (em lotes)
11. Lote Moda: MD01–MD12 (12 produtos).
12. Lote Fit: FT01–FT12 (12 produtos).
13. Lote Make: MK01–MK12 (12 produtos).

### Dicas para manter consistência

- **Salve um "prompt-mãe"** com o brief global e cole no início de cada
  geração — não confie na IA para "lembrar" da paleta.
- **Use a primeira foto bem-sucedida como referência** ao gerar as
  seguintes (a maioria das ferramentas aceita upload de referência).
- **Gere em lotes da mesma categoria** (ex.: todas as fotos de Moda no
  mesmo dia / mesma sessão) para coerência cromática e de iluminação.
- **Para PNGs transparentes:** se o Gemini não gerar fundo realmente
  transparente, gere com fundo nude liso e remova o fundo depois em
  ferramenta como remove.bg ou Photoshop.
- **Verifique os hex codes:** se a IA gerar pink/magenta no lugar de
  vinho rosé, refine o prompt forçando "vinho rosé tom marsala suave,
  NUNCA pink ou magenta".

---

## Checklist final

Marque conforme for gerando e salvando.

### Globais
- [ ] G01 — `logo.svg` (gerado manualmente em vetor)
- [ ] G01 — `footer_logo.svg` (gerado manualmente em vetor)
- [ ] G02 — `breadcamp_bg_1.jpeg`

### Home (14 fotos)
- [ ] H01 — `hero_bg_1.jpeg`
- [ ] H02 — `hero_mini_img_1.png`
- [ ] H03 — `category_img_1.jpeg`
- [ ] H04 — `category_img_2.jpeg`
- [ ] H05 — `category_img_3.jpeg`
- [ ] H06 — `banner/banner_img_1.png`
- [ ] H07 — `banner/banner_img_2.png`
- [ ] H08 — `banner/banner_img_3.png`
- [ ] H09 — `offer.jpeg`
- [ ] H10 — `cta_bg.jpeg`
- [ ] H11 — `newsletter_1.jpeg`
- [ ] H12 — `blog/post_1.jpeg`
- [ ] H13 — `blog/post_2.jpeg`
- [ ] H14 — `blog/post_3.jpeg`

### Moda (13 fotos)
- [ ] MD00 — `moda_hero.jpeg`
- [ ] MD01 — `moda/produto_01.png`
- [ ] MD02 — `moda/produto_02.png`
- [ ] MD03 — `moda/produto_03.png`
- [ ] MD04 — `moda/produto_04.png`
- [ ] MD05 — `moda/produto_05.png`
- [ ] MD06 — `moda/produto_06.png`
- [ ] MD07 — `moda/produto_07.png`
- [ ] MD08 — `moda/produto_08.png`
- [ ] MD09 — `moda/produto_09.png`
- [ ] MD10 — `moda/produto_10.png`
- [ ] MD11 — `moda/produto_11.png`
- [ ] MD12 — `moda/produto_12.png`

### Fit (13 fotos)
- [ ] FT00 — `fit_hero.jpeg`
- [ ] FT01 — `fit/produto_01.png`
- [ ] FT02 — `fit/produto_02.png`
- [ ] FT03 — `fit/produto_03.png`
- [ ] FT04 — `fit/produto_04.png`
- [ ] FT05 — `fit/produto_05.png`
- [ ] FT06 — `fit/produto_06.png`
- [ ] FT07 — `fit/produto_07.png`
- [ ] FT08 — `fit/produto_08.png`
- [ ] FT09 — `fit/produto_09.png`
- [ ] FT10 — `fit/produto_10.png`
- [ ] FT11 — `fit/produto_11.png`
- [ ] FT12 — `fit/produto_12.png`

### Make (13 fotos)
- [ ] MK00 — `make_hero.jpeg`
- [ ] MK01 — `make/produto_01.png`
- [ ] MK02 — `make/produto_02.png`
- [ ] MK03 — `make/produto_03.png`
- [ ] MK04 — `make/produto_04.png`
- [ ] MK05 — `make/produto_05.png`
- [ ] MK06 — `make/produto_06.png`
- [ ] MK07 — `make/produto_07.png`
- [ ] MK08 — `make/produto_08.png`
- [ ] MK09 — `make/produto_09.png`
- [ ] MK10 — `make/produto_10.png`
- [ ] MK11 — `make/produto_11.png`
- [ ] MK12 — `make/produto_12.png`

---

**Total: 56 itens** (incluindo os 2 SVGs vetoriais).
Quando todo o checklist estiver marcado, me avise para eu montar as 4
páginas finais (`index.html`, `moda.html`, `fit.html`, `make.html`) com
PT-BR completo, copy Élevra e estrutura ajustada.
