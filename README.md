# DCC-GA Structural Model for Water Demand
This repository contains the implementation of a Discrete-Continuous Choice (DCC) model optimized via Genetic Algorithms (GA) to estimate household water demand under Increasing Block Tariffs (IBT).

## Key Features
- **Structural Econometrics**: Implements a DCC framework for 10-tier tariff structures.
- **Global Optimization**: Uses Genetic Algorithm (GA) to overcome local optima in non-linear likelihood functions.
- **Hybrid ML Layer**: Integrates XGBoost for feature prioritization and behavioral pattern recognition.
- **Diagnostics**: Includes VIF structural diagnostics for multicollinearity assessment.

## Repository Structure
- `DCC_Model_Analysis.ipynb`: The main computational pipeline.
- `requirements.txt`: List of necessary Python libraries.
