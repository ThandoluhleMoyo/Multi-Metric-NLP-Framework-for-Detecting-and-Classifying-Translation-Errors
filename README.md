# Multi-Metric-NLP-Framework-for-Detecting-and-Classifying-Translation-Errors

## Executive Summary

High-quality evaluation benchmarks are critical for developing reliable machine translation (MT) systems. However, for low-resource languages, reference translations in widely used benchmarks can contain inaccuracies that distort model evaluation and downstream decision-making.

This project presents a scalable, automated validation framework for assessing translation quality in the isiZulu FLORES dataset. By combining lexical metrics, semantic similarity, Bayesian threshold optimization, and machine learning, the pipeline enables:
- Automated detection of mistranslations
- Classification of translation error types
- Data-driven improvement of multilingual benchmarks
The solution demonstrates how advanced NLP metrics and ML models can replace manual review processes while producing interpretable, business-relevant insights.

## Business Problem

Organizations building or evaluating multilingual NLP systems face several challenges:

1. Evaluation Reliability
   Benchmark datasets for low-resource languages may contain incorrect or inconsistent reference translations, leading to misleading performance scores.
3. Scalability Constraints
   Human review is expensive, slow, subjective, and infeasible at scale—especially across many languages.
5. Decision Risk
   Poor-quality benchmarks can result in:
   - Overestimated model performance
   - Incorrect deployment decisions
   - Propagation of errors into downstream applications
Without automated validation pipelines, organizations lack confidence in both their data assets and model evaluation outcomes.

## Solution Overview

This project implements a multi-stage validation and classification pipeline to automatically assess translation quality and diagnose error causes. The pipeline:
- Compares original vs corrected isiZulu translations
- Computes multiple complementary NLP evaluation metrics
- Learns optimal decision thresholds using Bayesian optimization
- Trains ML classifiers to predict translation correctness
- Maps metric patterns to interpretable translation error categories
The result is a repeatable, explainable, and scalable framework suitable for low-resource language evaluation.

## Architecture & Data Flow

Corrected FLORES isiZulu Dataset
        ↓
Metric Computation
- BLEU
- CHrF
- mBERT Semantic Similarity
- NLLB Semantic Similarity
- Structural & Heuristic Checks
        ↓
Bayesian Threshold Optimization
        ↓
Machine Learning Classification
(Logistic Regression, Decision Tree, Naïve Bayes)
        ↓
Error Taxonomy Assignment
        ↓
Analytics-Ready Quality & Error Insights


## Technology Stack

- **Programming Language:** Python
- **NLP Evaluation Metrics:** BLEU, CHrF
- **Embedding Models:** mBERT, NLLB
- **Machine Learning:** scikit-learn (Logistic Regression, Decision Tree, Naïve Bayes)
- **Mathematical Optimization technique:** Bayesian Optimization
- **Data Processing & Analysis:** Pandas, NumPy
- **Visualization:** Matplotlib

## Analytical Outputs

The pipeline evaluates over 2,000 isiZulu sentence pairs, producing:
- Binary classification of correct vs incorrect translations
- Optimized metric thresholds for mistranslation detection
- Interpretable error category labels for each mistranslation
- Performance metrics for multiple ML classifiers

Key derived indicators include:
- Lexical similarity distributions
- Semantic similarity thresholds
- Structural inconsistency signals (e.g., digit mismatches)
- Error-type frequency distributions

## Business Insights & Decision Support

### 1. Translation Quality Assurance
BLEU, CHrF, and mBERT semantic similarity were identified as the strongest indicators of translation correctness.
**Decision enabled:** Automated filtering of unreliable translations before model training or evaluation.

### 2. Error Diagnosis & Dataset Improvement
The taxonomy distinguishes between semantic mismatches, omissions, hallucinations, and poor paraphrasing.
**Decision enabled:** Dataset curators can prioritize corrections based on error severity rather than manual inspection.

### 3. Cost & Scalability Benefits
The pipeline replaces subjective human review with reproducible, data-driven logic.
**Decision enabled:** Scalable quality control for multilingual datasets without proportional cost increases.

## Design Decisions & Trade-offs

- **Multi-Metric Evaluation:** Chosen to overcome weaknesses of single-metric approaches, especially in morphologically rich languages.
- **Bayesian Optimization:** Used to avoid manual threshold tuning and improve objectivity.
- **Interpretable ML Models:** Selected to balance performance with explainability for research and business stakeholders.
- **Binary Ground Truth Definition:** Enables scalable evaluation but may oversimplify borderline cases.

## Limitations & Future Improvements

- Thresholds may not generalize across all languages
- No human-in-the-loop validation for ambiguous translations
- Models trained on a single language pair

Planned extensions include:
- Expansion to additional low-resource African languages
- Training more complex ML models
- Incorporating human feedback loops
- Automated taxonomy refinement via hyperparameter tuning

## Repository Structure

- `01_combine_dev_and_test_splits.ipynb` – Combines dev and devtest splits and creates the Ground Truth (GT) flag.
- `02_lexical_metrics_computation_combined.ipynb` - Computes lexical similarity metrics for each sentence pair.
- `03_mBERT_semantic_similarity_combined.ipynb` - Computes mBERT cosine similarity for each sentence pair.
- `04_nllb_semantic_similarity_combined.ipynb` – Computes NLLB cosine similarity for each sentence pair.
- `05_heuristics_combined.ipynb` – Computes heuristic metrics for each sentence pair.
- `06_Tagging_deterministic_thresholds.ipynb` – Uses Bayesian Optimization to determine optimal thresholds and tags mistranslation error types.
- `07_Machine_learning.ipynb` – Trains, evaluates, and saves machine learning classification models.
- `08_Data_exploration.ipynb` – Generates exploratory data analysis visualizations.

