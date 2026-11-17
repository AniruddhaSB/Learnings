# Machine Learning Interview Questions and Answers

## References:
1. Top 30 Machine Learning Interview Questions 2025 | ML Interview Questions And Answers | Intellipaat - **Youtube video - 1.5 hours** - https://www.youtube.com/watch?v=9jaURNOC6vY&t=3986s

---

# Part 1: Core Concepts & Paradigms

## 1. What is the difference between Artificial Intelligence, Machine Learning, and Deep Learning?
* **Artificial Intelligence (AI):** The `broadest umbrella` term referring to any technique that enables computers to mimic human intelligence (e.g., rule-based systems, search algorithms, ML).
* **Machine Learning (ML):** A subset of AI that gives systems the ability to automatically learn and improve from experience (data) `without being explicitly programmed` for every rule.
* **Deep Learning (DL):** A specialized subset of ML inspired by the structure of the `human brain`, utilizing multi-layered `artificial neural networks` to learn complex patterns from vast amounts of unstructured data (like images, audio, and text).
![ai_ml_dl](ai_ml_dl.png)

## 2. Explain the difference between Supervised, Unsupervised, and Reinforcement Learning.
* **Supervised Learning:** The model is trained on a `labeled dataset` (input-output pairs). The goal is to `learn a mapping function` from inputs $X$ to outputs $Y$. *Examples: Linear Regression, Random Forest.*
* **Unsupervised Learning:** The model is given `unlabeled data` and must `find hidden patterns`, structures, or groupings on its own. *Examples: K-Means Clustering, Principal Component Analysis (PCA).*
* **Reinforcement Learning (RL):** An agent `learns to make sequential decisions by interacting with an environment`, receiving rewards for desirable actions and penalties for undesirable ones. *Examples: Q-Learning, Deep Q-Networks (DQN).*
![supervised_unsupervised_reinforcement_learning](sup_unsup_rl.png)


## 3. What is the Bias-Variance Tradeoff?
The Bias-Variance Tradeoff is the balance between two sources of error that affect a model's ability to generalize beyond the training data:

#### `High Bias = Underfitting`
- Overly simplistic model
- No focus on relevant relations between features and target outputs
- Poor performance on both training and testing data.
- As it doesn't learn complex relationship between input and output, change in data (important features) doesn't affect it.
#### `High Variance = Overfitting`
- Complex Model
- Too well trained, learns the random noise in training data as well.
- Very good performance on training data and poor performance on test data.
- very sensitive to change in input data/feature values.

#### `Bias-Variance Tradeoff`
- Bias and Variance are inversely proportional, i.e. - when one increases other decreases, and vice versa.
- Increasing model complexity typically decreases bias but increases variance, and vice versa. 
- The goal is to find the sweet spot that minimizes total error.

$$\text{Total Error} = \text{Bias}^2 + \text{Variance} + \text{Irreducible Error}$$

#### `Example`
- Binary classification proble with say 8 features.
- If we build a shallow decision tree with max_depth of 1 
  - overly simplified model.
  - High bias and hence underfitting leading to poor performance.
- If we build very deep, unpruned decision tree
  - Too complex model, and so learns very well (even the noise in training data)
  - HIgh variance and hence overfitting leading to very good performance on training data and poor performance on new/unseen/test data.


![underfit_goodfit_overfit](under_good_over_fit.png)

## 4. How do you detect and prevent Overfitting?
* **Detection:** Overfitting occurs when the model performs exceptionally well on the training dataset (very low training error) but poorly on the validation/test dataset (high generalization error).
* **Prevention Techniques:**
  * **Cross-Validation:** Use $k$-fold cross-validation to ensure the model generalizes across different subsets of data.
  * **Regularization:** Add a penalty term to the loss function (e.g., $L_1$ or $L_2$) to discourage overly complex models.
  * **Simplifying the Model:** Reduce the number of features, prune decision trees, or reduce the number of parameters/layers in a neural network.
  * **More Training Data:** Increasing the size and diversity of the training set makes it harder for the model to memorize noise.
  * **Early Stopping & Dropout:** Specific to iterative models and neural networks.

## 5. What is the difference between Classification and Regression?

