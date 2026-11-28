# Experiments in Numerical Linear Algebra

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![NumPy / SciPy](https://img.shields.io/badge/Stack-NumPy%20%7C%20SciPy%20%7C%20Matplotlib-013243)
![Institution](https://img.shields.io/badge/Course-University%20of%20Edinburgh%20MATH10098-navy)

From-scratch Python implementations, complexity benchmarks, and numerical stability analyses developed during my exchange semester at the **University of Edinburgh (`MATH10098: Numerical Linear Algebra`, Fall 2025)**.

---

## Notebooks & Algorithms Implemented

| Notebook | Core Topics & Implementations |
| :--- | :--- |
| [`NLA_W3_solutions.ipynb`](NLA_W3_solutions.ipynb) | Gaussian elimination with partial/full pivoting (**GEPP**), forward/back substitution, and empirical $O(n^3)$ scaling & residual benchmarks against `np.linalg.solve` ($n \le 1600$) |
| [`NLA_W5_solutions.ipynb`](NLA_W5_solutions.ipynb) | Conditioning, numerical stability, and direct factorization experiments |
| [`NLA_W7_solutions.ipynb`](NLA_W7_solutions.ipynb) | **Jacobi, Gauss-Seidel, and SOR** iterative solvers on sparse tridiagonal systems; spectral-radius convergence bounds and empirical optimization of relaxation factor $\omega$ |
| [`NLA_W9_solutions.ipynb`](NLA_W9_solutions.ipynb) | Least-squares polynomial regression via **reduced SVD**, overfitting diagnostics, and low-rank image compression via the **Eckart-Young-Mirsky theorem** |
| [`Project2025.ipynb`](Project2025.ipynb) | **Cholesky-based QR decomposition** ($3mn^2 + \tfrac{1}{3}n^3$ flop derivation + orthogonality verification), **$\varepsilon$-pseudospectrum analysis** via Schur decomposition & inverse iteration, and **normalized inverse iteration** (`NoI` / `NoI-tr`) for smallest singular values |

---

## Selected Visual Outputs

| $\varepsilon$-Pseudospectrum & Perturbed Eigenvalues (`Project2025`) | Reduced-SVD Low-Rank Image Reconstruction (`NLA_W9`) |
| :---: | :---: |
| ![Pseudospectrum](assets/pseudospectrum_analysis.png) | ![SVD Reconstruction](assets/svd_image_reconstruction.png) |

| LU vs. Divide-and-Conquer LU Scaling (`NLA_W3`) | SOR Iteration Count vs. Relaxation Factor $\omega$ (`NLA_W7`) |
| :---: | :---: |
| ![LU Scaling](assets/lu_complexity_scaling.png) | ![SOR Optimization](assets/sor_omega_optimization.png) |

---

## Quickstart

```bash
git clone https://github.com/hassanashr/Numerical-Linear-Algebra.git
cd Numerical-Linear-Algebra
pip install -r requirements.txt
jupyter notebook
```
