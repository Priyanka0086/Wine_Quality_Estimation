**Wine Quality Estimation**

Predicting the quality score of a wine from its physicochemical properties using machine learning.

**Overview**

Wine quality is usually judged by human tasters, which takes time and can be subjective. This project trains a model to estimate the quality score from laboratory measurements.

**Dataset**

Wine Quality dataset from the UCI Machine Learning Repository (Cortez et al., 2009).

Samples: 1,599 red and 4,898 white wines
Input features (11): fixed acidity, volatile acidity, citric acid, residual sugar, chlorides, free sulfur dioxide, total sulfur dioxide, density, pH, sulphates, alcohol
Target: quality score on a scale of 0 to 10

**Approach**
1.Load and clean the data
2.Explore feature distributions and correlations
3.Scale features and split into training and test sets
4.Train and compare models (for example, Linear Regression, Random Forest, SVR)
5.Evaluate on the test set
