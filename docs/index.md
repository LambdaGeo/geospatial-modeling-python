# Geospatial Modeling with Python

**Sergio Souza Costa** — LambdaGEO, UFMA

---

<div class="admonition warning">
<p class="admonition-title">Work in progress</p>
<p>This book is an active draft, not a finished text. Some material was assembled from existing course
notes and translated into English with the assistance of AI tools; many chapters are still incomplete
and will be revised with real-data examples as the underlying datasets and packages are finalized.
The book is expected to reach a complete first edition by <strong>December 2027</strong>, as part of an
ongoing research project on the <a href="https://github.com/DisSModel/dissmodel">DisSModel</a> framework.
Feedback and corrections are welcome via the
<a href="https://github.com/lambdageo/geospatial-modeling-python">book repository</a>.</p>
</div>

---

This book comes in two volumes, sharing one site and one numbering.

## Volume I — Foundations (Ch 1–20)

A self-contained geographic data science and scientific Python course —
**no DisSModel required**. Python fundamentals, Pandas, data cleaning,
vector and raster geospatial analysis, spatial statistics, and the
simulation paradigms (cellular automata, discrete-event simulation)
built by hand before any framework enters the picture. If your interest
is geospatial Python on its own, this volume is the whole book you need.

- **Part I** — Scientific Python for Researchers
  Core tools and practices: Python fundamentals, Pandas, data cleaning, EDA,
  and software engineering for reproducible science.

- **Part II** — Geographic Data Science
  A dual-substrate approach covering both vector and raster data models,
  multidimensional arrays, spatial relationships, and raster-vector integration.

- **Part III** — Foundations of Spatial Simulation
  Cellular automata, discrete-event simulation with salabim, NumPy
  vectorization, and the performance problem that motivates DisSModel.

## Volume II — The DisSModel Ecosystem (Ch 21–35)

