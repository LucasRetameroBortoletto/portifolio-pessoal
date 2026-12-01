# Portfólio Pessoal — Lucas Retamero Bortoletto

Projeto Integrador Final da Unidade Curricular **LIMA – Linguagem de Marcação**, do curso técnico em **Desenvolvimento de Sistemas**.

## Link para acesso: 

https://lucasretamerobortoletto.github.io/portifolio-pessoal/

## 1. Identificação

| | |
|---|---|
| **Estudante** | Lucas Retamero Bortoletto |
| **Curso** | Desenvolvimento de Sistemas |
| **Unidade Curricular** | LIMA – Linguagem de Marcação |
| **Projeto** | Criação de um Portfólio Pessoal Web |

## 2. Objetivo e público

O portfólio é a minha apresentação digital como desenvolvedor: reúne os projetos que já fiz, as tecnologias que uso, alguns interesses pessoais e as formas de contato.

O público que quero alcançar são **recrutadores e empresas** (para vagas de estágio e emprego), **professores** e **colegas da área**.

## 3. Tecnologias utilizadas

- **HTML5**, com estrutura semântica (`header`, `nav`, `main`, `section`, `article`, `footer`)
- **CSS3**, para toda a parte visual, os efeitos e a responsividade
- **JavaScript**, apenas no botão de impressão (`window.print()`)

## 4. Estrutura de arquivos

```
portifolio-pessoal/
├── index.html
├── css/
│   └── style.css
├── images/      → prints dos projetos
└── fonts/       → fonte Architects Daughter
```

## 5. Recursos aplicados e onde foram utilizados

| Recurso | Onde foi usado |
|---|---|
| **Seletores de elemento** | `body`, `h2`, `header`, `footer` |
| **Classes** | `.card`, `.cards`, `.sobre-texto`, `.grupos`, `.contato-links` |
| **IDs** | `#hero`, `#logo`, `#imprimir`, `#contato` |
| **Seletores agrupados** | `h1, h2, h3` (fonte dos títulos) e `.card li, #habilidades li, #interesses li` (etiquetas reaproveitadas) |
| **Seletores avançados** | Descendente (`nav ul li a`), pseudo-classes (`:hover`, `:nth-child(odd)` e `:nth-child(even)`), pseudo-elemento (`::after`) e irmão adjacente (`.grupo + .grupo`) |
| **Cores (hex, RGB, RGBA)** | Paleta em variáveis no `:root`: `--papel` e `--amarelo` em hexadecimal, `--azul` e `--grafite-claro` em `rgb()`, `--grade` em `rgba()` |
| **currentColor** | Borda do botão "Ver Projetos", que acompanha a cor do texto |
| **Gradientes** | 1) Hero: grade quadriculada + esmaecimento; 2) botão "Ver Projetos": amarelo claro para amarelo; 3) rodapé: grafite claro para grafite |
| **Múltiplos backgrounds** | Hero: três `linear-gradient` no mesmo `background-image` (linhas verticais, linhas horizontais e esmaecimento) |
| **CSS Columns** | Seção "Sobre": `column-count: 2`, `column-gap: 48px` e `column-rule` tracejada |
| **Transformações 2D** | `translate`: botões e logo sobem no hover; `rotate`: cards de projetos levemente inclinados; `scale`: cards crescem no hover; `scaleX`: sublinhado do menu |
| **Transition** | Botões (com curva `cubic-bezier` que faz o botão "quicar" ao tirar o mouse), sublinhado do menu e cards de projetos, habilidades e interesses |
| **Animation** | `@keyframes desenhar`: linha amarela que se desenha embaixo do nome no hero |
| **Border Image** | Botão "Imprimir": borda listrada amarela e grafite com `repeating-linear-gradient` |
| **Font Face** | `@font-face` com a fonte **Architects Daughter**, salva na pasta `fonts/` e usada nos títulos |
| **Paged Media** | `@page` com folha A4 e margem de 2 cm; `@media print` esconde menu, botões e animação e deixa fundo branco com texto preto |
| **Responsividade** | Grids com `repeat(auto-fit, minmax(...))` e `@media (max-width: 700px)`, que reorganiza o menu e deixa o "Sobre" em uma coluna |

## 6. Links

**Perfis**
- GitHub: https://github.com/LucasRetameroBortoletto
- LinkedIn: [colocar o link do perfil]

**Projetos apresentados**
- Lapisari — Loja de Lapiseiras: https://github.com/LucasRetameroBortoletto/lapisari-
- API REST de Sensores: https://github.com/LucasRetameroBortoletto/API-REST-
  - Versão online: https://api-rest-hsv8.onrender.com/api/dados
- Algoritmo Genético — Problema da Mochila: https://github.com/LucasRetameroBortoletto/Algoritimo-genetico-mochila
- Sistema de Gestão de Alunos: https://github.com/LucasRetameroBortoletto/Sistema-gestao-alunos-php

## 7. Justificativa das escolhas visuais

O tema escolhido foi **caderno técnico**, porque tem a ver comigo: um dos meus projetos é a Lapisari, uma loja de lapiseiras, e o visual de papel e grafite conecta o portfólio a esse interesse.

- **Papel quadriculado no hero:** remete a folha de desenho técnico e dá identidade logo na primeira tela.
- **Paleta:** fundo cor de papel, texto grafite e azul suave na grade. O **amarelo** lembra o lápis clássico e é usado só nos elementos de destaque (botões, etiquetas, sublinhado), para o visitante associar a cor ao que é clicável ou importante. Ele nunca é usado como cor de texto, para manter o contraste.
- **Fonte Architects Daughter nos títulos:** lembra letra de desenho técnico feita à mão. No texto corrido usei uma fonte do sistema, que é mais fácil de ler.
- **Cards levemente tortos:** parecem papéis colados na mesa. No hover eles se endireitam e crescem, como se o visitante pegasse o papel para ler.
- **Versão impressa:** fundo branco e texto preto, sem menu, botões e animações, para economizar tinta e facilitar a leitura.

## 8. Como executar

Basta abrir o arquivo `index.html` no navegador. Também funciona com a extensão **Live Server** do VS Code. Ou via link de acesso (inicio do readme) 
