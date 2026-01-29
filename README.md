# Exploring Machine Learning Models Beyond Linear Models

This repository is focused on **experimenting with and comparing different machine learning models beyond linear approaches**, while observing and analyzing the **performance metrics across multiple datasets**.

##  Objective

- Explore **non-linear and probabilistic ML models**
- Understand how different models behave on **different types of datasets**
- Compare models using appropriate **evaluation metrics**
- Build intuition about **model–data compatibility**, rather than applying a single model to all problems

This repository is intended for **learning, experimentation, and analysis**, not for production use.

##  Models Explored

Both **classification** and **regression** models will be explored, including (but not limited to):

- **k-Nearest Neighbors (k-NN)**
  - Classifier
  - Regressor
- **Naive Bayes**
  - Gaussian Naive Bayes
  - Multinomial Naive Bayes (where applicable)
- **Decision Trees**
  - Classifier
  - Regressor
- **Support Vector Machines (SVM)**
  - Support Vector Classifier (SVC)
  - Support Vector Regressor (SVR)

Additional models may be added as learning progresses.

##  Datasets

- Multiple datasets will be used
- Datasets are chosen **based on suitability for the model**
- All datasets are **freely available**, such as:
  - Public datasets from libraries (e.g., scikit-learn)
  - Open datasets from online repositories (e.g., UCI, Kaggle where applicable)

Each experiment will clearly mention:
- Dataset source
- Task type (classification / regression)
- Feature and target description

##  Evaluation Metrics

Depending on the problem type, appropriate metrics will be used:

### Classification
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### Regression
- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)
- R² Score

Metrics are reported to **compare models across datasets**, not to optimize for leaderboard performance.


##  Notes

- Emphasis is placed on **understanding model behavior**
- Hyperparameters may be tuned experimentally
- Results and observations may differ across datasets
- Code clarity and interpretability are prioritized over brevity

##  Disclaimer

This repository is meant for **educational and exploratory purposes**.  
Results should not be treated as benchmarks or state-of-the-art comparisons.

##  References

- Scikit-learn Documentation  
- UCI Machine Learning Repository  
- Original research papers and standard ML textbooks (as referenced in code or notebooks)
