# Westlake Beamer Starter

Copy this starter directory into a new deck folder, then copy the bundled theme files:

```bash
cp -R /path/to/westlake-paper-slides/theme ./theme
cp /path/to/westlake-paper-slides/theme/beamerthemewestlake.sty ./
latexmk -xelatex main.tex
```

The starter is configured for CJK text via XeLaTeX and uses the bundled Westlake media assets.
