# ExoScope – AI-Powered Exoplanet Detection and Classification

## Overview

ExoScope is a machine learning-based project focused on identifying and classifying potential exoplanets using astronomical data from NASA's Kepler and TESS space missions.

The project explores how machine learning and deep learning can help analyze large volumes of telescope data, identify patterns in stellar brightness, and distinguish potential planetary transit signals from false positives.

The main idea is to make the process of finding potential exoplanets more efficient by using automated classification instead of relying entirely on manual analysis.

## Problem Statement

Space telescopes collect enormous amounts of data by continuously observing stars and recording changes in their brightness. When a planet passes in front of its host star, it causes a small dip in the observed brightness, known as a transit.

However, not every brightness dip indicates the presence of a planet. Similar signals can be caused by eclipsing binary stars, stellar activity, instrumental noise, and other astronomical phenomena.

Manually examining these signals is time-consuming. ExoScope explores the use of machine learning to automate this classification process.

## Project Objectives

- Analyze astronomical light curve data from Kepler and TESS.
- Preprocess and extract meaningful features from transit signals.
- Classify potential planetary signals and false positives using machine learning.
- Explore deep learning architectures for transit signal classification.
- Evaluate model performance and improve classification reliability.
- Support the identification of promising exoplanet candidates.

## How It Works

1. **Data Collection:** Obtain publicly available astronomical datasets, including light curves and Threshold Crossing Event (TCE) data from Kepler and TESS.
2. **Data Preprocessing:** Clean and prepare the light curve data, handle noise, and extract relevant features.
3. **Feature Extraction:** Identify patterns in brightness variations that may indicate planetary transits.
4. **Model Training:** Use machine learning and deep learning approaches to learn patterns associated with planetary and non-planetary signals.
5. **Classification:** Predict whether a detected transit signal is a potential planet candidate or a false positive.
6. **Evaluation:** Assess model performance using appropriate classification metrics and validation techniques.

## Technologies and Tools

- Python
- Machine Learning
- Deep Learning
- TensorFlow / Keras
- NumPy and Pandas
- Scikit-learn
- Matplotlib
- Astronomical FITS Data

## Dataset Sources

The project uses publicly available astronomical data from:

- NASA Kepler Mission
- NASA TESS Mission
- NASA Exoplanet Archive
- Mikulski Archive for Space Telescopes (MAST)
- Exoplanet Follow-up Observation Program (ExoFOP)

## Expected Outcome

The project aims to build an automated approach for analyzing astronomical transit signals and identifying promising exoplanet candidates.

By applying machine learning to space telescope observations, ExoScope demonstrates how AI can contribute to astronomical research and make large-scale exoplanet analysis more efficient.

## References and Acknowledgements

This project is based on and inspired by NASA's original ExoScope research and its publicly available implementation.

Original research:
- [ExoScope for Kepler (2022)](https://iopscience.iop.org/article/10.3847/1538-4357/ac4399/meta)
- [Multiplicity Boost of ExoScope (2023)](https://iopscience.iop.org/article/10.3847/1538-3881/acd344/)
- [ExoScope++ for TESS (2025)](https://iopscience.iop.org/article/10.3847/1538-3881/ae03a4)

Original implementation: NASA ExoScope GitHub repository.

**Note:** This repository is an independent exploration based on the original ExoScope project. Credit and attribution belong to the original researchers and contributors.
