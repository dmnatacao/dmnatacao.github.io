# DM Natação — site da equipe

Site da equipe de natação DM, de Palmas (TO).

## O que tem

- Home, Quem somos, Atletas (com perfil de cada atleta), Resultados (competições, prova a prova, medalhas e recordes), Aulas e contato e Privacidade.
- Tema claro e escuro.

## Como é feito

- Página única (`index.html`) em HTML, CSS e JavaScript puro, sem etapa de build.
- Imagens em `img/` (WebP) e fonte Jost em `fonts/`, servidas pelo próprio site.
- Bibliotecas de fora, com conferência de integridade (SRI): GSAP e ScrollTrigger (animações) e Chart.js (gráficos do perfil).
- Contador de visitas GoatCounter em `js/count.js`: sem cookies e sem nome de atleta.
- Publicado pelo GitHub Pages a partir da branch `main`.

## Dados

Os resultados ficam em `window.__DATA__`, dentro do `index.html`. A base completa é uma planilha interna, fora deste repositório; ao atualizar, os dados do site são trocados à mão.

## Privacidade

A equipe tem atletas menores de idade. O site não mostra nem guarda no código a idade ou o ano de nascimento de menores de 18 anos. Menores de 12 aparecem só com o nome e a inicial do sobrenome. O site não tem fotos de menores.
