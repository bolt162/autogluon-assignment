# AutoGluon Assignment Deliverables

This repository contains the required Google Colab notebooks and supporting materials for the AutoGluon assignment. The repository is organized to clearly demonstrate the successful execution of all assigned tasks, including model training, full output logging, and video tutorial walkthroughs.

## Deliverables Checklist

| Requirement | Status | Location/Notes |
| :--- | :--- | :--- |
| **Colab Execution** | **Completed** | All `.ipynb` files are executed and checked in with full run output. |
| **Full Run Output** | **Included** | Each Colab notebook (`.ipynb`) retains the full output of the execution, including logs, model results, and predictions. |
| **Long Video Tutorial** | **Completed** | See the `video_tutorial/` folder or the links provided below. |
| **Neat GitHub Organization** | **Completed** | Organized into logical directories as detailed above. |
| **Executable Code** | **Verified** | All Colabs are confirmed to run successfully in a standard Google Colab environment. |

---

## Part 1: AutoGluon for Kaggle Competitions

These notebooks showcase AutoGluon's capability to quickly build high-performance models for competitive data science problems.

### 1. IEEE Fraud Detection

* **Notebook:** `part1_kaggle_competitions/kaggle_ieee_fraud_detection.ipynb`
* **Source Adaptation:** Based on the official AutoGluon tutorial for Kaggle.
* **Goal:** Demonstrate the use of AutoGluon to quickly train and evaluate a strong baseline model for a large-scale classification task.

### 2. California Housing Price Prediction

* **Notebook:** `part1_kaggle_competitions/kaggle_california_housing_price.ipynb`
* **Source Adaptation:** Based on the AutoGluon example for multi-modal, regression-focused tasks.
* **Goal:** Demonstrate AutoGluon for a regression task, predicting house prices, using the `AutoMM` framework (or the standard TabularPredictor, depending on the chosen implementation).

---

## Part 2: Demonstrating AutoGluon Core Capabilities

These notebooks provide an in-depth demonstration of AutoGluon's core functionalities.

### 1. Tabular Classification/Regression (In-Depth & Quick Start)

* **Notebook:** `part2_autogluon_demonstrations/tabular_indepth_and_quickstart.ipynb`
* **Goal:** Illustrate the basic workflow of `TabularPredictor`, covering data loading, fitting, hyperparameter-tuned training, and final evaluation on both classification and regression datasets.

### 2. Multimodal Tabular Learning

* **Notebook:** `part2_autogluon_demonstrations/tabular_multimodal.ipynb`
* **Goal:** Show how AutoGluon can integrate **non-tabular data** (like text or image features) with standard tabular data using the `AutoMM` (AutoGluon-MultiModal) framework for a unified prediction task.

### 3. Automatic Feature Engineering

* **Notebook:** `part2_autogluon_demonstrations/tabular_automatic_feature_engineering.ipynb`
* **Goal:** Demonstrate AutoGluon's ability to automatically handle and transform raw data types (like datetime, categorical, or text columns) into high-quality features without manual preprocessing.

---

## Video Tutorial Walkthrough

The required long video tutorial provides a detailed, run-by-run explanation of all Colab notebooks.

**Video Link(s):**

California Housing
https://drive.google.com/file/d/1afBUNG-eIR7a2QSNft0pdC59V3mpPNHB/view?usp=drive_link

IEEE
https://drive.google.com/file/d/1eKegBb0DtZ9LtIVFil6fSNZ1KUdcCPgH/view?usp=drive_link

Tabular Quickstart
https://drive.google.com/file/d/1GiFUHZlnHO5JAJPiKvjxSilKL4Z0g1Z5/view?usp=drive_link

Tabular multimodal
https://drive.google.com/file/d/1BABOsSD-LNhIllR7gP32HcJkKam-CeAk/view?usp=drive_link

Tabular feature engineering
https://drive.google.com/file/d/1rCDYn7H29l78C7_1jozL6hY4UzmJ2VH8/view?usp=drive_link

### **Video Structure:**

* **Per-Notebook Explanation:** Each notebook is covered with a **1-2 minute explanation** of its purpose.
* **Live Execution:** The video clearly shows the Colab notebooks **running in the environment** (my successful run) to verify the execution.
* **Walkthrough:** I walk through the code cells, explaining the key functions, model fitting process, and the final results/metrics obtained by AutoGluon.

---

Would you like me to help you draft a high-level script or bullet points for the video tutorial walkthroughs?