| Dimension | Classification | Regression |
| :--- | :--- | :--- |
| **Learning Type** | Supervised Learning | Supervised Learning |
| **Target Variable** | Discrete categorical labels or classes | Continuous numerical quantities |
| **Core Objective** | Assign an input to a predefined category (find a decision boundary) | Predict a specific numeric value (fit a function/curve to the data) |
| **Output Format** | Class labels (e.g., `0` or `1`, `"Cat"` or `"Dog"`) or class probabilities | Real numbers (e.g., `$350,000`, `28.5°C`, `42.7`) |
| **Common Algorithms** | • Logistic Regression<br>• Support Vector Machines (SVM)<br>• Naive Bayes<br>• Decision Trees / Random Forest<br>• k-Nearest Neighbors (k-NN)<br>• Neural Networks (Softmax/Sigmoid output) | • Linear Regression<br>• Ridge / Lasso / ElasticNet<br>• Support Vector Regression (SVR)<br>• Decision Tree / Random Forest Regressor<br>• Gradient Boosting (XGBoost, LightGBM)<br>• Neural Networks (Linear output) |
| **Evaluation Metrics** | • Accuracy, Precision, Recall, F1-Score<br>• ROC-AUC, PR-AUC<br>• Log-Loss (Cross-Entropy)<br>• Confusion Matrix | • Mean Squared Error (MSE)<br>• Root Mean Squared Error (RMSE)<br>• Mean Absolute Error (MAE)<br>• $R^2$ (Coefficient of Determination) |
| **Real-World Examples** | • Spam vs. Not Spam email detection<br>• Handwritten digit recognition (`0` through `9`)<br>• Medical diagnosis (Disease vs. Healthy)<br>• Fraud detection | • Predicting house prices<br>• Forecasting daily temperature<br>• Estimating stock prices or sales revenue<br>• Predicting customer lifetime value (CLV) |

---

# Part 2: Data Preprocessing & Feature Engineering

## 1. How do you handle missing or corrupted data in a dataset?

1. **Deletion:** 
    * `Remove rows` with missing values
    * `Drop entire columns` if a feature is mostly empty. 
    * Data is costly to collect / gather, so try and `avoid dropping` the missing values. `Better try and impute`.
    * `DO DELETE` ONLY IF missingness represents a very `small fraction of the data`.

2. **Imputation:**
   * *Numerical:* Replace continuous missing values with 
      * `mean` - In case of normally distributed values with low standard deviation, 
      * `median` - In cases when variance (range of values) is large OR values has outliers, 
      * use `model-based imputation` (like KNN Imputer or MICE).

   * *Categorical:* Replace descrate missing values with
      * `mode` (most frequent category) or 
      * create a dedicated `"Missing"/"Unknown" category`.

3. **Tree-based Models:** Use algorithms like XGBoost or LightGBM that `natively handle missing values` during split finding.

## 2. Explain Feature Scaling: Normalization vs. Standardization.

Feature scaling `ensures that features on larger scales do not disproportionately influence` distance-based or gradient-based algorithms.

* **Normalization (Min-Max Scaling):** 
  * Rescales features to a `fixed range, usually `$[0, 1]$. 
  * Useful when data does not follow a Gaussian distribution (e.g., image pixel intensities).
  * It is sensitive to outliers, so treat outliers first then scale.
  * Formula - 
  $$X_{\text{norm}} = \frac{X - X_{\min}}{X_{\max} - X_{\min}}$$
  * Example - If below data is not scaled salary (large values) will have unfair influence on the output / target variable as compared to smaller value of age. o we need to scale.

| Employee ID | Age (Years) | Annual Salary (₹) | Scaled Age (0 to 1) | Scaled Salary (0 to 1) |
| :--- | :--- | :--- | :--- | :--- |
| **1** | 22 | ₹4,20,000 | 0.00 *(Min)* | 0.00 *(Min)* |
| **2** | 24 | ₹4,50,000 | 0.08 | 0.03 |
| **3** | 29 | ₹7,20,000 | 0.28 | 0.31 |
| **4** | 35 | ₹9,80,000 | 0.52 | 0.58 |
| **5** | 42 | ₹12,50,000 | 0.80 | 0.86 |
| **6** | 46 | ₹13,50,000 | 0.96 | 0.97 |
| **7** | 47 | ₹13,80,000 | 1.00 *(Max)* | 1.00 *(Max)* |

