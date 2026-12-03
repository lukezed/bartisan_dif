# Exploratory Rasch DIF and DBF with bartisan

Rendered vignette: <https://lukezed.github.io/bartisan_dif/>

This showcase repository accompanies an exploratory psychometric study using varying-coefficient Bayesian Additive Regression Trees (`bartisan`) to detect differential item functioning (DIF) and differential bundle functioning (DBF) in explanatory Rasch models. Parametric models recover bundle bias well when item interactions are specified in advance, whereas varying-coefficient BART with crossed random intercepts screens item features and respondent covariates without pre-specifying interaction terms. The live page presents a self-contained `lme4::VerbAgg` walkthrough comparing `bartisan` with `brms` and `glmer`.

## Repository layout

- `docs/index.html`: Self-contained HTML render published via GitHub Pages.
- `vignette/vignette-rasch-dif.qmd`: Quarto source document for the `VerbAgg` walkthrough.
- `paper/`: Reserved for the manuscript source and bibliography.
- `script/`: Reserved for simulation and empirical analysis scripts.
- `figure_script/`: Reserved for publication figure scripts.

Analysis scripts and manuscript files will be added in these reserved directories as the full study and manuscript are finalised.
