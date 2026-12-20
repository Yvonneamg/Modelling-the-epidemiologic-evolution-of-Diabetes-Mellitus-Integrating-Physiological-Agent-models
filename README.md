
# Modeling the Epidemiological Evolution of Diabetes Mellitus:
## Integrating a Physiological and Agent Based Model

This repository contains the computational implementation of a hybrid modeling framework developed to investigate the long term progression of Type II Diabetes Mellitus (T2DM) at individual and population levels.

The framework integrates a longitudinal physiological model, based on the simplified model proposed by De Gaetano et al., with an agent based representation of a heterogeneous population. The physiological component is formulated as a system of ordinary differential equations (ODEs) describing the evolution of glucose, insulin, pancreatic beta-cell mass, peripheral insulin sensitivity, hepatic insulin sensitivity and age. The agent based component represents individuals with heterogeneous physiological characteristics, initial conditions and behavioral patterns.

Publicly available data from the National Health and Nutrition Examination Survey (NHANES) is used to inform probabilistic population initialization and age dependent behavioral models, incorporating factors such as caloric intake and physical activity. These behavioral inputs are coupled to the physiological model to investigate their influence on individual metabolic trajectories and population level outcomes.

The framework employs a distribution based calibration approach, aligning simulated glucose and insulin distributions with empirical observations across age groups. It also enables the investigation of how physiological variability, initial conditions and behavioral inputs contribute to heterogeneity in long term diabetes progression.

The overall objective is to integrate mechanistic physiological modeling, probabilistic methods and agent based simulation to provide a computational framework for studying the evolution of Type II diabetes across heterogeneous populations.

---


## Project Objectives

The project aims to:

1. **Implement and validate the physiological model:** Reproduce the longitudinal glucose insulin model proposed by De Gaetano et al. and examine its physiological behavior under different parameter configurations.

2. **Simulate long term metabolic dynamics:** Solve the coupled system of ordinary differential equations (ODEs) governing glucose, insulin, beta-cell mass and insulin sensitivity over time.

3. **Incorporate behavioral dynamics:** Develop age dependent stochastic models of caloric intake and physical activity using observational data from NHANES.

4. **Represent population heterogeneity:** Generate synthetic populations of independent agents with heterogeneous physiological parameters, initial conditions and behavioral characteristics.

5. **Investigate behavioral influences:** Examine how variations in dietary intake and physical activity affect individual metabolic trajectories and population level diabetes progression.

6. **Calibrate against empirical observations:** Align simulated glucose and insulin distributions with observed NHANES data across different age groups.

7. **Evaluate model sensitivity:** Investigate how variations in initial conditions, physiological parameters and behavioral inputs influence simulation outcomes.

8. **Develop an efficient computational framework:** Implement vectorized simulations and differentiable computation using JAX, with Diffrax used for numerical solver comparisons and validation.

---


# Main Features

## 1. Physiological Modeling

Implementation of a longitudinal glucose insulin model based on De Gaetano et al., incorporating:

- Plasma glucose dynamics
- Insulin secretion and clearance
- Pancreatic beta-cell mass evolution
- Peripheral insulin sensitivity
- Hepatic insulin sensitivity
- Renal glucose elimination

## 2. Data-Driven Behavioral Modeling

Incorporation of age dependent behavioral patterns derived from NHANES observational data:

- Moderate-to-vigorous physical activity (MVPA)
- Daily caloric intake
- Age dependent behavioral trends
- Stochastic generation of individual behavioral trajectories

## 3. Probabilistic Population Initialization

Generation of heterogeneous synthetic populations through:

- Multivariate Gaussian initialization of physiological states
- Probabilistic sampling of individual physiological parameters
- Heterogeneous initial physiological conditions
- Individual specific behavioral trajectories

## 4. Agent Based Population Simulation

Simulation of independent agents, each governed by the physiological model and individual specific inputs:

- Vectorized simulation of heterogeneous agents
- Longitudinal metabolic trajectories across ages 18–80
- Individual level and population level analysis
- Emergent population heterogeneity through physiological and behavioral variability

## 5. Model Calibration and Sensitivity Analysis

Evaluation of model performance and the influence of heterogeneous inputs through:

- Distribution based calibration against NHANES observations
- Comparison of simulated and observed glucose and insulin distributions
- Initial condition sensitivity analysis
- Behavioral input sensitivity analysis
- Parameter sensitivity experiments

---

# Technologies and Data Sources

## Programming Language and Computational Frameworks

- **Python** – Core programming language
- **JAX** – Vectorized computation, automatic differentiation and JIT compilation
- **Diffrax** – Numerical ODE solver comparisons and validation

## Scientific Computing and Data Analysis

- **NumPy** – Numerical operations
- **SciPy** – Scientific computing and numerical methods
- **Pandas** – Data processing and manipulation
- **Matplotlib** – Data visualization

## Data Source

- **NHANES (2003–2004)** – Demographic, laboratory, dietary and physical activity data used for model initialization, behavioral modeling and calibration.

---


# Model Architecture and Workflow

The framework consists of four interconnected computational stages:

1. **NHANES Data Processing:** Demographic, laboratory, dietary and physical activity datasets are processed and combined to obtain empirical population characteristics.

2. **Probabilistic Initialization and Behavioral Modeling:** Individual physiological states, model parameters and age dependent behavioral trajectories are generated using probabilistic models informed by NHANES data.

3. **Physiological Simulation:** Each agent is simulated independently using the longitudinal glucose insulin ODE system, with individual specific behavioral inputs influencing metabolic dynamics.

4. **Population Level Analysis and Calibration:** Individual trajectories are aggregated to examine population level metabolic distributions. Simulated glucose and insulin distributions are compared with empirical observations for model calibration and evaluation.

---

# Example Outputs

The notebooks generates:
- Physiological validation plots
- Renal glucose elimination curves
- Dietary intervention simulations
- Age-binned glucose and insulin statistics
- Behavioral trend visualizations
- Population trajectory simulations

---

# Installation

Install required libraries:

```python
pip install jax jaxlib diffrax numpyro pyreadstat scipy matplotlib pandas
```

---

# Running the Notebook

Open the notebook in Google Colab or Jupyter:

# Data Source

NHANES datasets were used for epidemiological calibration and behavioral modeling.

Source:
- National Health and Nutrition Examination Survey (NHANES)

---

# Research Context

This work was developed as part of a master's research project focused on:
- Computational epidemiology
- Physiological modeling
- Diabetes progression
- Population-level simulation

---

# Author

**Yvonne Amugaga**  
MSc Applied Mathematics  
Óbuda University
