# ML Theory Interview Questions

> Top 50 questions with concise answers. Covers most ML engineer / data scientist interviews.

---

## Fundamentals

**Q1. What is the bias-variance tradeoff?**
Bias = error from wrong assumptions (underfitting). Variance = error from sensitivity to training data noise (overfitting). Increasing model complexity reduces bias but increases variance. Goal: find the sweet spot where total error is minimised.

**Q2. What is overfitting? How do you prevent it?**
Model learns noise in training data, fails on unseen data. Prevention: regularisation (L1/L2), dropout, early stopping, more data, cross-validation, simpler model.

**Q3. What is the curse of dimensionality?**
As dimensions increase, data becomes sparse — distances become meaningless, models need exponentially more data to generalise. Solution: feature selection, PCA, regularisation.

**Q4. Explain cross-validation. Why is it better than a single train/test split?**
Split data into K folds. Train on K-1, test on 1, rotate K times. Average performance gives a more reliable estimate than a single split, especially for small datasets.

**Q5. What is data leakage? Give an example.**
When information from outside the training set contaminates the model. Example: imputing missing values using the full dataset mean (including test data) before splitting. Fix: fit preprocessing only on training data.

---

## Algorithms

**Q6. When would you use XGBoost vs Random Forest?**
XGBoost: sequential boosting, better accuracy, more hyperparameters, slower. Random Forest: parallel bagging, less tuning, faster, good baseline. In practice, try RF first for baseline, then XGBoost for final model.

**Q7. How does gradient boosting work?**
Sequentially train trees, each correcting residual errors of the previous ensemble. New tree fitted on negative gradient of the loss function. Prediction = sum of all tree outputs × learning rate.

**Q8. How does SVM find the decision boundary?**
Maximises the margin between classes (distance between support vectors of each class). Uses kernel trick to handle non-linear boundaries. C parameter controls misclassification tolerance.

**Q9. Explain the Naive Bayes assumption. Why does it work despite being wrong?**
Assumes all features are conditionally independent given the class. This is almost always false. It works because the ranking of probabilities is usually correct even if magnitudes are off — sufficient for classification.

**Q10. What is logistic regression? Is it a classification or regression algorithm?**
Classification. Uses sigmoid function to output P(y=1|x) ∈ (0,1). Decision boundary is linear. Despite the name, it's a classifier — "regression" refers to the logistic regression function used.

---

## Model Evaluation

**Q11. When should you use precision vs recall?**
Precision: when false positives are costly (e.g., spam filter — don't want to miss real emails). Recall: when false negatives are costly (e.g., cancer screening — don't want to miss a case).

**Q12. What is AUC-ROC? What does an AUC of 0.5 mean?**
AUC = Area Under the ROC curve (TPR vs FPR across all thresholds). AUC=1.0: perfect. AUC=0.5: random classifier (diagonal line). Threshold-independent model comparison metric.

**Q13. How do you handle class imbalance?**
- `class_weight='balanced'` in sklearn
- SMOTE / ADASYN (oversampling minority)
- Undersampling majority
- Threshold tuning (lower threshold for minority class)
- Use precision-recall curve instead of ROC
- Collect more minority data

**Q14. What's the difference between Type I and Type II errors?**
Type I (False Positive): reject true null hypothesis. Type II (False Negative): fail to reject false null hypothesis. In ML: FP = predicted positive, actually negative; FN = predicted negative, actually positive.

**Q15. What is k-fold cross-validation and how many folds should you use?**
K=5 or K=10 are standard. K=10 gives more reliable estimate but slower. K=N (LOOCV) is most thorough but computationally expensive. For small datasets, use higher K.

---

## Feature Engineering and Preprocessing

**Q16. Why do we normalise/standardise features?**
Algorithms that use distance (KNN, SVM) or gradients (neural nets, logistic regression) are sensitive to feature scale. Standardisation ensures equal contribution. Tree-based models don't need it.

**Q17. How do you handle missing data?**
- Drop rows if < 5% missing
- Mean/median imputation (numeric), mode (categorical)
- KNN imputer for correlated features
- Add indicator variable for missingness
- Model-based imputation (IterativeImputer)
- Never impute test data using test statistics

**Q18. What is target encoding? What's the risk?**
Replace categorical value with mean of target for that category. Risk: data leakage if done before splitting, overfitting for rare categories. Fix: use leave-one-out encoding or add noise.

