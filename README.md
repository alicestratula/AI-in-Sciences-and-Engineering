# AISE 2024 – Final Project (Code & Submission)

This repository contains three distinct projects that explore the application of AI in various scientific and engineering domains. Each project tackles a different challenge, from learning PDE solutions to discovering governing equations from data.

- **1) Training_FNO_for_1D_Wave_Equation/**
- **2) PDE_FIND_dataset1/**, **PDE_FIND_dataset2/**, **PDE_FIND_Dataset3/**
- **3) Foundation_Models/** and **Foundation_model/**


## Project Overview (short descriptions)

### 1) Training_FNO_for_1D_Wave_Equation
Train a **Fourier Neural Operator (FNO)** to learn the mapping from the **initial condition** \(u_0(x)\) to the **solution at \(t=1.0\)** for the 1D wave equation with **Dirichlet boundaries**. Includes:
- **Task 1:** one-to-one training on 64 trajectories (\(u_0 \to u(t{=}1.0)\)), validation on the remainder, and evaluation with **relative L2 error** on the provided test set. 
- **Task 2:** test the same model at **different spatial resolutions** (32, 64, 96, 128) and report errors per resolution. 
- **Task 3:** evaluate on **out-of-distribution (OOD)** initial conditions and compare errors.  
- **Task 4 (All2All):** time-conditioned FNO that uses **all time snapshots** for training and predicts \(u(t{=}1.0)\); compare its error to Task 1.
- (Optional **Bonus**): multi-time predictions and OOD test with the time-conditioned model.


---

### 2) PDE_FIND_dataset1, PDE_FIND_dataset2, PDE_FIND_Dataset3
Use **PDE-FIND** (sparse regression over a library of candidate terms) to **reconstruct the governing PDE** from solution data:
- **dataset1 & dataset2 (1+1D)**: infer a scalar PDE of the form \(u_t = D(u, u_x, u_{xx}, \dots)\). 
- **dataset3 (2+1D, vector field)**: infer a **coupled system** for \(u(x,y,t)\) and \(v(x,y,t)\), extending the linear system to handle **multiple outputs**. 
- Build a feature library \(\Theta(u)\) with linear/nonlinear combinations (up to third-order spatial derivatives and mixed terms), estimate derivatives (finite differences / interpolation / autodiff), and solve for a **sparse** coefficient vector (or matrix) via **ridge + hard-thresholding**. 



### 3) Foundation_Models and Foundation_model
Develop a **time-dependent neural solver** (a small “foundation model”) for the **Allen–Cahn equation** across **multiple regimes** of the parameter \(\varepsilon\) and **diverse initial conditions** (random Fourier series, Gaussian mixtures, piecewise linear). Includes:
- **Data generation** with `solve_ivp` to create trajectories at several \(\varepsilon\) values (e.g., 0.1, 0.05, 0.02) and store **five time snapshots** per trajectory on a 1D grid (default 128 points). 
- **Modeling**: embed **time** and **\(\varepsilon\)** to predict the **full trajectory**; evaluate generalization across unseen \(\varepsilon\), IC types, and higher-frequency content.
- **Evaluation**: relative L2 error vs. ground truth and qualitative checks (interface width/shape). 
- (Optional **Bonus**): stability analysis (energy estimate + Grönwall-type bound). 
