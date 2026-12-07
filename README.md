# Personal Portfolio

A two-page personal portfolio built with HTML, CSS, Bootstrap 5 and JavaScript: a login-style entry screen and a full one-page portfolio with introduction, education, skills, projects, services and testimonials.

**English** · [Português](#português)

## Overview

The project was developed for a course pre-exam from a simulated client brief. It is split into two documents: `index.html`, a centered login card that acts as the entry point, and `site.html`, the portfolio itself. The main page uses a fixed translucent navbar with smooth scrolling, Bootstrap's grid and components, Font Awesome icons and a pair of synchronized testimonial carousels.

## Pages and sections

### `index.html` — login / entry screen

- Centered card over a fixed background image.
- Username and password fields with native HTML validation:
  - username: at least 4 letters/numbers (`pattern="[A-Za-z0-9]{4,}"`);
  - password: at least 7 letters/numbers (`pattern="[A-Za-z0-9]{7,}"`).
- "Esqueceu a senha?", social login icons (Facebook, Twitter, Google) and a "Cadastrar-se" link — all placeholders.
- Gradient submit button; submitting navigates to `site.html`.

### `site.html` — main portfolio

- Fixed, blurred white navbar with logo, smooth-scroll links (Início, Minha Introdução, Serviços), a "Páginas" dropdown, Contato and a search field.
- Full-height hero banner with "Olá, eu sou o Wendell", the role "Frontend" and a short UI/UX introduction.
- Client logo strip and an experience counter ("3 meses de experiência").
- About section with a photo, personal description and highlight cards.
- "Jornada Incrível" timeline: Ensino Médio Técnico, Bacharelado em Ciência da Computação, Frontend UX/UI and three "Sem Experiência" placeholders for professional experience.
- Skills section with animated Bootstrap progress bars: Web Design 60%, HTML/CSS 90%, JavaScript 10%, React JS 0%, Angular JS 0%, Bootstrap 60%, Graphic Design 50% and UI/UX Design 70%.
- Project gallery with six image cards.
- Services grid with eight cards (web development and design, mobile apps, Android, PHP, Apple and generic development cards).
- Testimonials: two Bootstrap carousels (text and client photo) kept in sync by a small script; four testimonials with manual previous/next controls.
- Footer with logo, social links (Facebook, Twitter, LinkedIn, Dribbble, Instagram) and a 2025 copyright line.

## Features

- Responsive Bootstrap 5 grid with custom breakpoints at 991 px, 768 px, 576 px and smaller phone widths.
- Smooth scrolling (`scroll-behavior: smooth`).
- Animated hamburger icon built with CSS pseudo-elements.
- Hover transitions on nav links, buttons, form fields and social icons.
- Gradient login button and custom focus states in `style.css`.
- Synchronized carousels driven by Bootstrap's carousel events.

## Tech stack

| Layer | Details |
| --- | --- |
| Markup | HTML5 |
| Styling | CSS3 + Bootstrap 5.3.8 (CDN, with SRI) |
| Behavior | Vanilla JavaScript + Bootstrap bundle |
| Icons / fonts | Font Awesome 6.4 (CDN), Google Fonts Poppins |
| Images | Local `img/` and `icon/` folders referenced by the pages |

## Project structure

```text
portfolio-pessoal/
├── index.html   # Login / entry screen
├── site.html    # Main portfolio page
├── style.css    # Login page styles and background
└── site.css     # Portfolio layout, components and responsive rules
```

> **Asset note:** the pages reference files in `img/` (banners, gallery and testimonial photos) and `icon/` (logo, social and form icons). Those binary assets are not included in this code-only repository, so image slots will be empty until the folders are restored.

## Getting started

No build or server is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/Wendelljca/portfolio-pessoal.git
   ```

2. Open `index.html` and submit the form to reach `site.html`, or open `site.html` directly.

## Notes and limitations

- The login is a front-end demo only: it validates the format in the browser and navigates to `site.html`; there is no authentication, session or password check. Any username/password matching the pattern works.
- The search field, dropdown items, social links and contact links are decorative placeholders (`href="#"`).
- Bootstrap, Font Awesome and Google Fonts load from CDNs, so an internet connection is required for the intended appearance.
- The background image is set in `style.css`; without `img/Background_111.png`, the login page falls back to a plain background.

## Course context

Course project — Pré-Prova (November 2025) — using Bootstrap 5, custom CSS and JavaScript.

---

## Português

### Visão geral

O projeto foi desenvolvido para uma pré-prova do curso, a partir de um brief de cliente simulado. Ele é dividido em dois documentos: `index.html`, um cartão de login centralizado que serve de entrada, e `site.html`, o portfólio propriamente dito. A página principal usa navbar fixa e translúcida com rolagem suave, grade e componentes do Bootstrap, ícones do Font Awesome e dois carrosséis de depoimentos sincronizados.

### Páginas e seções

#### `index.html` — tela de login / entrada

- Cartão centralizado sobre uma imagem de fundo fixa.
- Campos de usuário e senha com validação nativa do HTML:
  - usuário: no mínimo 4 letras/números (`pattern="[A-Za-z0-9]{4,}"`);
  - senha: no mínimo 7 letras/números (`pattern="[A-Za-z0-9]{7,}"`).
- "Esqueceu a senha?", ícones de login social (Facebook, Twitter, Google) e link "Cadastrar-se" — todos placeholders.
- Botão de envio com gradiente; ao enviar, vai para `site.html`.

#### `site.html` — portfólio principal

- Navbar fixa e desfocada (efeito blur) com logo, links de rolagem suave (Início, Minha Introdução, Serviços), dropdown "Páginas", Contato e campo de busca.
- Banner de altura total com "Olá, eu sou o Wendell", o papel "Frontend" e uma breve introdução de UI/UX.
- Faixa de logos de clientes e contador de experiência ("3 meses de experiência").
- Seção sobre com foto, descrição pessoal e cartões de destaque.
- Linha do tempo "Jornada Incrível": Ensino Médio Técnico, Bacharelado em Ciência da Computação, Frontend UX/UI e três placeholders "Sem Experiência".
- Seção de habilidades com barras de progresso animadas: Web Design 60%, HTML/CSS 90%, JavaScript 10%, React JS 0%, Angular JS 0%, Bootstrap 60%, Graphic Design 50% e UI/UX Design 70%.
- Galeria de projetos com seis cartões de imagem.
- Grade de serviços com oito cartões (desenvolvimento e design web, apps móveis, Android, PHP, Apple e cartões genéricos).
- Depoimentos: dois carrosséis Bootstrap (texto e foto do cliente) sincronizados por um pequeno script; quatro depoimentos com controles manuais de anterior/próximo.
- Rodapé com logo, links sociais (Facebook, Twitter, LinkedIn, Dribbble, Instagram) e copyright de 2025.

### Funcionalidades

- Grade responsiva do Bootstrap 5 com breakpoints próprios em 991 px, 768 px, 576 px e larguras menores de celular.
- Rolagem suave (`scroll-behavior: smooth`).
- Ícone de menu hambúrguer animado com pseudo-elementos CSS.
- Transições de hover em links da navbar, botões, campos e ícones sociais.
- Botão de login com gradiente e estados de foco personalizados em `style.css`.
- Carrosséis sincronizados por meio dos eventos do carrossel do Bootstrap.

### Tecnologias

| Camada | Detalhes |
| --- | --- |
| Marcação | HTML5 |
| Estilos | CSS3 + Bootstrap 5.3.8 (CDN, com SRI) |
| Comportamento | JavaScript puro + bundle do Bootstrap |
| Ícones / fontes | Font Awesome 6.4 (CDN), Google Fonts Poppins |
| Imagens | Pastas locais `img/` e `icon/` referenciadas pelas páginas |

### Estrutura

```text
portfolio-pessoal/
├── index.html   # Tela de login / entrada
├── site.html    # Página principal do portfólio
├── style.css    # Estilos e fundo da tela de login
└── site.css     # Layout, componentes e regras responsivas do portfólio
```

> **Observação sobre assets:** as páginas referenciam arquivos em `img/` (banners, fotos da galeria e dos depoimentos) e `icon/` (logo, ícones sociais e de formulário). Esses arquivos binários não estão incluídos neste repositório somente de código, então os espaços de imagem ficarão vazios até as pastas serem restauradas.

### Como executar

Não precisa de build nem de servidor.

1. Clone o repositório:

   ```bash
   git clone https://github.com/Wendelljca/portfolio-pessoal.git
   ```

2. Abra `index.html` e envie o formulário para chegar a `site.html`, ou abra `site.html` diretamente.

### Observações e limitações

- O login é apenas uma demonstração de front-end: valida o formato no navegador e navega para `site.html`; não há autenticação, sessão ou verificação de senha. Qualquer usuário/senha dentro do padrão funciona.
- O campo de busca, os itens do dropdown, os links sociais e os links de contato são placeholders decorativos (`href="#"`).
- Bootstrap, Font Awesome e Google Fonts são carregados de CDNs, então é necessária conexão com a internet para o visual previsto.
- A imagem de fundo é definida em `style.css`; sem `img/Background_111.png`, a página de login usa um fundo simples.

### Contexto do projeto

Projeto de curso — Pré-Prova (novembro de 2025) — com Bootstrap 5, CSS próprio e JavaScript.
