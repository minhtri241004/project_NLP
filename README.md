# 🚀 NLP Translation & Text Correction with Synthetic Data

This project explores **Natural Language Processing (NLP)** techniques for **text translation** and **text correction**, with a focus on improving model performance using **synthetic data augmentation**.

The project evaluates whether **synthetically generated data** can improve NLP model performance by comparing models trained **with and without synthetic data**.

---

## 📌 Project Overview

This repository implements an experimental NLP pipeline that includes:

* **Synthetic data generation** to expand training datasets
* **Dataset merging** to combine real and generated data
* **Model training** under different training conditions
* **Evaluation on multiple NLP tasks**

The main objective is to analyze the impact of **synthetic data augmentation** on model performance.

---

## 🧠 Project Pipeline

```
Raw Dataset
     │
     ▼
Synthetic Data Generation
     │
     ▼
Merge Real + Synthetic Data
     │
     ├── Train Model (Original Data Only)
     │
     └── Train Model (Original + Synthetic Data)
            │
            ▼
        Model Evaluation
            │
            ├── Translation Task
            └── Text Correction Task
```

---

## 📂 Project Structure

```
project_NLP/
│
├── data/
│
├── generate-synthetic-data.ipynb
│
├── merge-data.ipynb
│
├── train-model-without-syn.ipynb
│
├── train-model-with-syn.ipynb
│
├── test-model.ipynb
│
├── test-task-translation.ipynb
│
├── test-task-correction.ipynb
│
└── README.md
```

---

## ⚙️ Synthetic Data Generation

Synthetic data is generated to increase dataset diversity and improve model generalization.

Notebook used:

```
generate-synthetic-data.ipynb
```

---

## 🤖 Model Training

Two training strategies are used:

### 1️⃣ Training Without Synthetic Data

Baseline model trained using only the **original dataset**.

```
train-model-without-syn.ipynb
```

### 2️⃣ Training With Synthetic Data

Model trained using:

* Original dataset
* Synthetic dataset

```
train-model-with-syn.ipynb
```

The goal is to evaluate whether **synthetic data improves NLP model performance**.

---

## 📊 Model Evaluation

Model evaluation is performed using:

```
test-model.ipynb
```

Evaluation includes:

* Prediction results
* Model performance comparison
* Qualitative analysis

---

## 🌐 Translation Task

The trained model is evaluated on **text translation tasks**.

```
test-task-translation.ipynb
```

Possible evaluation aspects:

* translation quality
* semantic correctness
* fluency

---

## ✏️ Text Correction Task

The model is also evaluated on **text correction tasks**, such as:

* spelling correction
* grammar correction
* sentence normalization

```
test-task-correction.ipynb
```

---

## 📈 Experiment Comparison

The project compares two experimental settings:

| Model | Training Data |
|------|---------------|
| Baseline Model | Original Dataset |
| Augmented Model | Original + Synthetic Dataset |

The goal is to determine whether **synthetic data improves model performance**.

---

## 🛠 Technologies Used

This project uses:

* Python
* Jupyter Notebook
* Natural Language Processing (NLP)

Libraries that may be used:

* PyTorch
* HuggingFace Transformers
* Pandas
* NumPy

---

## 👨‍💻 Author

Ngô Phan Minh Trí.