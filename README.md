# 🧠 Parkinson’s Disease Predictor

## 📌 Overview

This project aims to **predict Parkinson’s disease** using biomedical voice measurements and **machine learning algorithms**.  
By analyzing subtle changes in speech patterns, the model can assist in early diagnosis, enabling timely medical intervention.

The project walks through **data exploration**, **preprocessing**, **model building**, **evaluation**, and **feature analysis** in a Jupyter Notebook.

---

## 📂 Table of Contents

1. [Problem Statement](#problem-statement)  
2. [Dataset](#dataset)  
3. [Project Workflow](#project-workflow)  
4. [Installation & Setup](#installation--setup)  
5. [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)  
6. [Data Preprocessing](#data-preprocessing)  
7. [Modeling](#modeling)  
8. [Evaluation](#evaluation)  
9. [Feature Importance](#feature-importance)  
10. [Results](#results)  
11. [Future Improvements](#future-improvements)  
12. [Tech Stack](#tech-stack)  
13. [License](#license)  
14. [Acknowledgements](#acknowledgements)

---

## 🩺 Problem Statement

Parkinson’s disease is a **progressive neurological disorder** affecting movement, speech, and motor skills.  
Early detection can help slow progression and improve patient quality of life.  

This project leverages **machine learning** to distinguish between healthy individuals and patients with Parkinson’s disease based on **voice measurements**.

---

## 📊 Dataset

- **Source**: [UCI Machine Learning Repository - Parkinson’s Data Set](https://archive.ics.uci.edu/ml/datasets/parkinsons)  
- **Records**: 195  
- **Features**: 23 biomedical voice measurements + 1 target column (`status`)  
- **Target Variable**:  
  - `1` → Parkinson’s disease present  
  - `0` → Healthy  
- **Key Features**:  
  - `MDVP:Fo(Hz)` – Average vocal fundamental frequency  
  - `MDVP:Jitter(%)` – Variation in pitch  
  - `MDVP:Shimmer` – Variation in amplitude  
  - `NHR` – Noise-to-Harmonics ratio  
  - `HNR` – Harmonics-to-Noise ratio  

---

## 🛠 Project Workflow

1. **Load dataset** and inspect structure.
2. **EDA** – Understand distributions, detect outliers, visualize patterns.
3. **Preprocessing** – Handle missing values, scale features.
4. **Model Training** – Train multiple classifiers (e.g., SVM, Random Forest).
5. **Evaluation** – Compare models with classification metrics & ROC curves.
6. **Feature Analysis** – Identify most important predictors.
7. **Conclusion** – Document best-performing model and recommendations.

---

## ⚙ Installation & Setup

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/AnmolAhluwalia/Parkinson-s-Predictor.git
cd Parkinson-s-Predictor
