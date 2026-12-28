# Solving Ordinary Differential Equations (ODEs) Using Python

## Analytical and Numerical Methods with SymPy and SciPy

**Subject**: Engineering Mathematics / Computational Methods
**Tools**: Python, SymPy, SciPy, NumPy, Matplotlib, and SciencePlots

---

## Overview

This repository contains a Jupyter Notebook that investigates two computational approaches to solving first-order Ordinary Differential Equations (ODEs):

* **Symbolic Methods**: Obtaining exact mathematical solutions using `SymPy`.
* **Numerical Methods**: Obtaining approximate solutions using `SciPy`.

The goal is to solve the same differential equations using both methods, visualize their behavior, and compare the differences between the analytical and numerical results.

---

## Problems Covered

The notebook focuses on first-order differential equations of the general form:

$$
\frac{dy}{dx} + p(x)y = q(x)
$$

It includes the following exercises and solution hints:

1. **Separation of Variables** (Implemented Example)
   $$
   \frac{dy}{dx} = 6xy, \quad y(0) = 1 \quad \text{(Find } y(1)\text{)}
   $$
2. **Integrating Factor Method**
   $$
   \frac{dy}{dx} + xy = 4
   $$
3. **Integrating Factor Method**
   $$
   \frac{dy}{dx} + 4x^2y = \sin(x)
   $$
4. **Exact Differential Equation**
   $$
   \frac{dy}{dx} = \frac{y\sec^2(x) + \frac{1}{x}}{\tan(x) + \sin(y)\ln(x)}
   $$
5. **Bernoulli Differential Equation**
   $$
   \frac{dy}{dx} + x^2y = xy^{-2}
   $$

---

## Prerequisites & Installation

To run the notebook, you will need Python 3 and the following packages:

* `numpy`
* `scipy`
* `sympy`
* `matplotlib`
* `scienceplots`
* `jupyter`

You can install all required dependencies using `pip`:

```bash
pip install numpy scipy sympy matplotlib scienceplots jupyter lab 
```

---

## Usage

1. Clone this repository or download the `.ipynb` file.
2. Create a virtual environment and activate
3. Open your terminal and launch Jupyter Notebook:

   ```bash
   jupyter lab
   ```
4. Open the ODEs notebook and run the cells sequentially to view the symbolic and numerical solutions.