* **Standardization (Z-score Normalization):** 
  * `Centers the data around a mean` ($\mu$) of $0$ with a standard deviation ($\sigma$) of $1$. 
  * Less sensitive to outliers than Min-Max scaling 
  * preferred for algorithms assuming Gaussian distributions (e.g., Linear/Logistic Regression, SVM, PCA).
  $$X_{\text{std}} = \frac{X - \mu}{\sigma}$$
  
* **Example:**
  * Min Age = 22 => 0 in Min-Max scaling
  * Max Age = 47 => 1 in Min-Max scaling
  * Min Salary = ₹4,20,000 => 0 in Min-Max scaling
  * Max Salary = ₹13,80,000 => 1 in Min-Max scaling
  * For Age - 
    * Mean ($\mu$) = (22+24+29+35+42+46+47) / 7 = 35 and 
    * Standard deviation ($\sigma$) = 
      | Data Value ($x$) | Deviation ($x - 35$) | Squared Deviation $(x - 35)^2$ |
      | :--- | :--- | :--- |
      | **22** | $22 - 35 = -13$ | $(-13)^2 = \mathbf{169}$ |
      | **24** | $24 - 35 = -11$ | $(-11)^2 = \mathbf{121}$ |
      | **29** | $29 - 35 = -6$ | $(-6)^2 = \mathbf{36}$ |
      | **35** | $35 - 35 = 0$ | $(0)^2 = \mathbf{0}$ |
      | **42** | $42 - 35 = 7$ | $(7)^2 = \mathbf{49}$ |
      | **46** | $46 - 35 = 11$ | $(11)^2 = \mathbf{121}$ |
      | **47** | $47 - 35 = 12$ | $(12)^2 = \mathbf{144}$ |

      Sum of Squared Deviation = 169+121+36+0+49+121+144 = 640

      $$\text{Standard Deviation} = \sqrt{\frac{\text{Sum of Squared Deviations}}{\text{Number of Samples} - 1}}$$

      $$\text{Standard Deviation} = \sqrt{\frac{\text{640}}{\text{7} - 1}}$$

      Standard Deviation = 10.33

      Standard Deviation = Root of (Sum of Squared deviation) / (number of samples - 1)
  * For Salary - 
    * Mean ($\mu$) = $₹9,35,714$ and 
    * Standard deviation ($\sigma$) = $₹3,69,898$
  * So finally we get scaled dataset as below - 

| Employee ID | Age (Years) | Annual Salary (₹) | Min-Max Age | Min-Max Salary | Z-Score Age | Z-Score Salary |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | 22 | ₹4,20,000 | `0.00` | `0.00` | `-1.42` | `-1.39` |
| **2** | 24 | ₹4,50,000 | `0.08` | `0.03` | `-1.20` | `-1.31` |
| **3** | 29 | ₹7,20,000 | `0.28` | `0.31` | `-0.65` | `-0.58` |
| **4** | 35 | ₹9,80,000 | `0.52` | `0.58` | `0.00` | `0.12` |
| **5** | 42 | ₹12,50,000 | `0.80` | `0.86` | `0.76` | `0.85` |
| **6** | 46 | ₹13,50,000 | `0.96` | `0.97` | `1.20` | `1.12` |
| **7** | 47 | ₹13,80,000 | `1.00` | `1.00` | `1.31` | `1.20` |

## 3. What is the Curse of Dimensionality, and how do you mitigate it?

* **Definition:** 
  * As the number of `features (dimensions) increases`, the volume of the `feature space grows` exponentially. 
  * Consequently, the available `data becomes sparse` 
  * distance metrics `lose their meaningfulness` (all points appear equidistant).
  * As a result models become highly `prone to overfitting`.

* **Mitigation:**
  * **Feature Selection:** `Removing irrelevant or redundant features` (using Recursive Feature Elimination, Lasso, or mutual information). <br/>E.g. Weight in kg and Weight in lbs is a redundant data. 1 pound (lbs) = 0.45 KG so use only 1 as a feature and drop the other.

  * **Dimensionality Reduction:** `Projecting data into a lower-dimensional space` using techniques like **PCA** (Principal Component Analysis), **t-SNE**(t-Distributed Stochastic Neighbor Embedding), or **UMAP**.

