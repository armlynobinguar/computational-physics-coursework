# Computational Physics

Python notebooks from an undergraduate computational physics course: interpolation, numerical differentiation, numerical integration with Simpson's rule, and the Runge-Kutta method applied to the motion of the Earth around the Sun.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## About

These are my problem sets and exercises for a Computational Physics class taken as a third-year BS Physics student (2021-2022). The notebooks were written in Google Colab and saved here from Colab. Most of them keep their outputs; the numerical differentiation notebook does not.

## Repository at a glance

| | |
|---|---|
| Created | November 24, 2021 |
| Last content update | March 4, 2022 |
| Commits (before this README) | 9 |
| Main language | Jupyter Notebook (Python) |
| License | Apache 2.0 |
| Status | Archived coursework, no longer maintained |

## What's inside

| Notebook | What it covers |
|---|---|
| `Computational_Physics_Problem_Set_No_1_Interpolation.ipynb` | Problem Set 1: tabulating and plotting f(x) = sin(2x), then estimating f(1.25) with Lagrange interpolation and computing the error |
| `Numerical_Differentiation_Computational_Physics.ipynb` | Numerical differentiation of an exponential decay function with a forward difference, plus polynomial derivatives (an early draft: it uses Python 2 `print` statements and does not run as saved) |
| `Problem_Set_No_3_Numerical_Integration__Computational_Physics.ipynb` | Problem Set 3: Simpson's rule, applied to the integral of ln(x) from 5 to 6.2 |
| `Numerical_Integration_.ipynb` | Simpson's 1/3 rule for sin(x) on [0, π] (with the error against the exact value of 2) and for 1/(1 + x²) |
| `Armielyn_Obinguar_Numerical_Integration_.ipynb` | Submitted version of the numerical integration exercises, combining the two notebooks above |
| `Computational_Physics.ipynb` | The fourth-order Runge-Kutta (RK4) method: first on the ODE dy/dx = (x - y)/5, then to simulate the Earth's orbit around the Sun under gravity and plot its path, with the derivation of the equations of motion |
| `LICENSE` | Apache License 2.0 |

## Topics covered

- Lagrange interpolation and interpolation error
- Finite-difference numerical differentiation
- Numerical integration with Simpson's 1/3 rule
- Solving ordinary differential equations with the Runge-Kutta (RK4) method
- Orbital mechanics: Newtonian gravity, Earth-Sun motion in x and y
- Libraries seen in the code: Python `math`, NumPy, Matplotlib, Pillow (for showing derivation images)

## Getting started

Open any notebook in [Google Colab](https://colab.research.google.com/) or Jupyter; only NumPy and Matplotlib are needed (`pip install numpy matplotlib`). The derivation screenshots in `Computational_Physics.ipynb` are loaded from Colab's `/content/` folder and are not included in this repository, so those cells will not display when re-run. The "Open in Colab" badges inside some notebooks point to this account's earlier GitHub username.

## Commit history

- **Nov 2021:** Problem Set 1 on interpolation uploaded.
- **Jan-Feb 2022:** Runge-Kutta, numerical differentiation and numerical integration notebooks saved from Colab.
- **Mar 2022:** Updated version of the Runge-Kutta and Earth orbit notebook uploaded.

## License

Released under the Apache License 2.0. See [LICENSE](LICENSE).

## Author

Armielyn Obinguar ([@armlynobinguar](https://github.com/armlynobinguar))
