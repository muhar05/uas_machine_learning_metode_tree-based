# UAS Machine Learning - Tree-Based Methods

A comprehensive implementation and analysis of tree-based machine learning methods (Decision Tree, Random Forest, Gradient Boosting) applied to the Titanic survival prediction problem.

## 📋 Project Overview

**Course:** Machine Learning  
**Assignment:** Final Exam (UAS)  
**Topic:** Tree-Based Methods Analysis  
**Dataset:** Titanic Survival Prediction

## 🎯 Objectives

1. **Theoretical Understanding:** Deep dive into Decision Tree concepts, Random Forest, and Gradient Boosting
2. **Practical Implementation:** Build and evaluate three tree-based models using Python/scikit-learn
3. **Comparative Analysis:** Compare model performance and identify the best approach
4. **Feature Analysis:** Understand which factors most influence survival prediction
5. **Real-world Application:** Apply machine learning to historical disaster data

## 📁 Project Structure

```
uas/
├── data/                   # Dataset storage
├── notebooks/             # Jupyter notebooks
│   ├── 01_teori.ipynb    # Part 1: Theoretical concepts
│   ├── 02_implementasi.ipynb # Part 2: Model implementation
│   └── 03_analisis.ipynb # Part 3: Analysis & conclusions
├── src/                   # Source code (if any)
├── reports/              # Final report and documentation
│   └── LAPORAN_UAS_ML.md # Final report in Markdown
├── README.md            # This file
├── requirements.txt     # Python dependencies
└── CHECKLIST.md        # Submission checklist
```

## 🔧 Technologies Used

- **Python 3.8+**
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **Scikit-learn** - Machine learning library
- **Matplotlib & Seaborn** - Data visualization
- **Jupyter Notebook** - Interactive development environment

## 📊 Dataset Information

**Titanic Dataset Features:**

- **Source:** Seaborn built-in dataset
- **Samples:** 891 passengers
- **Features:** 15 columns (mixed numerical and categorical)
- **Target:** Survived (0=No, 1=Yes)
- **Challenge:** Missing values, mixed data types, class imbalance

## 🚀 Getting Started

### Prerequisites

```bash
Python 3.8 or higher
Jupyter Notebook or JupyterLab
```

### Installation

```bash
# Clone this repository
git clone https://github.com/[username]/[repository-name]
cd uas-ml-tree-methods

# Install required packages
pip install -r requirements.txt

# Launch Jupyter Notebook
jupyter notebook
```

### Running the Analysis

Execute notebooks in order:

1. `01_teori.ipynb` - Theoretical foundations
2. `02_implementasi.ipynb` - Model implementation and evaluation
3. `03_analisis.ipynb` - Results analysis and conclusions

## 📈 Key Results

### Model Performance Comparison

| Model                 | Accuracy  | Precision | Recall    | F1-Score  | ROC AUC   |
| --------------------- | --------- | --------- | --------- | --------- | --------- |
| Decision Tree         | 0.821     | 0.787     | 0.750     | 0.768     | 0.829     |
| Random Forest         | 0.844     | 0.818     | 0.783     | 0.800     | 0.872     |
| **Gradient Boosting** | **0.855** | **0.838** | **0.797** | **0.817** | **0.889** |

### Feature Importance (Top 5)

1. **Gender (Sex)** - 28.6% importance
2. **Fare** - 21.3% importance
3. **Age** - 17.9% importance
4. **Passenger Class** - 14.6% importance
5. **Family Size** - 9.2% importance

### Key Insights

- **Best Model:** Gradient Boosting achieved highest performance across all metrics
- **Critical Factor:** Gender was the most important predictor (reflects "women and children first" policy)
- **Method Suitability:** Tree-based methods excellent for this mixed-data-type problem
- **Historical Patterns:** Results align with known historical emergency procedures

## 🎓 Learning Outcomes

This project demonstrates:

- **Complete ML Pipeline:** From data exploration to model deployment
- **Comparative Analysis:** Systematic evaluation of multiple algorithms
- **Real-world Application:** Practical problem-solving with historical data
- **Interpretability Focus:** Understanding both "what" and "why" in predictions
- **Documentation Standards:** Professional reporting and code organization

## 👨‍🎓 Author Information

**[Your Name]**  
**NIM:** [Your Student ID]  
**Class:** [Your Class]  
**Email:** [Your Email]

## 📞 Contact & Repository

- **GitHub Repository:** [Will be filled with actual repository link]
- **Report PDF:** Available in `reports/` directory
- **All Source Code:** Available in `notebooks/` directory

---

⭐ **If this project helped you learn about tree-based methods, please give it a star!** ⭐

_This project was completed as part of the Machine Learning course final examination._