## 4. Explain One-Hot Encoding vs. Label Encoding.

* **Label Encoding:** 
  * Assigns a `unique integer to each category` (e.g., `poor = 0`, `good = 1`, `excellent = 2`). 
  * `Best suited for ordinal data` where a natural rank order exists (e.g., `Low < Medium < High`). 
  * `Using it on nominal data` (no naturla order like product colour Red, Blue or Black) `can mislead linear models` into assuming an artificial mathematical hierarchy.

* **One-Hot Encoding:** 
  * Creates a new binary column ($0$ or $1$) for each unique category. 
  * `Best suited for nominal data` with no inherent order.
  * it can cause high dimensionality if a feature has high cardinality.

## 5. How do you handle imbalanced datasets in classification?

When one class significantly outnumbers another (e.g., 99% non-fraud, 1% fraud):

* **Resampling Techniques:**
  * *`Oversampling:`* Duplicate minority class examples or generate synthetic ones using **SMOTE** (Synthetic Minority Over-sampling Technique).
  * *`Undersampling:`* Randomly remove instances from the majority class.

* **Algorithmic Adjustments:** Use class weights (`class_weight='balanced'`) to penalize misclassifications of the minority class more heavily during training.

* **Appropriate Metrics:** Avoid Accuracy; instead, evaluate using **Precision, Recall, F1-Score, ROC-AUC**, or **Precision-Recall AUC (PR-AUC)**.

## 6. What are different types of categorical variables?

Categorical variables represent qualitative data that can be divided into distinct groups or categories. Below is a comparison of the main types used in statistics and machine learning:

| Type | Definition | Has Order? | Examples | Common Encoding Methods |
| :--- | :--- | :--- | :--- | :--- |
| **Nominal** | Categories with no intrinsic ranking, order, or numerical value. | No | Eye color (Blue, Green), Country (India, USA), Marital status | One-Hot Encoding, Frequency Encoding, Target Encoding |
| **Ordinal** | Categories with a clear, meaningful order or ranking, though the intervals between ranks are not equal or quantifiable. | Yes | Education level (High School, Bachelor's, Master's), T-shirt size (S, M, L, XL), Customer satisfaction (Low, Medium, High) | Ordinal Encoding (Integer mapping: 0, 1, 2) |
| **Binary (Dichotomous)** | A special case of nominal or ordinal variables that has strictly two mutually exclusive categories. | Optional (Usually No) | Yes/No, True/False, Pass/Fail, Spam/Not Spam | Label Encoding (0 and 1) |
| **Cyclical** | Ordered categories that repeat in a continuous loop or cycle, where the end wraps back around to the beginning. | Yes (Circular) | Days of the week (Mon–Sun), Months (Jan–Dec), Compass directions (N, E, S, W) | Cyclical Encoding (Sine and Cosine transformations) |
| **High-Cardinality** | Nominal or ordinal variables containing a very large number of unique categories (often dozens to thousands). | Usually No | ZIP/Postal codes, User IDs, Product SKUs, City names | Target Encoding, Hash Encoding, Entity Embeddings |

---

# Part 3: Supervised Learning Algorithms

## 1. Explain $L_1$ (Lasso) and $L_2$ (Ridge) Regularization.

* Regularization `adds a penalty` term to the loss function to shrink model coefficients and `prevent overfitting`
* Basic Idea: 
  * Models assign weights to each feature to predict the outcome/label. 
  * Regularization try to adjust these weights to make model more generalized / stable by reducing overfitting.

* **$L_1$ Regularization (Lasso):** 
  * It tends to `shrink the coefficients of less important features` all the way to zero.
  * Effectively performing automatic feature selection.
  * This help reduce overfitting.

* **$L_2$ Regularization (Ridge):** 
  * It `shrinks coefficients evenly (normalize)` toward zero without making them exactly zero.
  * It is especially useful when features are correlated (multicollinearity).

## 2. Compare Bagging (Random Forest) and Boosting (XGBoost/Gradient Boosting).

