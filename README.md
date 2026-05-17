# ✦ TripMe — Landing Page de Viagens

> Projeto de landing page desenvolvido como desafio prático de HTML e CSS puro, com foco em semântica, navegação interna e design responsivo.

---

## 📸 Visão Geral

A **TripMe** é uma landing page de turismo inspirada em vilarejos europeus — especialmente Hallstatt, na Áustria. A página apresenta uma proposta visual editorial, com estética vintage-travel, tipografia refinada e paleta dourada sobre tons creme e verde-floresta.

---

## 🗂️ Estrutura do Projeto

```
viagens--landing-page/
├── index.html
├── style.css
└── README.md
```

---

## 📄 Seções da Página

| # | ID | Nome |
|---|-----|------|
| — | `#home` | Navegação principal (`<nav>`) |
| — | `#banner` | Banner com imagem e texto overlay |
| 01 | `#tripme` | MinhaViagem |
| 02 | `#meetus` | NosEncontre |
| 03 | `#advice` | Conselhos |

Cada seção possui um link **"↑ Voltar ao topo"** que redireciona ao `<nav>` (`#home`), conforme exigido.

---

## ✅ Requisitos Atendidos

- [x] Banner dentro do `<main>` com imagem de fundo e texto overlay (`<h1>`)
- [x] Navegação mínima com `<nav>` e links internos via `href="#id"`
- [x] Navegação de retorno ao topo em todas as seções
- [x] Efeitos de `:hover` com `transition` em todos os elementos clicáveis
- [x] Tags semânticas: `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`
- [x] IDs únicos por seção para ancoragem interna
- [x] Atributos de acessibilidade (`alt`, `aria-label`)
- [x] Layout responsivo para mobile e desktop

---

## 🎨 Decisões de Design

- **Tipografia:** Playfair Display (display/títulos) + Lato (corpo) — par clássico com personalidade editorial
- **Paleta:** creme `#f5f0e8`, dourado `#c8982a`, verde-floresta `#2c3e2d`, tinta `#1a1610`
- **Banner:** imagem com `background-attachment: fixed` para efeito parallax
- **Cards e dicas:** elevação suave no hover com `transform: translateY` e `box-shadow`
- **CTA do banner:** botão com borda animada ao passar o mouse

---

## 🛠️ Tecnologias

- HTML5 semântico
- CSS3 puro (variáveis, flexbox, grid, transições, media queries)
- Google Fonts (Playfair Display + Lato)
- Imagem via Unsplash (CDN público)

---

## 🚀 Como visualizar

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/viagens--landing-page.git
   ```
2. Abra o arquivo `index.html` diretamente no navegador — não é necessário servidor.

---

## 📚 Conceitos Praticados

- Navegação interna com âncoras (`href="#id"`)
- Hierarquia de títulos e semântica HTML
- Diferença entre `class` e `id`
- Pseudo-classe `:hover` com `transition`
- Layout com CSS Grid e Flexbox
- Variáveis CSS (`--custom-properties`)
- Design responsivo com `@media queries`
- Acessibilidade básica com `aria-label` e `alt`

---

*Feito com ♥ para viajantes curiosos.*
