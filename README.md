# Restrictiveness and Skill Composition

**MSc Economics thesis — International Finance and Trade, University of Amsterdam (July 2026)**  
Toprak Yetimoglu

How does labor-migration policy relate to the skill composition of long-term employment-related immigration in European destinations?

[Read the portfolio PDF](Thesis-Portfolio.pdf)

## Research overview

The thesis combines Eurostat first-residence-permit statistics with the DEMIG-QuantMig Migration Policy Database to study 30 European destinations over 2008–2019. It compares aggregate models with a weighted bilateral fixed-effects specification and tests robustness to alternative samples, trends and permit-count models.

The preferred bilateral model associates a one-unit increase in lagged cumulative net restrictiveness with a 0.65-percentage-point higher high-skilled permit share. The association is not statistically significant when the United Kingdom is included or destination-specific linear trends are added. These findings are conditional associations, not causal estimates.

## Project contents

- `Thesis-Portfolio.pdf`: a sanitized, readable PDF of the V23 Word edition.
- `main.tex`: the latest saved Overleaf LaTeX source, with the personal identifiers removed from the title page.
- `figures/`: high-resolution graphs and the University of Amsterdam logo.
- `latexmkrc`: XeLaTeX build configuration.

The LaTeX source includes minor edits made after the V23 Word edition. The original editable Word source and revision history are retained separately rather than published here.

## Compile

Open the source in Overleaf with XeLaTeX or run:

```bash
latexmk -xelatex main.tex
```

The tables are native LaTeX; the graphs are supplied as image files.