| Dimension | Bagging (Bootstrap Aggregating) | Boosting |
| :--- | :--- | :--- |
| **Core Concept** | **Trains multiple independent weak learners** on random subsets of data and aggregates their outputs. | **Trains weak learners sequentially**, where each new model focuses on correcting the errors of its predecessors. |
| **Training Architecture** | **Parallel** (models are built independently and simultaneously). | **Sequential** (each model depends on the errors/residuals of the previous model). |
| **Primary Goal** | **Reduce Variance** (prevents overfitting in high-variance models). | **Reduce Bias** (converts weak, underfitting learners into a strong learner). |
| **Data Sampling Strategy** | **Bootstrap sampling** (random subsets sampled *with replacement*); every sample has an equal chance of selection. | Uses the full dataset, re-weighting misclassified instances (AdaBoost) or fitting directly to negative gradients/residuals (Gradient Boosting). |
| **Base Learner Characteristics** | Typically **deep, unpruned trees** (low bias, high variance) whose individual variance cancels out when averaged. | Typically **shallow trees / decision stumps** (high bias, low variance) that incrementally improve accuracy. |
| **Prediction Aggregation** | **Equal weight** across all models: majority voting (classification) or simple averaging (regression). | **Weighted combination**: models are weighted based on their performance or scaled by a learning rate ($\eta$). |
| **Overfitting Risk** | **Low.** Adding more trees stabilizes variance and rarely causes overfitting. | **Higher.** Adding too many sequential estimators or setting a high learning rate can overfit to noise. |
| **Sensitivity to Outliers / Noise** | **Low.** Outliers only appear in some bootstrap samples and are diluted during averaging/voting. | **High.** Outliers generate large residuals/errors, forcing subsequent models to focus heavily on them. |
| **Key Algorithms** | • Bagged Decision Trees<br>• **Random Forest** (adds random feature subsampling at each split)<br>• Extra Trees (Extremely Randomized Trees) | • AdaBoost<br>• Gradient Boosting Machines (GBM)<br>• **XGBoost**, **LightGBM**, **CatBoost** |


## 3. What is a Support Vector Machine (SVM) and what is the "Kernel Trick"?

* **SVM:** A supervised algorithm that finds the optimal hyperplane that maximizes the margin (distance) between the nearest data points of different classes (called **support vectors**).
* **Kernel Trick:** When data is not linearly separable in its original space, kernel functions (like RBF/Gaussian or Polynomial) compute the dot products of data points in a higher-dimensional feature space *without explicitly transforming the coordinates*, making non-linear separation computationally efficient.

## 4. Why is Naive Bayes called "Naive"?
It is called "naive" because it makes the strong, simplifying assumption that **all features are conditionally independent of one another** given the class label:
$$P(x_1, x_2, \dots, x_n \mid y) = \prod_{i=1}^{n} P(x_i \mid y)$$
Although this assumption rarely holds true in real-world data, Naive Bayes performs remarkably well in practice, especially for high-dimensional text classification tasks like spam filtering.

## 5. Explain the K-Nearest Neighbors (KNN) algorithm and how to choose $K$.

* **Mechanism:** KNN is a non-parametric, lazy learning algorithm. To classify a new point, it calculates the distance (e.g., Euclidean or Manhattan) to all training points, identifies the $K$ closest neighbors, and assigns the majority class (or average value for regression).

* **Choosing $K$:** 
  * A very small $K$ (e.g., $K=1$) captures noise and leads to **overfitting** (high variance).
  * A very large $K$ oversmooths decision boundaries and leads to **underfitting** (high bias).
  * Typically, an odd number is chosen for binary classification to avoid ties, and the optimal $K$ is found via **cross-validation**.

---

# Part 4: Unsupervised Learning

## 1. How does K-Means Clustering work, and how do you determine the optimal number of clusters ($K$)?
* **Algorithm Steps:**
  1. Randomly initialize $K$ centroids.
  2. Assign each data point to its nearest centroid (usually using Euclidean distance).
  3. Recalculate each centroid as the mean of all points assigned to that cluster.
  4. Repeat steps 2 and 3 until centroids no longer move significantly.
* **Choosing $K$:**
  * **Elbow Method:** Plot the Within-Cluster Sum of Squares (WCSS) against different values of $K$ and look for the "elbow" point where the rate of decrease sharply slows down.
  * **Silhouette Score:** Measures how similar a point is to its own cluster compared to other clusters (ranges from $-1$ to $+1$; higher is better).

