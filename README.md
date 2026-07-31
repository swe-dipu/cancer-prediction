# 🧬 Cancer Prediction using Machine Learning

A machine learning project that predicts different types of cancer using clinical data. This project demonstrates a complete end-to-end machine learning workflow, including dataset creation, preprocessing, feature engineering, model training, and prediction.

---

## 📌 Project Overview

The original data was distributed across **seven separate datasets**, where each dataset represented a different cancer type. Since these datasets did not contain a target label, a custom preprocessing pipeline was developed to create a unified dataset suitable for supervised machine learning.

The workflow includes:

- Merging seven cancer datasets into one dataset
- Creating the target variable (`Cancer_Type`)
- Data preprocessing
- Exploratory Data Analysis (EDA)
- Feature engineering
- Model training
- Model evaluation
- Cancer prediction

---

## ✨ Features

- 📂 Merge seven cancer datasets into a single dataset
- 🏷️ Automatically assign cancer names as the target label
- 🧹 Data cleaning and preprocessing
- 🔄 Missing value handling
- 🔤 Categorical feature encoding
- 📊 Exploratory Data Analysis (EDA)
- 🤖 Machine Learning model training
- 📈 Model evaluation
- 🎯 Cancer type prediction

---

## 📂 Project Structure

```text
cancer-prediction/
│
├── DataHackathon.ipynb              # Main ML pipeline
├── make_the_dataset.ipynb           # Dataset creation & merging
├── EDA.ipynb                        # Exploratory Data Analysis
├── datasets/
│   ├── Cancer_Dataset_1.csv
│   ├── Cancer_Dataset_2.csv
│   ├── Cancer_Dataset_3.csv
│   ├── Cancer_Dataset_4.csv
│   ├── Cancer_Dataset_5.csv
│   ├── Cancer_Dataset_6.csv
│   └── Cancer_Dataset_7.csv
│
├── merged_dataset.csv
├── requirements.txt
└── README.md
```

---

# 🗂 Dataset Creation

The project originally contains **seven independent cancer datasets**, where each dataset represents a specific cancer type.

To prepare the data for supervised learning, a custom function was developed that:

- Reads all seven datasets
- Assigns the corresponding cancer name as the target label
- Adds a new column named **`Cancer_Type`**
- Merges all datasets into one unified dataset
- Saves the merged dataset for model training

### Dataset Creation Workflow

```text
Cancer Dataset 1
        │
Cancer Dataset 2
        │
Cancer Dataset 3
        │
Cancer Dataset 4
        │
Cancer Dataset 5
        │
Cancer Dataset 6
        │
Cancer Dataset 7
        │
        ▼
Add Cancer_Type Column
        ▼
Merge All Datasets
        ▼
Merged Dataset
```

---

## ⚙️ Dataset Merge Function

A reusable function was created to automate the dataset generation process.

### Function Responsibilities

- Read all cancer datasets
- Assign the correct cancer name as the target label
- Add the `Cancer_Type` column
- Merge datasets into one DataFrame
- Export the final dataset

### Example

```python
def merge_datasets(file_paths, cancer_names):
    dataframes = []

    for file, cancer in zip(file_paths, cancer_names):
        df = pd.read_csv(file)
        df["Cancer_Type"] = cancer
        dataframes.append(df)

    merged_df = pd.concat(dataframes, ignore_index=True)
    return merged_df
```

---

## ⚙️ Data Preprocessing

After creating the merged dataset, the following preprocessing steps were performed:

- Remove unnecessary columns
- Handle missing values
- Remove duplicate records
- Encode categorical features
- Feature selection
- Train-test split

---

## 🤖 Machine Learning Workflow

```text
Seven Cancer Datasets
          │
          ▼
Dataset Merge Function
          │
          ▼
Cancer_Type Label Creation
          │
          ▼
Merged Dataset
          │
          ▼
Data Cleaning
          │
          ▼
Feature Engineering
          │
          ▼
Feature Encoding
          │
          ▼
Train/Test Split
          │
          ▼
Model Training
          │
          ▼
Model Evaluation
          │
          ▼
Cancer Type Prediction
```

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- PyTorch
- Matplotlib
- Jupyter Notebook

---

## 📦 Installation

Clone the repository

```bash
git clone https://github.com/swe-dipu/cancer-prediction.git
```

Move into the project directory

```bash
cd cancer-prediction
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Project

Launch Jupyter Notebook

```bash
jupyter notebook
```

Run the notebooks in the following order:

1. `make_the_dataset.ipynb`
2. `EDA.ipynb`
3. `DataHackathon.ipynb`

---

## 📊 Model Evaluation

The trained model is evaluated using standard classification metrics such as:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## 🚀 Future Improvements

- Support additional cancer datasets
- Hyperparameter tuning
- Feature importance analysis
- Explainable AI (SHAP/LIME)
- Deep Learning models
- Deploy with Streamlit or Flask

---

## 👨‍💻 Author

**Dipu Ghosh**

- GitHub: https://github.com/swe-dipu

---

## 📄 License

This project is licensed under the MIT License.