Picks up exactly where Volume I leaves off and hands its concepts to
[DisSModel](https://github.com/DisSModel/dissmodel), the Python-native
spatial modeling framework this book's own research group develops —
installation, every simulation paradigm as a framework, domain case
studies, data preparation, reproducibility and verification against
TerraME/LuccME, a complete experiment, and a TerraME/LuccME migration guide. (The
`dissmodel` package's own API reference lives with the code, at
[dissmodel.github.io/dissmodel](https://dissmodel.github.io/dissmodel/);
this volume is the narrative path to it, not a substitute.)

- **Part IV** — DisSModel: Core and Paradigms
  Installing and building models with DisSModel, then each simulation
  paradigm in turn — system dynamics, cellular automata, agent-based modeling.

- **Part V** — Domain Modeling: Land Use & Coastal Systems
  DisSLUCC's land-use change models and a full coastal dynamics case study.

- **Part VI** — Data, Reproducibility & Verification
  Spatial data cubes with DisSCube, experiment provenance, verification
  against TerraME and LuccME, and the Open LUCC workflow as a complete case.

- **Part VII** — Scaling, Migration & Reference
  Ensemble scenarios, running models on the DisSModel Platform (optional),
  migrating an existing TerraME/LuccME model, and how to contribute to the
  ecosystem.

---

## Part I — Scientific Python for Researchers

*Chapters 1–5 are fully independent of DisSModel and can be read standalone.*

| Ch | Title | Notebook |
|----|-------|----------|
| 1 | The Scientific Python Ecosystem | `part1/ch01_ecosystem.ipynb` |
| 2 | The Geospatial Python Toolbox | `part1/ch02_toolbox.ipynb` |
| 3 | Tabular Data with Pandas | `part1/ch03_pandas.ipynb` |
| 4 | Data Cleaning and Exploratory Analysis | `part1/ch04_cleaning_eda.ipynb` |
| 5 | Software Engineering for Scientific Python | `part1/ch05_software_eng.ipynb` |

---

## Part II — Geographic Data Science

*A dual-substrate treatment of spatial data: vector and raster as complementary
models. Chapters 6–16 are fully independent of DisSModel.*

| Ch | Title | Substrate | Notebook |
|----|-------|-----------|----------|
| 6 | Introduction to Spatial Data | Both | `part2/ch06_spatial_intro.ipynb` |
| 7 | Vector Data with GeoPandas | Vector | `part2/ch07_vector.ipynb` |
| 8 | Raster Data with NumPy and rasterio | Raster | `part2/ch08_raster.ipynb` |
| 9 | Multidimensional Arrays with Xarray | Raster | `part2/ch09_xarray.ipynb` |
| 10 | Spatial Relationships and Weights | Both | `part2/ch10_weights.ipynb` |
| 11 | Point Pattern Analysis | Vector | `part2/ch11_pointpatterns.ipynb` |
| 12 | Exploratory Spatial Data Analysis | Both | `part2/ch12_esda.ipynb` |
| 13 | Spatial Regression | Vector | `part2/ch13_regression.ipynb` |
| 14 | Clustering and Regionalization | Vector | `part2/ch14_clustering.ipynb` |
| 15 | Visualizing Spatial Data | Both | `part2/ch15_visualization.ipynb` |
| 16 | Raster-Vector Integration Patterns | Both | `part2/ch16_integration.ipynb` |

---

## Part III — Foundations of Spatial Simulation

*Simulation paradigms built by hand, before DisSModel is introduced. All four
chapters are readable without any DisSModel knowledge.*

| Ch | Title | Notebook |
|----|-------|----------|
| 17 | Tools for Spatial Simulation | `part3/ch17_paradigms.ipynb` |
| 18 | Cellular Automata from Scratch | `part3/ch18_ca.ipynb` |
| 19 | Discrete-Event Simulation with salabim | `part3/ch19_des.ipynb` |
| 20 | The Performance Problem — and the Solution | `part3/ch20_performance.ipynb` |

---

## Part IV — DisSModel: Core and Paradigms

*Where the framework itself takes over — installation, architecture, and each
simulation paradigm from Part III revisited with DisSModel doing the
bookkeeping.*

| Ch | Title | Notebook |
|----|-------|----------|
| 21 | Introducing DisSModel | `part4/ch21_dissmodel.ipynb` |
| 22 | Building Models with DisSModel | `part4/ch22_building.ipynb` |
| 23 | System Dynamics with DisSModel | `part4/ch23_sysdyn.ipynb` |
| 24 | Cellular Automata with DisSModel | `part4/ch24_ca_dissmodel.ipynb` |
| 25 | Agent-Based Modeling with DisSModel | `part4/ch25_abm.ipynb` |

---

## Part V — Domain Modeling: Land Use & Coastal Systems

| Ch | Title | Notebook |
|----|-------|----------|
| 26 | Land Use and Cover Change Modeling | `part5/ch26_lucc.ipynb` |
| 26b | Validating a Land Change Model Against Observations | `part5/ch26b_validation.ipynb` |
| 27 | Case Study — Coastal Dynamics | `part5/ch27_coastal.ipynb` |

---

## Part VI — Data, Reproducibility & Verification

| Ch | Title | Notebook |
|----|-------|----------|
| 28 | Spatial Data Cubes | `part6/ch28_disscube.ipynb` |
| 29 | Reproducibility and Experiment Provenance | `part6/ch29_provenance.ipynb` |
| 30 | Verifying Against a Reference Implementation | `part6/ch30_verification.ipynb` |
| 31 | Case Study — The Open LUCC Workflow | `part6/ch31_open_lucc.ipynb` |

---

## Part VII — Scaling, Migration & Reference

| Ch | Title | Notebook |
|----|-------|----------|
| 32 | Ensemble Scenarios and Sensitivity Analysis | `part7/ch32_ensemble.ipynb` |
| 33 | Running Models with the DisSModel Platform *(optional)* | `part7/ch33_platform.ipynb` |
| 34 | Migrating from TerraME/LuccME to DisSModel | `part7/ch34_migration.ipynb` |
| 35 | Architecture and Contributing | `part7/ch35_architecture.ipynb` |

---

## How to Use This Book

Each chapter is a Jupyter notebook. You can read it as a book or run it
interactively. Code cells are self-contained within each chapter.

Parts I and II require no knowledge of DisSModel and are suitable for readers
interested in geographic data science alone. Part III introduces simulation
concepts independently before Part IV hands the same problems to the
framework. Parts V through VII assume familiarity with DisSModel's core API
from Part IV.

## Installation

The book needs **Python 3.11 or newer** (the minimum of DisSCube and DisSLUCC).
Everything the chapters import, at the versions they were checked against,
is listed in the book's `requirements.txt`:

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

Volume I needs none of the DisSModel packages; its chapters run with the
scientific Python stack alone (`geopandas`, `rasterio`, `xarray`, `libpysal`,
`salabim` and friends).

Volume II uses the DisSModel ecosystem. Three packages are on PyPI:

```bash
pip install dissmodel==0.7.0 disscube==0.6.1 disslucc==0.6.0
```

The packages of Part IV are installed from their GitHub releases: the model collections `dissmodel-ca` and `dissmodel-sysdyn`, and the agent extension `dissmodel-abm`:

```bash
pip install "git+https://github.com/DisSModel/dissmodel-ca.git@v0.2.0"
pip install "git+https://github.com/DisSModel/dissmodel-sysdyn.git@v0.2.0"
pip install "git+https://github.com/DisSModel/dissmodel-abm.git@v0.2.0"
```

To check your environment against the book, `python scripts/run_notebooks.py`
executes every chapter and lists the cells that fail. A few chapters read live
services (Natural Earth, IBGE, INPE) and need network access.

### Package versions

| Package | Version | Where | DOI |
|---|---|---|---|
| `dissmodel` | 0.7.0 | PyPI | [10.5281/zenodo.24639023](https://doi.org/10.5281/zenodo.24639023) |
| `disscube` | 0.6.1 | PyPI | [10.5281/zenodo.24638843](https://doi.org/10.5281/zenodo.24638843) |
| `disslucc` | 0.6.0 | PyPI | [10.5281/zenodo.24889365](https://doi.org/10.5281/zenodo.24889365) |
| `dissmodel-ca` | 0.2.0 | GitHub | [10.5281/zenodo.23593069](https://doi.org/10.5281/zenodo.23593069) |
| `dissmodel-sysdyn` | 0.2.0 | GitHub | [10.5281/zenodo.23592996](https://doi.org/10.5281/zenodo.23592996) |
| `dissmodel-abm` | 0.2.0 | GitHub | [10.5281/zenodo.23593099](https://doi.org/10.5281/zenodo.23593099) |
| `brmangue-dissmodel` | 0.5.0 | GitHub | [10.5281/zenodo.23240385](https://doi.org/10.5281/zenodo.23240385) |

### Reference data and evidence

The chapters that compare DisSModel with TerraME and LuccME, or that run a case from data, read these releases:

| Repository | Version | Used in | DOI |
|---|---|---|---|
| `terrame-goldens` | 0.1.0 | Chapters 23–25 | [10.5281/zenodo.23592970](https://doi.org/10.5281/zenodo.23592970) |
| `luccme-goldens` | 1.1.0 | Chapters 26, 30 | [10.5281/zenodo.23161342](https://doi.org/10.5281/zenodo.23161342) |
| `terrame-docker` | 0.4.2 | Chapter 30 | [10.5281/zenodo.23160784](https://doi.org/10.5281/zenodo.23160784) |
| `disscube-benchmark` | 1.1.0 | Chapter 30 | [10.5281/zenodo.23366475](https://doi.org/10.5281/zenodo.23366475) |
| `disslucc-benchmark` | 0.3.0 | Chapters 26, 30 | [10.5281/zenodo.24890370](https://doi.org/10.5281/zenodo.24890370) |
| `disscube-grids` | 1.1.0 | Chapter 28 | [10.5281/zenodo.23502247](https://doi.org/10.5281/zenodo.23502247) |
| `open-lucc-workflow` | 1.1.0 | Chapter 31 (the recorded run) | [10.5281/zenodo.23415814](https://doi.org/10.5281/zenodo.23415814) |
| `open-lucc-workflow` | 1.2.0 | Chapters 5, 29, 31 (container, archived inputs) | [10.5281/zenodo.25329965](https://doi.org/10.5281/zenodo.25329965) |

---

## Source Code

All notebooks and supporting code are available at:

- Book repository: [github.com/lambdageo/geospatial-modeling-python](https://github.com/lambdageo/geospatial-modeling-python)
- DisSModel framework and API reference: [github.com/DisSModel/dissmodel](https://github.com/DisSModel/dissmodel)

---

## Citation

If you use this material in your research or teaching, please cite:

```
Costa, S. S. (2026). Geospatial Modeling with Python (draft).
LambdaGEO Research Group, Federal University of Maranhão (UFMA).
https://lambdageo.github.io/geospatial-modeling-python
```

To cite the DisSModel framework itself, cite its paper:

```
Costa, S. S., Santos Jr., N. de J., Sousa, F. M., & Bezerra, D. da S. (2026).
DisSModel: A Python Framework for Spatially Explicit Dynamic Modeling.
Journal of Open Source Software, 11(128), 10827.
https://doi.org/10.21105/joss.10827
```

---

*LambdaGEO Research Group · Federal University of Maranhão (UFMA)*
[lambdageo.github.io](https://lambdageo.github.io)