### 2. What is Principal Component Analysis (PCA)?

* PCA is an unsupervised linear `dimensionality reduction technique.` 
* It transforms correlated features into a smaller set of uncorrelated variables (features) called **Principal Components (PCs)**. 
* The first PC captures the maximum possible variance in the data.
* Each subsequent PC captures the highest remaining variance while remaining orthogonal (perpendicular) to all preceding components.
* Mathematically, this is achieved by computing the eigenvectors and eigenvalues of the data's covariance matrix.

---

# Part 5: Model Evaluation & Validation

## 1. Explain Confusion Matrix metrics: Accuracy, Precision, Recall, and F1-Score.

* A **Confusion Matrix** is a grid that compares actual values against a model's predicted values.

```text
                      Predicted: Positive      Predicted: Negative
Actual: True          True Positive (TP)       False Negative (FN)
Actual: False         False Positive (FP)      True Negative (TN)
```

* `Example Scenario (total 100 emails with 30 spam)`

  Below is observed confusion matrics for the model built.

    | | **Predicted: Spam** | **Predicted: Not Spam** |
    | :--- | :---: | :---: |
    | **Actual: Spam** | **TP = 25** | **FN = 5** |
    | **Actual: Not Spam** | **FP = 10** | **TN = 60** |

* `The 4 Core Outcomes`
  * **True Positive (TP):** The model predicted "Yes" (Spam), and it was actually "Yes". In this cae **25**
  * **True Negative (TN):** The model predicted "No" (Not Spam), and it was actually "No". In this cae **60**
  * **False Positive (FP):** The model predicted "Yes" (Spam), but it was actually "No" (Type I Error). In this cae **10**
  * **False Negative (FN):** The model predicted "No" (Not Spam), but it was actually "Yes" (Type II Error). In this cae **5**

* `Core Evaluation Metrics`

  * **`Accuracy`**
    * **What it means:** Out of all predictions made, how many were right?
    * **Formula:**
      $$\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}$$
    * **Calculation:**
      $$\frac{25 + 60}{100} = \frac{85}{100} = \mathbf{85\%}$$
    * **When to use:** Best when classes are balanced (roughly equal numbers of Yes and No).

  * **`Precision`**
    * **What it means:** Out of everything the model *predicted* as positive, how many were actually positive? (Focuses on minimizing False Positives).
    * **Formula:**
      $$\text{Precision} = \frac{TP}{TP + FP}$$
    * **Calculation:**
      $$\frac{25}{25 + 10} = \frac{25}{35} \approx \mathbf{71.4\%}$$
    * **When to use:** When False Positives are costly (e.g., flagging an important work email as spam / flagging legitimate transaction as fraud).

  * **`Recall (Sensitivity)`**
    * **What it means:** Out of all *actual* positive cases in the data, how many did the model catch? (Focuses on minimizing False Negatives).
    * **Formula:**
      $$\text{Recall} = \frac{TP}{TP + FN}$$
    * **Calculation:**
      $$\frac{25}{25 + 5} = \frac{25}{30} \approx \mathbf{83.3\%}$$
    * **When to use:** When False Negatives are dangerous (e.g., missing a cancer diagnosis).

  * **`F1 Score`**
    * **What it means:** The harmonic mean of Precision and Recall. It provides a single balanced score when there is an uneven class distribution.
    * **Formula:**
      $$\text{F1 Score} = 2 \times \frac{\text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}}$$
    * **Calculation:**
      $$2 \times \frac{0.714 \times 0.833}{0.714 + 0.833} \approx \mathbf{76.9\%}$$
    * **When to use:** When you need a balance between Precision and Recall, especially on imbalanced datasets.

  * **`Another example`**
  ![alt text](confusion_matrix.png)

## 2. What is the ROC Curve and what does AUC represent?
* **ROC (Receiver Operating Characteristic) Curve:** 
  * A plot of the **True Positive Rate (Recall)** against the **False Positive Rate** 

* **AUC (Area Under the Curve):** 
  * `Summarizes the ROC curve into a single value between $0$ and $1$.` 
  * An AUC of $0.5$ represents random guessing, while $1.0$ represents a perfect classifier. 

