# 3D-SPT-Classification
This repository contains the code, data, and supplementary materials for our machine learning framework designed to classify 3D single-particle tracking (SPT) trajectories into distinct motion types: Directed Motion (DM), Normal Diffusion (ND), Anomalous Diffusion (AD), and Confined Diffusion (CD). Our workflow combines simulation, feature extraction, and machine learning classification using bagged decision trees (Random Forest).

Overview
The project demonstrates:

Simulation of realistic 3D single-particle trajectories and microscopy movies.

Trajectory extraction using KNOT tracking from simulated movies.

Feature extraction from segmented trajectories (14 features including Kurtosis, Fractal Dimension, Trappedness, etc.).

Hyperparameter tuning via Bayesian optimization.

Comparison between 3D and projected 2D models.

Validation on experimental data (fluorescent beads in water).

Application to published datasets (e.g., polymer brush environments).


For questions or contributions, please contact:
## Jagriti Chatterjee
📧 jagriti3@illinois.edu

## Acknowledgments

This work was developed as part of the Landes Research Group  at University of Illinois (Urbana-Champaign) , under the guidance of Prof. Christy F. Landes. We gratefully acknowledge the support and collaborative environment provided by the Landes-Link Supergroup.

For more about the Landes Research Group, visit: https://landesgroup.illinois.edu/ 
