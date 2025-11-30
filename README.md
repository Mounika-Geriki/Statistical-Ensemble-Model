# Statistical Ensemble Model <img src="https://img.shields.io/badge/R-ensemble-blue.svg" align="right"/>

![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)
![Status](https://img.shields.io/badge/status-active-brightgreen)
![R](https://img.shields.io/badge/Built%20for-R%204.0%2B-blue)
![Contributions welcome](https://img.shields.io/badge/Contributions-welcome-purple)

`simpleEnsembleGroup10` is an R package that provides a **beginner-friendly yet powerful end-to-end machine learning workflow**, including:

- Data preprocessing  
- One-hot encoding  
- Response variable handling  
- Feature selection  
- Regularized regression  
- Random forest  
- Bagging & ensemble modeling  
- Bootstrap sampling  

Ideal for students, analysts, and anyone wanting simplified modeling pipelines.

---

## 📦 Installation

```r
# install.packages("devtools")
devtools::install_github("Mounika-Geriki/Statistical-Ensemble-Model")

library(simpleEnsembleGroup10)
```

## 🌟 Features

### 🔧 Preprocessing
- Missing value handling (`Preprocessing_nullvalues`)
- Categorical encoding (`one_hot_encode`)
- Response handling (`handle_response_variable`)

### 🔍 Feature Selection
- Correlation-based screening  
- Random forest importance  
- Combined feature selection  
- Supports **p >> n** situations  

### 📈 Modeling
- Linear Regression  
- Logistic Regression  
- Ridge Regression (α = 0)  
- Lasso Regression (α = 1)  
- Elastic Net (0 < α < 1)  
- Random Forest  

### 🤝 Ensemble Learning
- Bootstrap resampling  
- Bagging  
- Ensemble of user-selected models  
- Weighted / voting-based prediction aggregation  

### 🚀 Quick Start Example
```r
library(simpleEnsembleGroup10)

set.seed(123)
n <- 100; p <- 5
X <- as.data.frame(matrix(rnorm(n * p), nrow = n))
y <- rnorm(n)

# Handle missing values
clean <- Preprocessing_nullvalues(X)$data

# One-hot encoding
encoded <- one_hot_encode(clean)

# Fit simple regression (auto chooses linear/logistic)
fit <- simple_regression(encoded, y)

summary(fit$model)
```
## 📘 Function Overview

| Function                     | Description                                      |
|-----------------------------|--------------------------------------------------|
| `Preprocessing_nullvalues`  | Median/mode imputation                           |
| `one_hot_encode`            | One-hot encoding of categorical variables        |
| `handle_response_variable`  | Format/validate response variable                |
| `prescreening`              | Feature selection via correlation/RF             |
| `simple_regression`         | Linear/logistic regression                       |
| `ridge_regression_model`    | Ridge regression                                 |
| `lasso_regression_model`    | Lasso regression                                 |
| `elasticnet_regression_model` | Elastic Net regression                        |
| `random_forest`             | Random forest                                    |
| `bootstrap_sample`          | Generate bootstrap samples                       |
| `predictions_models`        | Model predictions for bagging ensembles          |
| `bagging`                   | Train bagged models                              |
| `ensemble_models`           | Choose & train models interactively              |
| `process_ensemble`          | Combine predictions from multiple models         |

## 🎯 Bagging Example
```r
set.seed(123)
X_train <- as.data.frame(matrix(rnorm(200), nrow = 100))
y_train <- rnorm(100)

bag <- bagging(
  X = X_train,
  y = y_train,
  model_type = "ridge",
  n_models = 5,
  lambda = 0.1
)

str(bag)
```
## 🧠 Ensemble Example
```r
# Interactive (console prompts)
results <- ensemble_models(X_train, y_train)

# Non-interactive (advanced)
# results <- process_ensemble(X_train, y_train, model_specs, threshold = 0.5)
```
## 📄 Vignette
Open the full vignette:
```r 
browseVignettes("simpleEnsembleGroup10")
```
## 📁 Package Structure
```
simpleEnsembleGroup10/
│── R/
│   ├── preprocessing.R
│   ├── simple_regression.R
│   ├── ridge_regression.R
│   ├── lasso_regression.R
│   ├── elasticnet_regression.R
│   ├── random_forest.R
│   ├── bagging.R
│   ├── ensemble_models.R
│── man/
│── DESCRIPTION
│── NAMESPACE
│── README.md
│── vignettes/
│   ├── introduction.Rmd
│── LICENSE
```
## 📜 License
This project is licensed under the **MIT License** - see the [LICENSE](https://opensource.org/licenses/MIT) file for details.

