# Exploring the Euler Characteristics of Dessins d'Enfants

This repository contains the [report](report/report.pdf), [code and data](code/) and [TikZ figures](report/figures/) for my [2022–23 AMSI Vacation Research Scholarship](https://srs.amsi.org.au/student-profile/paawan-jethva/).

## Report

Paawan Jethva, University of Adelaide, 28 February 2023\
Supervised by Finnur Lárusson and Daniel Stevenson

The report defines the Euler characteristic of a dessin combinatorially, studies how it changes under morphisms and gives counts by genus for dessins with up to seven edges.

## Figures

The [TikZ drawings](report/figures/) include examples of dessins grouped by Euler characteristic and illustrations of faces, cyclic orderings and morphisms. Each `.tex` file builds a separate PDF with pdfLaTeX, TikZ and the `standalone` class. Run pdfLaTeX from the directory containing the drawing. For example, from the repository root, run

```sh
cd report/figures
pdflatex "dessin examples.tex"
```

Keep the directory structure intact so that the drawings can load the shared styles. For a `.tikz` file, compile the `.tex` file of the same name.

## Code and data

The [Python scripts](code/) generate dessins and test for isomorphisms. Run them from the `code/` directory. The [main datasets](code/data/) cover one to six edges. The [earlier datasets](code/data_old/) include the seven-edge file. To run `dessinStats.py`, first copy `data_old/dessins_order(7).json` into `data/`.

The [generated TikZ fragments](code/tikz/) are archived examples of the Python output. Some require editing before they will compile. For ready-to-use drawings, see [the figures](report/figures/).

Contributors to the code include Paawan Jethva and Lachlan Schilling.
