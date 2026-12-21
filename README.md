# Portfólio pessoal — Wendell Junio

Portfólio front-end em HTML, CSS e Bootstrap 5, com uma tela de login de demonstração como entrada e uma página principal com apresentação, formação, habilidades e projetos.

**Português** · [English](#english)

## Visão geral

O projeto tem duas páginas:

- `index.html`: tela de login fictícia. Não há autenticação real; o formulário apenas valida o formato no navegador e leva à página do portfólio.
- `site.html`: portfólio com navbar fixa, seções de introdução, trajetória, habilidades, projetos, serviços e contato.

A versão publicada no GitHub Pages abre diretamente a tela de login: <https://wendelljca.github.io/portfolio-pessoal/>.

## Seções principais

- **Apresentação:** nome, área de atuação (front-end) e links.
- **Trajetória:** formação técnica, graduação em Ciência da Computação e estudos de front-end/UX.
- **Habilidades:** HTML e CSS, Bootstrap, JavaScript, Java (em estudo), Git e GitHub e responsividade.
- **Projetos:** cards linkando para os repositórios públicos e/ou versões publicadas no GitHub Pages:
  - [Cronômetro](https://wendelljca.github.io/cronometro/)
  - [Skilline — Single Page](https://wendelljca.github.io/skilline-single-page/)
  - [Design for Clothing](https://github.com/Wendelljca/design-for-clothing)
  - [Formulário de Cadastro](https://github.com/Wendelljca/formulario-cadastro)
- **Serviços:** o que o portfólio mostra na prática — desenvolvimento web com HTML/CSS, layouts responsivos, landing pages com Bootstrap, JavaScript e versionamento com Git/GitHub.
- **Contato:** e-mail e links sociais.

## Tecnologias

| Camada | Detalhes |
| --- | --- |
| Markup | HTML5 |
| Estilo | CSS3 + Bootstrap 5.3.8 via CDN (com SRI) |
| Ícones e fontes | Font Awesome 6.4 e Google Fonts Poppins |
| Hospedagem | GitHub Pages |

## Estrutura

```text
portfolio-pessoal/
├── index.html   # Tela de login / entrada
├── site.html    # Portfólio principal
├── style.css    # Estilos da tela de login
└── site.css     # Estilos do portfólio
```

> **Assets:** as páginas referenciam imagens nas pastas `img/` e `icon/`, que não estão incluídas neste repositório. Enquanto elas não são adicionadas,有些 imagens aparecem quebradas.

## Rodando localmente

Não exige build.

```bash
git clone https://github.com/Wendelljca/portfolio-pessoal.git
cd portfolio-pessoal
```

Abra `index.html` no navegador. Para ir direto ao portfólio, abra `site.html`.

## Observações

- O login é apenas uma demonstração de front-end: qualquer usuário com 4+ caracteres e senha com 7+ caracteres alfanuméricos é aceito.
- Alguns links de navegação, dropdown e redes sociais são decorativos (`href="#"`).
- Bootstrap, Font Awesome e Google Fonts são carregados por CDN, então é preciso ter internet para ver o visual completo.

---

## English

Personal front-end portfolio built with HTML, CSS and Bootstrap 5. It has a demo login entry screen and a main page with introduction, education, skills, projects, services and contact.

- Live version: <https://wendelljca.github.io/portfolio-pessoal/>
- `index.html`: demo login screen (no authentication).
- `site.html`: main portfolio page.
- Projects: [Cronômetro](https://wendelljca.github.io/cronometro/), [Skilline](https://wendelljca.github.io/skilline-single-page/), [Design for Clothing](https://github.com/Wendelljca/design-for-clothing) and [Formulário de Cadastro](https://github.com/Wendelljca/formulario-cadastro).

> **Assets:** the pages reference images in `img/` and `icon/` folders, which are not included in this repository. Some images will appear broken until those folders are restored.