**Q19. Explain PCA. When would you use it?**
Finds directions of maximum variance (eigenvectors of covariance matrix), projects data onto top-K components. Use for: visualisation, removing correlated features, speeding up models. Limitation: linear only, components lose interpretability.

**Q20. What is feature selection? What are the three categories of methods?**
Filter (correlation, chi-square, mutual info — fast, model-agnostic), Wrapper (RFE — trains multiple models, expensive), Embedded (Lasso coefficients, tree importance — fast + model-specific).

---

## Regularisation

**Q21. What is L1 vs L2 regularisation?**
L1 (Lasso): adds λΣ|w| to loss → promotes sparsity (weights go to zero), automatic feature selection. L2 (Ridge): adds λΣw² → shrinks weights toward zero, keeps all features. ElasticNet: both.

**Q22. What is dropout? How does it prevent overfitting?**
Randomly zeroes out neurons during training with probability p. Forces the network to learn redundant representations. Acts as an ensemble of many different architectures.

**Q23. What is early stopping?**
Monitor validation loss. Stop training when it stops improving (patience=N epochs without improvement). Restore weights from best epoch. Simple and effective regularisation.

---

## Ensemble Methods

**Q24. What is the difference between bagging and boosting?**
Bagging: train models in parallel on bootstrap samples, aggregate predictions (reduces variance). Boosting: train models sequentially, each corrects previous errors (reduces bias). Random Forest = bagging. XGBoost = boosting.

**Q25. What is stacking?**
Train base models on data, use their predictions as features for a meta-learner. Meta-learner learns how to combine base model outputs. Usually outperforms individual base models.

---

## Clustering

**Q26. How does K-Means work? What are its limitations?**
Assign each point to nearest centroid, update centroids to cluster mean, repeat until convergence. Limitations: requires choosing K, assumes spherical clusters, sensitive to outliers and initialisation.

**Q27. How do you choose K in K-Means?**
Elbow method: plot inertia vs K, find the "elbow". Silhouette score: average distance to own cluster vs nearest other cluster — higher is better (max 1.0). Domain knowledge.

**Q28. What is DBSCAN? When is it better than K-Means?**
Density-based: groups points within epsilon radius, marks sparse points as noise. Better than K-Means for: arbitrary-shaped clusters, unknown K, noisy data. Worse for: varying density clusters.

---

## Regression

**Q29. What are the assumptions of linear regression?**
Linearity (X and y have linear relationship), independence (no autocorrelation), homoscedasticity (constant variance of residuals), normality of residuals, no multicollinearity.

**Q30. What is R² and what are its limitations?**
Proportion of variance in y explained by X. Ranges 0–1 (higher = better). Limitation: always increases with more features. Use Adjusted R² which penalises unnecessary features.

---

## Practical Questions

**Q31. How would you approach a new ML problem?**
1. Understand the business objective → define ML task
2. EDA → understand data quality, distributions, relationships
3. Baseline model (simplest possible)
4. Feature engineering
5. Model selection + cross-validation
6. Hyperparameter tuning
7. Error analysis → iterate
8. Deploy + monitor

**Q32. How do you detect and handle outliers?**
Detection: IQR method (Q1-1.5*IQR, Q3+1.5*IQR), z-score > 3, box plots, isolation forest. Treatment: cap/winsorise, remove if data entry error, transform (log), use robust models.

**Q33. What is A/B testing in the context of ML?**
Deploy two model versions simultaneously, split traffic (e.g., 90/10). Compare performance metrics on real users. Determine statistical significance before promoting the winner.

**Q34. How do you debug a model that performs well on training but poorly on test?**
Overfitting → reduce model complexity, add regularisation, get more data, use dropout, cross-validate. Also check for data leakage, distribution shift between train/test.

**Q35. Walk me through deploying an ML model to production.**
1. Pickle/serialize model
2. Wrap in FastAPI endpoint with input validation (Pydantic)
3. Write unit tests for the API
4. Containerise with Docker
5. Push to container registry
6. Deploy on cloud (Cloud Run / SageMaker)
7. Set up monitoring (drift detection, latency, error rate)
8. Set up CI/CD pipeline

---

*See also: [Python Questions](python_questions.md) | [Deep Learning Questions](dl_questions.md) | [GenAI Questions](genai_questions.md)*
