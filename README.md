# Manufacturing Quality Classification Using Machine Learning

## Project Overview
A machine learning project predicting manufacturing
quality tiers using production, machine performance
and operational data.

## Dataset
- 1,000 manufacturing records
- 14 input features after excluding the ID and target
- Four quality tiers
- 60% training, 20% validation, 20% testing

## Technologies
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Methodology
- Exploratory data analysis
- Feature standardization
- One-hot encoding
- Logistic Regression baseline
- Artificial Neural Network modeling
- Hyperparameter exploration
- Regularization and error analysis

## Model Performance

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| Logistic Regression | 89.5% | 88.99% |
| Neural Network | 93.0% | 92.12% |

## Key Findings
- The smaller regularized neural network performed best.
- Increasing network complexity did not improve generalization.
- Class imbalance affects minority-class evaluation.

## Business Applications
- Manufacturing quality control
- Defect risk identification
- Production monitoring
- Operational decision support

## Limitations
The Excellent quality tier contains only one record.
It was retained in training and excluded from validation
and testing. Results do not establish performance on
this class or real-world production readiness.

## Author
Zeelkumar Patel
Master's in Data Analytics
University of Niagara Falls Canada


## Model Visualizations

### Quality Tier Distribution
![Class Distribution](images/class-distribution.png)

### Model Performance Comparison
![Model Comparison](images/model-comparison.png)

### Confusion Matrix
![Confusion Matrix](images/confusion-matrix.png)

### Hyperparameter Analysis
![Hyperparameter Comparison](images/hyperparameter-comparison.png)

### Training Loss
![Training Loss](images/training-loss.png)

### Learning Curve
![Learning Curve](images/learning-curve.png)


### Manufacturing Quality Classification

Machine learning project predicting manufacturing quality
tiers using Logistic Regression and Neural Networks.

**Highlights:**
- Analyzed 1,000 manufacturing records
- Achieved 93% test accuracy
- Compared multiple neural network architectures
- Evaluated model performance and class imbalance

**Tools:** Python, Pandas, Scikit-learn, Matplotlib

[![GitHub](https://img.shields.io/badge/GitHub-View_Project-181717?style=for-the-badge&logo=github)](https://github.com/Zeelkumar/manufacturing-quality-classification)




