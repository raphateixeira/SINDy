# SINDy

Identificação esparsa de dinâmicas não lineares (SINDy): formulação, STLSQ e prática.

🔗 Site: <https://raphateixeira.github.io/SINDy/>

| Pasta | Conteúdo |
|---|---|
| `Notas/` | Nota de referência e apresentações (Quarto/revealjs, exemplos em Python executados a cada render) |
| `imgs/` | Brasão e diagramas TikZ |

Faz parte da linha de **controle baseado em dados**: [DeePC](https://raphateixeira.github.io/DeePC/) ·
[Koopman](https://raphateixeira.github.io/Koopman/) · [DMD e EDMD](https://raphateixeira.github.io/DMD-EDMD/) ·
[SINDy](https://raphateixeira.github.io/SINDy/) · [Aprendizagem por Reforço](https://raphateixeira.github.io/RL/) ·
[panorama](https://raphateixeira.github.io/Notas/fundamentos/controle-baseado-dados/).
Até 2026-12-08 este material ficava em `Notas/controle-dados/`.

## Renderização

```bash
sh ~/GitRTx/.github/scripts/atualizar-tema.sh   # baixa o tema TemaRTx.scss
quarto preview
```

Requer Quarto, TinyTeX (TikZ), R com `knitr`, `magick` e `reticulate`, e Python 3 com `numpy`, `scipy` e `matplotlib`.
