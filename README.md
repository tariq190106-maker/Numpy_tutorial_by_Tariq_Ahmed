# NumPy Tutorial by Tariq Ahmed

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![NumPy](https://img.shields.io/badge/NumPy-Tutorial-013243?logo=numpy)
![License](https://img.shields.io/badge/License-MIT-green)

[![Architecture diagram](https://gitdiagram.com/diagram-badge.svg)](https://gitdiagram.com/tariq190106-maker/numpy_tutorial_by_tariq_ahmed?utm_source=readme&utm_medium=badge)
[![Ask DeepWiki](https://img.shields.io/badge/DeepWiki-Explore%20Documentation-blue?logo=readthedocs)](https://deepwiki.com/tariq190106-maker/Numpy_tutorial_by_Tariq_Ahmed)
> A practical, example-driven guide to NumPy, from your first array to rotational physics.

## About

A hands-on NumPy tutorial in a single Jupyter notebook, with short explanations, diagrams and runnable examples.

## Explore the repository

| Resource | Description |
|---|---|
| [GitHub Repository](https://github.com/tariq190106-maker/Numpy_tutorial_by_Tariq_Ahmed) | Notebook, license and project files |
| [GitDiagram](https://gitdiagram.com/tariq190106-maker/numpy_tutorial_by_tariq_ahmed) | Visual map of the repository |
| [DeepWiki](https://deepwiki.com/tariq190106-maker/Numpy_tutorial_by_Tariq_Ahmed) | AI-generated documentation and overview |

## Repository structure

```text
Numpy_tutorial_by_Tariq_Ahmed/
├── Numpy_Tutorial_by_Tariq_Ahmed (1).ipynb
├── README.md
├── LICENSE
└── .gitignore
```

## Learning objectives

- Create and inspect NumPy arrays of any dimension.
- Select, filter and reshape data.
- Replace Python loops with vectorized operations.
- Handle missing and infinite values.
- Apply matrix operations to physics problems.

## Topics covered

| Section | What you'll learn |
|---|---|
| Array creation | `np.array`, `np.zeros`, `np.ones`, `np.full`, `np.arange`, `np.eye` |
| Dimensions and attributes | 1D, 2D and N-D arrays, `ndim`, `shape`, `size`, `dtype`, `astype` |
| Maths and statistics | Element-wise operations, `mean`, `average`, `median`, `std`, `var`, `sum`, `prod` |
| Selecting data | Indexing, slicing, fancy indexing, boolean masking, row operations |
| Reshaping and manipulation | `reshape`, `ravel`, `flatten`, transpose, stacking, `insert`, `delete`, `split` |
| Broadcasting and vectorization | Loops compared with vectorized code |
| Applications | Rotation matrices, moment of inertia, angular momentum |
| Missing and infinite values | `np.isnan`, `np.isinf`, `np.nan_to_num`, a NaN interview question |

## Getting started

**Requirements:** Python 3, NumPy, Jupyter, and Dask (used in one `np.full(..., like=...)` demonstration).

```bash
git clone https://github.com/tariq190106-maker/Numpy_tutorial_by_Tariq_Ahmed.git
cd Numpy_tutorial_by_Tariq_Ahmed
pip install numpy "dask[array]" notebook
jupyter notebook "Numpy_Tutorial_by_Tariq_Ahmed (1).ipynb"
```

Run the cells from top to bottom, since later cells reuse earlier variables.

## Who it's for

Students and beginners who know basic Python and want to learn NumPy for data science or scientific computing.

## Author

**Tariq Ahmed** ([@tariq190106-maker](https://github.com/tariq190106-maker))

## License

Released under the [MIT License](LICENSE).

---

*Learning • Building • Documenting*
