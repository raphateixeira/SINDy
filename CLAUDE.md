# CLAUDE.md — SINDy

## Contexto
Repositório público (`raphateixeira/SINDy`, site <https://raphateixeira.github.io/SINDy/>) de material didático e de
pesquisa sobre **SINDy**, parte da linha de controle baseado em dados (repositórios irmãos: `DeePC`, `Koopman`,
`DMD-EDMD`, `SINDy`, `RL`; índice dos métodos na seção `#controle-dados` do `index.qmd` do Notas; o panorama CBD01/CBD02 foi apagado em 2026-12-09). Criado em 2026-12-08 a partir de
`controle-dados/SINDy/` do repositório `Notas`, com o histórico de commits.

## Organização
- `Notas/`: a **Nota** (artigo de referência, HTML) e as **apresentações** (revealjs). Caminhos relativos à raiz:
  `../TemaRTx.scss`, `../imgs/`, `../_encerramento.qmd`, `../_mathjax.html`.
- `Codigos/`: scripts MATLAB/Python de apoio. `imgs/tikz/`: diagramas TikZ. `Referencias.bib` + `abnt.csl`.
- `Referencias/`: PDFs de terceiros, **só locais** (`.gitignore`).
- `_freeze/` versionado (o CI usa os resultados congelados); `_environment.local` (não versionado) fixa o
  Python do reticulate.


## Padrão de qualidade para slides (Quarto RevealJS)
Os decks antigos (vindos do controle-dados) estão rasos demais — cobrem só
definições superficiais sem desenvolver a matemática nem exemplos numéricos
reais. TODO NOVO deck deve seguir esta estrutura mínima (ver seção abaixo)
e este nível de profundidade, não um resumo de tópicos.

## Estrutura obrigatória de cada deck (~10-15 slides)
1. Motivação (1-2 slides) — problema concreto que motiva o bloco
2. Formalismo (3-4 slides) — matemática desenvolvida passo a passo, não só
   enunciada. Usar $$ para equações centrais, com derivação visível quando
   fizer sentido.
3. Algoritmo (3-5 slides) — pseudocódigo OU fluxo visual (mermaid/tikz),
   nunca apenas texto corrido
4. Exemplo numérico (2-3 slides) — código real (Python/MATLAB) + resultado
   visual (gráfico), preferencialmente rodável, não só ilustrativo
5. Ponte para o próximo bloco (1 slide)

## Convenções técnicas
- Template dos decks: o mesmo de Notas/leituras/brunton-kutz-data-driven.
  Cabeçalho revealjs com `center: true`, sem `self-contained`/`footer`, logo
  da capa em `data-background-position: "top 45px center"`, `lang: pt-BR`;
  terminar com `{{< include ../_encerramento.qmd >}}`. Usar `{.small-slide}`
  em slides densos e `{.nostretch}` em slides com figura (senão o `r-stretch`
  do revealjs encolhe a figura até sumir). Separar código longo (> ~12 linhas)
  e o gráfico resultante em slides diferentes. Incluir
  `include-in-header: ../_mathjax.html` (fonte web TeX do MathJax; sem isso
  `\underbrace` sai quebrado e `\mathcal` vira □ com as fontes STIX do macOS).
- Tema: TemaRTx.scss (cores UFPA: azul #002C6F, vinho #96263a, dourado #FFD700)
- Diagramas: mermaid nativo ou TikZ via knitr (arquivos standalone em `imgs/tikz/`)
- Bibliografia: Referencias.bib (Zotero/Better BibTeX), citar com @key
