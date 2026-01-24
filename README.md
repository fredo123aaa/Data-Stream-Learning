# Data Stream Learning Benchmarks: A Comparative Study of the River and CapyMOA Ecosystems

This repository contains two research-oriented projects developed to analyze the performance of online machine learning algorithms in non-stationary data stream environments. The study evaluates the trade-offs between the River library (Python-native) and CapyMOA (interoperable with the Java-based MOA ecosystem) across regression, classification, and anomaly detection tasks.

## Project 1: Foundational Data Stream Processing
The project serves as an initial exploration of online learners, focusing on probabilistic models and tree-based architectures under progressive validation.

### Study 1: Credit Card Fraud Detection
- Dataset: CreditCard (284,807 transactions) featuring an extreme class imbalance where fraudulent cases represent only 0.172% of observations.
- Methodology: Comparative analysis of Logistic Regression, Naive Bayes, and Hoeffding Adaptive Trees (HAT).
- Key Results: HAT models demonstrated superior robustness by utilizing the ADWIN mechanisms for local drift adaptation. Logistic Regression metrics evolved rapidly during during the initial 50,000 samples before reaching a steady state.

### Study 2: HTTP Connection Anomalies
- Dataset: HTTP dataset from the KDD 1999 Cup, characterized by a 0.4% positive label distribution.
- Key Results: In this specific feature space, Naive Bayes converged significantly faster and achieved better class separation than Logistic Regression. Conversely, the standard Hoeffding Tree was found to be unsuitable for this dataset, behaving similarly to a random classifier.

### CapyMOA Initial Benchmarks
- Streams: Synthetic RBFm100k (10 classes) and real-world Electricity data.
- Evaluation: Focus on cumulative accuracy via sliding windows and the Kappa coefficient. Adaptive Random Forest (ARF) consistently provided the highest predictive performance.

## Project 2: Advanced Benchmarking and Anomaly Detection

The second project provides a rigorous benchmark comparing computational throughput, memory consumption, and predictive accuracy between the two libraries.

### Regression Tasks

Evaluated on TrumpApproval and synthetic Friedman streams featuring global gradual drift and local expanding abrupt (LEA) drift.

- Library Performance: River’s Adaptive Hoeffding Tree excelled in handling abrupt drifts, while CapyMOA’s regression models were penalized in such scenarios.
- Computational Efficiency: CapyMOA exhibited a massive advantage in latency; for example, its KNN implementation was roughly 170x faster than River's version (0.1s vs. 17s).

### Supervised Classification

- Multi-Class: Benchmarked on Keystroke and ImageSegments. Adaptive Random Forest dominated across accuracy and macro-averaged F1 scores.
- Binary: Benchmarked on Bananas and Phishing. The Aggregated Mondrian Forest achieved the strongest results due to its adaptive partitioning mechanisms for non-linear decision boundaries.

### Anomaly Detection Sensitivity

Evaluated Half-Space Trees (HST), Aggregated Mondrian Forest, and ARF on real-world datasets: HTTP, SMTP, Shuttle, and Covertype.

- Key Finding: HST performance in River was found to be highly sensitive to implementation details and preprocessing, often yielding AUC values near 0.5 (random guessing) on several real-world streams.

---

## Technical Synthesis

- Algorithm Dominance: Drift-aware ensemble methods (ARF and HAT) are the most reliable general-purpose choices for supervised streaming.
- Ecosystem Trade-offs: River offers a more extensive Pythonic ecosystem for complex preprocessing pipelines. CapyMOA leverages an optimized Java backend, providing significantly higher throughput and efficiency for specific learners like KNN.

## Installation and Requirements

The experiments were conducted using the following primary libraries:

- river (v0.22.0/v0.23.0)
- capymoa (v0.11.0)
- memory-profiler
- ucimlrepo

---

## Relevant Visualization from Research

### Metric Evolution: Logistic Regression
The following figure illustrates the stabilization of ROC-AUC and F1 scores in the CreditCard stream. 

<p align="center">
  <img src="imageFolder/fig1.png" alt="Logo" width="500"/>
</p>

### Accuracy Comparison: Hoeffding Tree vs Adaptive Tree
This visualization demonstrates the stability of the adaptive version against the initial high but fluctuating accuracy of the standard tree. 

###CapyMOA Benchmark: RBFm100k
Performance comparison of HAT, HT, ARF, and Naive Bayes on the RBF stream. 

<p align="center">
  <img src="imageFolder/fig2.png" alt="Logo" width="500"/>
</p>

###CapyMOA Benchmark: Electricity Dataset
Windowed accuracy results for binary classification on the NSW electricity market data. 