## 3. What is K-Fold Cross-Validation?

* The entire dataset is split into $K$ equal folds. 
* The model is trained $K$ times. 
* Each time using $K-1$ folds for training and the remaining $1$ fold for validation. 
* The final score is the average across all $K$ runs.
* Kind of ensamble - do not rely on single train-test spit but use different train, test data over multiple iterations to better generalize the model and reduce overfitting risk.
* It help make model more generalized / stable for new/unseen data. 
  ![alt text](k_fold_cross_val.png)

## 4. Explain Type I and Type II errors in hypothesis testing and ML.
* **Type I Error (False Positive):** 
  * Rejecting a true null hypothesis. 
  * In ML, predicting a positive outcome when the ground truth is negative 
  * e.g. flagging a legitimate transaction as fraud.
* **Type II Error (False Negative):** 
  * Failing to reject a false null hypothesis. 
  * In ML, predicting a negative outcome when the ground truth is positive 
  * e.g. failing to detect a fraudulent transaction).

---

# Part 6: Deep Learning & Advanced Topics

## 1. Why do Neural Networks need non-linear Activation Functions?
* Without non-linear activation functions (like **ReLU, Sigmoid, or Tanh**), a multi-layer neural network is mathematically equivalent to a single-layer linear model, because a linear combination of linear functions is still just a linear function. 
* Non-linear activations `allow neural networks to approximate complex, non-linear decision boundaries` and functions.

## 2. What is Backpropagation?
* Backpropagation is the core algorithm used to train artificial neural networks. 
* After a **forward pass** computes the network's predictions and calculates the loss, backpropagation applies the **chain rule of calculus** backward from the output layer to the input layer to compute the gradient of the loss function with respect to every weight and bias in the network.

## 3. What is Transfer Learning?
* Transfer Learning is a technique where a `model trained on a large, general-purpose dataset` (e.g., ImageNet for vision, or large text corpora for LLMs) `is reused as the starting point for a second, related task.` 
* Instead of training from scratch, you freeze the early feature-extraction layers and `fine-tune` the final layers `on your smaller, domain-specific dataset`
* It `helpt to save massive compute time (cost)` and improving accuracy when data is limited.

## 4. What is Model Drift Vs Data Drift in production ML models?

* **Data drift** and **model drift** are two common reasons machine learning systems lose accuracy after deployment. 
* They represent different types of changes in production environments.

* **`Data Drift`**
  * **Definition:** A change in the statistical distribution of input features ($P(X)$) compared to the data the model saw during training. <br/>  The model's internal logic remains valid, but the incoming data looks different.
  * **Root Cause:** External shifts in user behavior, changes in upstream data pipelines, or new data collection methods.
  * **How to Detect:** Track input features using statistical tests like Kolmogorov–Smirnov, Chi-Square, or the Population Stability Index (PSI). <br/> This can be done immediately at inference time without needing ground-truth labels.
* **How to Fix:** Update data preprocessing, re-weight samples, or retrain the model on fresh data.

* **`Model Drift`**
  * **Definition:** The broader, overall degradation of a model's predictive performance and accuracy over time. <br/> It is often used interchangeably with model decay or treated as the *effect* caused by underlying issues like data drift. 
  * **Root Cause:** Outdated training logic, aging training data, or **concept drift** (where the fundamental relationship between input features and the target label $P(Y|X)$ changes). For example, a transaction pattern that was safe in the past might suddenly become fraudulent.
  * **How to Detect:** Monitor live evaluation metrics such as accuracy, F1 score, RMSE, and business KPIs once true labels or outcomes come in.
  * **How to Fix:** Retrain or fine-tune the model deeply, update feature sets, or redesign the model architecture.

* **`Quick Comparison``**

| Feature | Data Drift | Model Drift |
| :--- | :--- | :--- |
| **What changes** | Input feature distribution ($P(X)$) | Overall model performance & input-output relationships |
| **Relationship** | Often acts as a *cause* | Acts as the *observed result* or performance drop |
| **Detection signal** | PSI, KS tests, feature distributions | Drop in live accuracy, F1 score, or business metrics |
| **Label required?** | No (detectable at inference time) | Yes (requires actual ground-truth outcomes) |
