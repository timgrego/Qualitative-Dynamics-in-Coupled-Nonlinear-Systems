# Qualitative Dynamics in a Coupled Nonlinear Systems

Research notebooks and a mathematical working note from my ongoing work as a volunteer research assistant at Kyiv National University, supervised by **Prof. Ihor Samoilenko** and **Assoc. Prof. Roman Yakymiv**.

This project investigates how the qualitative behaviour of a coupled nonlinear discrete-time system changes with their parameters. I combine numerical simulation, parameter-space exploration, machine-learning classification and mathematical analysis to study dynamical regimes and candidate transitions between them.

**Status:** Ongoing research. This repository documents the development of the investigation, including exploratory experiments, earlier approaches and their limitations.

## Start here

- **[Main computational investigation](notebooks/Regions_and_boundaries.ipynb):** classification of numerical validity, near-stationary versus oscillatory behaviour, and candidate transition intervals.
- **[Mathematical working note](notes/Asymptotic_Increment_Score_Working_Note.pdf):** properties of an asymptotic increment score under fixed-point and periodic convergence, with a discussion of what these results imply for bifurcation analysis.
- **[Research overview](https://timgrego.github.io/research/):** context, my contributions and the current direction of the project.

## Research questions

- Which parameter configurations produce trajectories that satisfy the numerical validity checks?
- How can near-stationary and oscillatory behaviour be identified efficiently within a large parameter space?
- How do changes in coupling and local parameters affect the observed dynamics?
- Under what assumptions can numerical regime transitions be given a rigorous mathematical interpretation?

## Model and methods

The initial model describes two interacting locations, each containing two populations with local Lotka–Volterra dynamics. A discrete-time update combines these local dynamics with normalisation, a conflict interaction and restoration of the population totals.

The investigation varies the six local parameters and the interaction parameter $\alpha$, while holding them fixed during each simulation.

My work includes:

1. **Simulation:** implementing the model and reproducing results from earlier work by my supervisors.
2. **Parameter exploration:** sampling parameter configurations and examining the resulting trajectories.
3. **Validity classification:** learning which configurations pass the numerical validity checks.
4. **Regime classification:** distinguishing numerically near-stationary and oscillatory behaviour.
5. **Transition classification:** learning regions associated with intervals flagged by a numerical transition criterion.
6. **Mathematical analysis:** investigating the relationship between increment scores, limiting behaviour and bifurcations.

The classification approach developed from an initial Gaussian-process experiment into separate models for validity, regime classification and transition-interval membership.

## Repository guide

| File | Purpose |
|---|---|
| [cyclic_migration.ipynb](notebooks/cyclic_migration.ipynb) | Model simulations and exploration of cyclic-migration dynamics. |
| [SampleTransitionData.ipynb](notebooks/SampleTransitionData.ipynb) | Sampling procedure for the initial scan-level transition dataset, including the score definition and methodological limitations. |
| [TransitionClassificationEDA.ipynb](notebooks/TransitionClassificationEDA.ipynb) | Initial Gaussian-process classification experiment and exploratory analysis. |
| [Regions_and_boundaries.ipynb](notebooks/Regions_and_boundaries.ipynb) | Main investigation using separate validity, regime and transition classifiers. |
| [model_A_data_sampler.ipynb](notebooks/model_A_data_sampler.ipynb) | Data sampling for the validity classifier. |
| [model_B_data_sampler.ipynb](notebooks/model_B_data_sampler.ipynb) | Data sampling for the regime classifier. |
| [model_C_data_sampler.ipynb](notebooks/model_C_data_sampler.ipynb) | Data sampling for candidate transition intervals. |
| [Asymptotic_Increment_Score_Working_Note.pdf](notes/Asymptotic_Increment_Score_Working_Note.pdf) | Mathematical results and their limitations. |
| [October 2026 presentation](presentations/RA%20meeting%20Oct%202026.pdf) | Historical supervisor-meeting slides reflecting the direction of the project at that time. |

## Mathematical analysis and interpretation

The working note considers an asymptotic increment score for the full state $(P,R)$. It shows that convergence to a fixed point gives a zero score, while phase-aligned convergence to a nontrivial periodic orbit gives a positive score. Under the stated alternatives for limiting behaviour, the score therefore distinguishes these two cases.

This does **not** establish an intervening bifurcation of the full system. Different limiting orbits can coexist, and parameter variation can change which one a selected initial condition approaches.

The numerical experiments use a finite observation window, a threshold and an increment score based on $P$. Connecting this projected score to the full-state result requires additional assumptions, discussed in the sampling notebook.

The original datasets and reported classifier results are retained as records of their respective sampling procedures. The original product criterion and the proposed explicit label-change criterion are distinguished in the documentation; equivalence with an updated sampler is not claimed.

Throughout the project, numerically detected transitions are treated as **candidates for further investigation**, rather than certified bifurcations. Classification metrics measure agreement with the generated numerical labels.

## Current Direction

This research is integrated with my University of London final-year
project, **Predictive Modelling of Social Media Trend Emergence**.

The adapted system replaces the Lotka–Volterra component with a
discretised information diffusion model while retaining the original
coupling mechanism. The objective is to investigate whether modelling
intercommunity interactions improves predictive performance.

Current work includes:

- Sensitivity-based identifiability analysis and parameter estimation.
- Preliminary parameter recovery and predictive validation on synthetic data.
- Parameter identification and predictive validation using public Telegram data.

Potential extensions include qualitative regime analysis of the adapted
system and model predictive control (MPC) to achieve specified objectives.

The notebooks in this repository primarily document the original
Lotka–Volterra investigation.

## Using the notebooks

The notebooks record different stages of the research and should be read as individual experiments. Before running one, review its imports, data-download cells, file paths and simulation settings. Some experiments require external datasets and long simulation runs.

When comparing results, check the initial conditions, parameter ranges, simulation horizon, observation window, numerical threshold and labelling rule. Changes to these settings can change the generated labels.

This repository serves as a research record rather than a packaged software library.

## Author

**Timothy Gregory**  
BSc Computer Science, University of London  
Research Assistant (volunteer), Kyiv National University

[Academic website](https://timgrego.github.io) · [GitHub](https://github.com/timgrego) · [Email](mailto:tim.gregory2306@gmail.com)
