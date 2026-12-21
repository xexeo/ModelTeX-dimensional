<p align="center"><img src="logo.svg" alt="ModelTeX-dimensional logo" width="440"></p>

# ModelTeX-dimensional

**v0.1.0**

Dimensional models for data warehouses in LaTeX and TikZ, with the [ModelTeX](https://xexeo.github.io/ModelTeX/) OMG DD 1.1 core.

A single model generates Kimball stars, snowflakes, fact constellations, bus matrices, basic DFM views, and BEAM* enhanced stars, story tables, event matrices, hierarchy charts, and timelines. A workshop detail can declare the dimensional relationship used in the schema and matrices.

The examples adapt the customer-order and joint-account cases in Geraldo Xexéo's *Data Warehouse*. The [manual](docs/manual.pdf), [English site](https://xexeo.github.io/ModelTeX-dimensional/), and [Brazilian Portuguese site](https://xexeo.github.io/ModelTeX-dimensional/pt/) show the compiled views. The BEAM* codes and story themes follow the [authors' reference card](https://modelstorming.com/s/BEAM_Reference_Card.pdf), with localized codes retained as written.

## Build and verify

Install `modeltex-base` v0.6.5 or newer. Extract the package and run the tests from this directory.

~~~sh
pdflatex -halt-on-error modeltex-dimensional.ins
pdflatex -halt-on-error modeltex-dimensional-tests.tex
lualatex -halt-on-error modeltex-dimensional-tests.tex
~~~

Compile `modeltex-dimensional.dtx` twice to build the manual. The extracted `dimensional-kimball.tex`, `dimensional-beam.tex`, and `dimensional-gallery.tex` use the same model files. Both test engines check the projections, invalid references, cycles, malformed example rows, and state isolation.

Geraldo Xexéo · COPPE/UFRJ · LPPL 1.3c
