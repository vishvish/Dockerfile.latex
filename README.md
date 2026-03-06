# LaTeX Docker Environment

Docker image with **pdflatex**, **xelatex**, and access to local macOS fonts (e.g. Myriad Pro).

## Build

```bash
docker build -f Dockerfile.latex -t pricing-latex .
```

## Run

```bash
docker run -d --name latex-dev \
  -v "$PWD":/workspace \
  -v ~/Library/Fonts:/fonts/user:ro \
  pricing-latex sleep infinity
```

On first run, rebuild the font cache so XeTeX can find your Mac fonts:

```bash
docker exec latex-dev fc-cache -fv /fonts/user
```

## Compile a document

```bash
# XeLaTeX (use system fonts via fontspec)
docker exec latex-dev bash -c "cd /workspace && xelatex comments-pricing-report.tex"

# pdflatex (TeX Live bundled fonts only)
docker exec latex-dev bash -c "cd /workspace && pdflatex comments-pricing-report.tex"
```

## Using macOS fonts with XeLaTeX

Add `fontspec` to your `.tex` preamble:

```latex
\usepackage{fontspec}
\setmainfont{Myriad Pro}
```

This requires compiling with `xelatex`, not `pdflatex`.

## List available fonts

```bash
docker exec latex-dev fc-list | grep -i "myriad"
```

## Stop / remove

```bash
docker stop latex-dev && docker rm latex-dev
```

## What's included

| Component | Purpose |
|-----------|---------|
| texlive-base, texlive-latex-base/recommended/extra | pdflatex + common packages |
| texlive-xetex | XeLaTeX engine with fontspec support |
| texlive-fonts-recommended/extra | Latin Modern, TeX Gyre, etc. |
| fontconfig | Font discovery for mounted macOS fonts |
| Python 3.11 + Jupyter | Notebook & script support (`_gen_report.py`) |
