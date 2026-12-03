# Exploratory Rasch DIF with bartisan

Rendered vignette: <https://lukezed.github.io/bartisan_dif/>

This showcase repository accompanies an exploratory psychometric study using varying-coefficient Bayesian Additive Regression Trees (`bartisan`) to detect differential item functioning (DIF) in explanatory Rasch models. Parametric models require the analyst to specify item-by-group interactions or sharp indicator variables in advance, whereas varying-coefficient BART with crossed random intercepts screens item features and respondent covariates automatically. The live page presents a self-contained `lme4::VerbAgg` walkthrough comparing `bartisan` against a baseline random-slope `brms` model and Bürkner's (2021) `brms` specifications.

## Repository layout

- `docs/index.html`: Self-contained HTML render published via GitHub Pages.
- `vignette/vignette-rasch-dif.qmd`: Quarto source document for the `VerbAgg` walkthrough.
- `paper/`: Reserved for the manuscript source and bibliography.
- `script/`: Reserved for simulation and empirical analysis scripts.
- `figure_script/`: Reserved for publication figure scripts.

Analysis scripts and manuscript files will be added in these reserved directories as the full study and manuscript are finalised.
