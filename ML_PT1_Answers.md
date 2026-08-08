# Machine Learning (CSL701) - Unit Test 1 (PT-1) Preparatory Guide 🚀
*Mumbai University | Sem 7 Computer Engineering | Thadomal Shahani Engineering College*

---

## Part A: Question Bank Analysis & Past Trends 📊

### Exam Pattern Analysis
*   **Total Marks:** 20 Marks
*   **Duration:** 1 Hour
*   **Typical Structure:** Q1 is usually compulsory (concepts/short notes). Q2 & Q3 usually offer internal choice and feature numericals + algorithms.
*   **Marking Scheme:** MU favors highly structured answers. Always start with a definition, followed by explanation, formula/diagram, and examples.

### Question Priority Matrix
| Priority | Question Topics | Focus Area | Pattern |
| :--- | :--- | :--- | :--- |
| 🔴 **HIGHEST** | Q6, Q7, Q8, Q9, Q14 | Linear/Logistic Regression, Gini Index, Confusion Matrix | Numerical (Step-by-step required) |
| 🟠 **HIGH** | Q5, Q10, Q11 | Over/Underfitting, Eval Metrics, Random Forest | Theory + Graphs/Mermaid |
| 🟡 **MEDIUM** | Q2, Q4, Q12 | ML Pipeline, Learning Types, Ensembles | Process & Comparisons |
| 🟢 **STANDARD**| Q1, Q3, Q13 | ML Issues, Errors, Stacking | Short Notes |

> [!TIP]
> For numerical questions, your **scientific calculator (fx-991ES/EX)** is your best friend. For Q7, simply build the normal equations matrix and use the `EQN` mode to solve for 3 variables directly!

---

## Part B: Complete Answers 📝

### Q1) What are the issues in Machine learning?

**Definition:** Issues in machine learning refer to the challenges and limitations faced during the development, training, and deployment of ML models that prevent them from generalizing well to real-world data.

**Key Issues:**
1.  **Poor Quality of Data:**
    *   Noisy data containing errors, outliers, and missing values drastically reduces model accuracy.
    *   *Example:* A housing price dataset with incorrectly entered prices.
2.  **Insufficient Quantity of Training Data:**
    *   Complex models (like Deep Learning) require massive amounts of data. Without it, they cannot learn the underlying patterns.
3.  **Non-Representative Training Data (Sampling Bias):**
    *   If the training data does not represent the real-world population, the model will fail.
    *   *Example:* Training a face recognition system only on faces of one ethnicity.
4.  **Overfitting the Training Data:**
    *   The model learns the noise and exact patterns of training data too well, failing to generalize to unseen data.
5.  **Underfitting the Training Data:**
    *   The model is too simple to learn the underlying structure of the data.
6.  **Irrelevant Features (Curse of Dimensionality):**
    *   Having too many features, many of which are useless, confuses the model and increases computation time. Feature engineering is required.
7.  **Concept Drift:**
    *   The underlying real-world patterns change over time, making an initially good model obsolete (e.g., spam patterns changing).

---

### Q2) Explain the steps of developing Machine Learning applications

**Definition:** Developing an ML application is a systematic pipeline that transforms raw data into a deployable model capable of making predictions.

**Steps in ML Pipeline:**

1.  **Requirement Gathering & Problem Definition:**
    *   Define the business problem. Identify whether it's a classification, regression, or clustering task.
2.  **Data Collection:**
    *   Gather raw data from APIs, databases, web scraping, or sensors.
3.  **Data Preparation & Preprocessing (Crucial Step):**
    *   *Cleaning:* Handle missing values, remove duplicates.
    *   *Transformation:* Normalization, scaling, encoding categorical variables.
    *   *Feature Engineering:* Creating new features or selecting the most important ones.
4.  **Model Selection:**
    *   Choose an appropriate algorithm (e.g., Linear Regression for continuous data, Decision Trees for non-linear categorical data).
5.  **Model Training:**
    *   Split data into Training and Testing sets (e.g., 80-20 split). Fit the algorithm on the training set to find underlying patterns and parameters.
6.  **Model Evaluation:**
    *   Test the model on the unseen Test set. Use metrics like Accuracy, F1-Score, or RMSE to check performance.
7.  **Hyperparameter Tuning:**
    *   Optimize model settings (e.g., learning rate, depth of tree) using Grid Search or Random Search to improve accuracy.
8.  **Deployment & Monitoring:**
    *   Deploy the model to production via API. Monitor for *concept drift* and retrain if necessary.

```mermaid
flowchart TD
    A[Problem Definition] --> B[Data Collection]
    B --> C[Data Preprocessing]
    C --> D[Model Selection]
    D --> E[Model Training]
    E --> F[Model Evaluation]
    F --> G[Hyperparameter Tuning]
    G --> H[Deployment & Monitoring]
    G -.->|If metrics are poor| C
```

---

### Q3) Explain training error and Generalization Error

**Training Error:**
*   **Definition:** The error rate calculated on the *same data* that was used to train the model.
*   **Significance:** It measures how well the model has memorized or fitted the training data.
*   **Formula:** $E_{train} = \frac{1}{N} \sum_{i=1}^{N} L(y_i, \hat{y}_i)$ (where L is the loss function, N is train set size).
*   **Behavior:** Usually decreases as model complexity increases. A near-zero training error often indicates overfitting.

**Generalization (Testing) Error:**
*   **Definition:** The error rate calculated on *new, unseen data* (test set) that the model has never encountered before.
*   **Significance:** It is the true measure of a model's practical utility and its ability to generalize.
*   **Behavior:** Decreases initially as the model learns, but increases if the model becomes too complex (starts overfitting).

| Feature | Training Error | Generalization Error |
| :--- | :--- | :--- |
| **Data Used** | Training Dataset | Testing/Validation Dataset |
| **Purpose** | To optimize weights/parameters during training | To evaluate real-world performance |
| **Ideal Scenario** | Low | Low (Close to Training Error) |

---

### Q4) What is learning? Explain different types of learning with example.

**Definition:** In Machine Learning, "learning" is the process by which a computer algorithm improves its performance on a specific task through experience (data), without being explicitly programmed.

**Types of Machine Learning:**

1.  **Supervised Learning:**
    *   *Concept:* The model is trained on labeled data (input features X and known output Y). It acts like a student learning under a teacher's supervision.
    *   *Types:* Classification (discrete targets) & Regression (continuous targets).
    *   *Example:* Predicting house prices based on size (Regression). Spam email detection (Classification).
2.  **Unsupervised Learning:**
    *   *Concept:* The model is given unlabeled data. It must independently discover hidden patterns, groupings, or structures.
    *   *Types:* Clustering, Dimensionality Reduction, Association Rules.
    *   *Example:* Customer segmentation (grouping buyers by purchasing habits) without prior labels.
3.  **Reinforcement Learning:**
    *   *Concept:* An "agent" learns to make decisions by performing actions in an "environment" to maximize cumulative "rewards". It learns via trial and error.
    *   *Example:* AlphaGo learning to play chess/Go by playing against itself. Self-driving cars navigating traffic.

---

### Q5) Define overfitting and underfitting. How to evaluate...

**Definitions:**
*   **Underfitting (High Bias):** When a model is too simple to capture the underlying patterns of the data. It performs poorly on both training and test data.
*   **Overfitting (High Variance):** When a model learns the training data *too well*, including its noise and outliers. It performs excellently on training data but terribly on unseen test data.

**How to Evaluate (Using Learning Curves):**
We evaluate models by plotting Training Error and Validation Error against Model Complexity or Epochs.

```mermaid
graph LR
    subgraph Underfitting
    A1(High Train Error) --- B1(High Test Error)
    end
    subgraph Ideal Fit
    A2(Low Train Error) --- B2(Low Test Error)
    end
    subgraph Overfitting
    A3(Very Low Train Error) --- B3(High Test Error)
    end
```

**Measures to Take:**

| Condition | Corrective Measures (How to Fix) |
| :--- | :--- |
| **Overfitting** | 1. Provide more training data.<br>2. **Regularization** (L1/L2 penalties).<br>3. Early stopping during training.<br>4. Dropout (in neural networks).<br>5. Reduce model complexity (prune trees). |
| **Underfitting**| 1. Increase model complexity (use a non-linear model).<br>2. Add more relevant features (Feature Engineering).<br>3. Reduce Regularization. |

---

### Q6) Linear Regression Numerical

> [!IMPORTANT]
> **Problem:** Predict Final Exam Grade (Y) for Midterm Exam (X) = 86 using Linear Regression.

**Step 1: Setup the Table for Calculations**
Given $n = 12$

| $X$ | $Y$ | $X^2$ | $XY$ |
| :--- | :--- | :--- | :--- |
| 72 | 84 | 5184 | 6048 |
| 50 | 53 | 2500 | 2650 |
| 81 | 77 | 6561 | 6237 |
| 74 | 78 | 5476 | 5772 |
| 94 | 90 | 8836 | 8460 |
| 86 | 75 | 7396 | 6450 |
| 59 | 49 | 3481 | 2891 |
| 83 | 79 | 6889 | 6557 |
| 86 | 77 | 7396 | 6622 |
| 33 | 52 | 1089 | 1716 |
| 88 | 74 | 7744 | 6512 |
| 81 | 90 | 6561 | 7290 |
| **$\Sigma X = 887$** | **$\Sigma Y = 878$** | **$\Sigma X^2 = 69113$** | **$\Sigma XY = 67205$** |

**Step 2: Calculate Slope ($m$ or $b_1$)**
Formula: $m = \frac{n(\Sigma XY) - (\Sigma X)(\Sigma Y)}{n(\Sigma X^2) - (\Sigma X)^2}$
$$m = \frac{12(67205) - (887)(878)}{12(69113) - (887)^2}$$
$$m = \frac{806460 - 778786}{829356 - 786769}$$
$$m = \frac{27674}{42587} \approx 0.6498$$

**Step 3: Calculate Intercept ($c$ or $b_0$)**
Formula: $c = \frac{\Sigma Y - m(\Sigma X)}{n}$
$$c = \frac{878 - (0.6498)(887)}{12}$$
$$c = \frac{878 - 576.37}{12} = \frac{301.63}{12} \approx 25.136$$

**Step 4: Formulate the Equation and Predict**
Regression Line: $Y = mx + c \implies Y = 0.6498X + 25.136$
For $X = 86$:
$$Y = 0.6498(86) + 25.136 = 55.8828 + 25.136 = \mathbf{81.0188}$$
**Final Answer:** The predicted final exam grade is **81.02**.

---

### Q7) Multiple Linear Regression Numerical

> [!IMPORTANT]
> **Problem:** Find parameter vector $\theta = [\theta_0, \theta_1, \theta_2]^T$ for Multiple Linear Regression.
> $X_1$ = Hours, $X_2$ = Attendance, $Y$ = Marks. $n=4$

**Step 1: Define Normal Equations**
The hypothesis is $Y = \theta_0 + \theta_1 X_1 + \theta_2 X_2$.
The normal equations are derived from $(X^T X)\theta = X^T Y$:
1. $n\theta_0 + (\Sigma X_1)\theta_1 + (\Sigma X_2)\theta_2 = \Sigma Y$
2. $(\Sigma X_1)\theta_0 + (\Sigma X_1^2)\theta_1 + (\Sigma X_1 X_2)\theta_2 = \Sigma X_1 Y$
3. $(\Sigma X_2)\theta_0 + (\Sigma X_1 X_2)\theta_1 + (\Sigma X_2^2)\theta_2 = \Sigma X_2 Y$

**Step 2: Calculate Sums Table**
| $X_1$ | $X_2$ | $Y$ | $X_1^2$ | $X_2^2$ | $X_1 X_2$ | $X_1 Y$ | $X_2 Y$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2 | 60 | 45 | 4 | 3600 | 120 | 90 | 2700 |
| 5 | 70 | 58 | 25 | 4900 | 350 | 290 | 4060 |
| 4 | 75 | 65 | 16 | 5625 | 300 | 260 | 4875 |
| 5 | 85 | 80 | 25 | 7225 | 425 | 400 | 6800 |
| **16** | **290** | **248** | **70** | **21350** | **1195**| **1040**| **18435**|

**Step 3: Substitute into Normal Equations**
1) $4\theta_0 + 16\theta_1 + 290\theta_2 = 248$
2) $16\theta_0 + 70\theta_1 + 1195\theta_2 = 1040$
3) $290\theta_0 + 1195\theta_1 + 21350\theta_2 = 18435$

**Step 4: Solve the Equations (Using Calculator EQN Mode)**
Solving this system of linear equations yields:
$\theta_0 \approx -37.043$
$\theta_1 \approx -2.521$
$\theta_2 \approx 1.505$

**Final Parameter Vector:**
$\theta = \begin{bmatrix} -37.043 \\ -2.521 \\ 1.505 \end{bmatrix}$

---

### Q8) Logistic Regression Numerical

> [!IMPORTANT]
> **Problem:** Logistic regression gradient descent update for one iteration. $\alpha = 0.2, \theta=[0,0,0,0]^T$.

**Step 1: Formula Setup**
Hypothesis: $h_\theta(x) = \sigma(\theta^T x) = \frac{1}{1 + e^{-\theta^T x}}$
Update Rule: $\theta_j := \theta_j + \alpha \sum_{i=1}^{m} (y^{(i)} - h_\theta(x^{(i)})) x_j^{(i)}$

**Step 2: Initial Predictions (Since $\theta = [0,0,0,0]^T$)**
For all customers, $\theta^T x = 0$.
Therefore, $h_\theta(x^{(i)}) = \frac{1}{1 + e^0} = 0.5$ for all $i=1, 2, 3$.

**Step 3: Calculate Error $(y^{(i)} - h_\theta(x^{(i)}))$**
*   Customer 1 ($y=1$): Error = $1 - 0.5 = 0.5$
*   Customer 2 ($y=0$): Error = $0 - 0.5 = -0.5$
*   Customer 3 ($y=1$): Error = $1 - 0.5 = 0.5$

**Step 4: Compute Gradient Updates for each $\theta_j$**
Data vectors with $x_0 = 1$ (bias):
C1: $[1, 0.80, 0.88, 0.15]$
C2: $[1, 0.65, 0.70, 0.55]$
C3: $[1, 0.85, 0.90, 0.25]$

*   **For $\theta_0$ (Bias):**
    $\Delta\theta_0 = 0.2 \cdot [ (0.5)(1) + (-0.5)(1) + (0.5)(1) ] = 0.2 \cdot [0.5] = \mathbf{0.100}$
*   **For $\theta_1$ (Income):**
    $\Delta\theta_1 = 0.2 \cdot [ (0.5)(0.80) + (-0.5)(0.65) + (0.5)(0.85) ]$
    $\Delta\theta_1 = 0.2 \cdot [ 0.40 - 0.325 + 0.425 ] = 0.2 \cdot [0.50] = \mathbf{0.100}$
*   **For $\theta_2$ (Credit Score):**
    $\Delta\theta_2 = 0.2 \cdot [ (0.5)(0.88) + (-0.5)(0.70) + (0.5)(0.90) ]$
    $\Delta\theta_2 = 0.2 \cdot [ 0.44 - 0.35 + 0.45 ] = 0.2 \cdot [0.54] = \mathbf{0.108}$
*   **For $\theta_3$ (Loan Ratio):**
    $\Delta\theta_3 = 0.2 \cdot [ (0.5)(0.15) + (-0.5)(0.55) + (0.5)(0.25) ]$
    $\Delta\theta_3 = 0.2 \cdot [ 0.075 - 0.275 + 0.125 ] = 0.2 \cdot [-0.075] = \mathbf{-0.015}$

**Final Updated $\theta$ Vector:**
$\theta_{new} = [0.100, 0.100, 0.108, -0.015]^T$

---

### Q9) Decision Tree with Gini Index

> [!IMPORTANT]
> **Dataset Breakdown:** Total N = 10 (Target: 5 Yes, 5 No)
> Base Gini = $1 - (0.5)^2 - (0.5)^2 = 1 - 0.5 = 0.5$

**Formula:** $Gini(D) = 1 - \sum (P_i)^2$. For a split, $Gini_{split} = \sum \frac{N_v}{N} Gini(D_v)$

**Step 1: Evaluate Attribute "Color"**
*   **Red (5):** 3 Yes, 2 No. $Gini(Red) = 1 - (3/5)^2 - (2/5)^2 = 1 - 0.36 - 0.16 = 0.48$
*   **Yellow (5):** 2 Yes, 3 No. $Gini(Yellow) = 1 - (2/5)^2 - (3/5)^2 = 0.48$
*   **Gini(Color) =** $(5/10)*0.48 + (5/10)*0.48 = \mathbf{0.48}$

**Step 2: Evaluate Attribute "Type"**
*   **Sports (6):** 4 Yes, 2 No. $Gini(Sports) = 1 - (4/6)^2 - (2/6)^2 = 1 - 0.444 - 0.111 = 0.445$
*   **SUV (4):** 1 Yes, 3 No. $Gini(SUV) = 1 - (1/4)^2 - (3/4)^2 = 1 - 0.0625 - 0.5625 = 0.375$
*   **Gini(Type) =** $(6/10)*0.445 + (4/10)*0.375 = 0.267 + 0.15 = \mathbf{0.417}$

**Step 3: Evaluate Attribute "Origin"**
*   **Domestic (5):** 2 Yes, 3 No. $Gini(Dom) = 1 - (2/5)^2 - (3/5)^2 = 0.48$
*   **Imported (5):** 3 Yes, 2 No. $Gini(Imp) = 1 - (3/5)^2 - (2/5)^2 = 0.48$
*   **Gini(Origin) =** $(5/10)*0.48 + (5/10)*0.48 = \mathbf{0.48}$

**Step 4: Select Root Node**
Type has the lowest Gini Index (0.417). Therefore, **Type** is the Root Node.

**Tree Construction (Iteration 1):**
```mermaid
graph TD
    A[Root: Type] -->|Sports| B[Node 1: Color/Origin?]
    A -->|SUV| C[Node 2: Color/Origin?]
```
*(To score full marks, mention that the process recursively continues for branches that are not pure until leaf nodes are 100% Yes or 100% No).*

---

### Q10) Performance Evaluation Parameters

**Confusion Matrix Mapping:**
| | Predicted Positive (1) | Predicted Negative (0) |
|---|---|---|
| **Actual Positive (1)** | True Positive (TP) | False Negative (FN) |
| **Actual Negative (0)** | False Positive (FP) | True Positive (TN) |

**a. Accuracy:**
*   **Def:** Proportion of total correct predictions out of all predictions.
*   **Formula:** $\frac{TP + TN}{TP + TN + FP + FN}$

**b. Precision:**
*   **Def:** Out of all instances the model predicted as positive, how many were actually positive? (Focuses on minimizing False Positives).
*   **Formula:** $\frac{TP}{TP + FP}$

**c. Recall (Sensitivity):**
*   **Def:** Out of all actual positive instances, how many did the model correctly identify? (Focuses on minimizing False Negatives).
*   **Formula:** $\frac{TP}{TP + FN}$

**d. F1-Score:**
*   **Def:** The harmonic mean of Precision and Recall. Used when data is imbalanced.
*   **Formula:** $2 \times \frac{Precision \times Recall}{Precision + Recall}$

**e. Specificity:**
*   **Def:** True Negative Rate. Out of all actual negatives, how many were correctly identified?
*   **Formula:** $\frac{TN}{TN + FP}$

**f. ROC-AUC curve:**
*   **Def:** ROC (Receiver Operating Characteristic) is a probability curve plotting True Positive Rate (Recall) vs False Positive Rate ($1 - Specificity$).
*   **AUC:** Area Under the Curve represents the degree of separability. Closer to 1.0 indicates an excellent model.

---

### Q11) Explain the Random Forest algorithm in detail.

**Definition:** Random Forest is a robust, versatile ensemble machine learning algorithm capable of performing both regression and classification tasks. It operates by constructing a multitude of decision trees at training time.

**How it Works (The Algorithm Steps):**
1.  **Bootstrapping (Row Sampling):** Select $N$ random subsets of the training data with replacement.
2.  **Feature Randomness (Column Sampling):** At each node of the decision tree, randomly select a subset of $m$ features (where $m < M$ total features) to determine the best split.
3.  **Tree Construction:** Grow $N$ separate decision trees independently to their maximum depth (no pruning) using the subset of data and features.
4.  **Aggregation (Majority Voting):**
    *   *For Classification:* Each tree predicts a class. The final prediction is the class with the most votes.
    *   *For Regression:* The final prediction is the average of the predictions of all trees.

**Advantages:**
*   Highly accurate and robust against overfitting (unlike single Decision Trees).
*   Handles missing values automatically.
*   Provides Feature Importance scores.

```mermaid
graph TD
    A[Original Dataset] --> B[Sample 1]
    A --> C[Sample 2]
    A --> D[Sample N]
    B --> E[Decision Tree 1]
    C --> F[Decision Tree 2]
    D --> G[Decision Tree N]
    E --> H[Prediction 1]
    F --> I[Prediction 2]
    G --> J[Prediction N]
    H --> K((Majority Voting / Average))
    I --> K
    J --> K
    K --> L{Final Output}
```

---

### Q12) Explain the different ways to combine the classifiers.

Combining classifiers is known as **Ensemble Learning**. The main goal is to combine multiple weak learners to form a strong learner.

1.  **Bagging (Bootstrap Aggregating):**
    *   Trains multiple instances of the *same* algorithm on *different subsets* of training data (drawn with replacement).
    *   Output is combined using average (regression) or majority vote (classification).
    *   *Goal:* Reduces Variance (Overfitting).
    *   *Example:* Random Forest.
2.  **Boosting:**
    *   Trains models *sequentially*. Each new model tries to correct the errors (misclassifications) made by the previous model.
    *   Models are weighted based on their accuracy.
    *   *Goal:* Reduces Bias (Underfitting).
    *   *Example:* AdaBoost, XGBoost, Gradient Boosting.
3.  **Voting:**
    *   Trains *different* algorithms (e.g., SVM, Decision Tree, Logistic Regression) on the *same* dataset.
    *   *Hard Voting:* Final prediction is the majority vote of the classifiers.
    *   *Soft Voting:* Final prediction averages the probability scores given by classifiers.
4.  **Stacking:** (Covered in detail in Q13).

---

### Q13) Write a short note on Stacking

**Definition:** Stacking (Stacked Generalization) is an ensemble machine learning technique that combines multiple heterogeneous base models (Layer 1) via a meta-model (Layer 2) to produce final predictions.

**Architecture:**
*   **Base Models (Level-0 Learners):** Different algorithms (e.g., KNN, SVM, Decision Tree) are trained on the original dataset.
*   **Meta Model (Level-1 Learner):** A higher-level model (often a simple model like Logistic Regression) is trained to learn how to best combine the predictions of the base models. The *inputs* to the meta-model are the *outputs (predictions)* of the base models.

**Process:**
1. Split the training data using k-fold cross-validation.
2. Train multiple base models.
3. Use base models to make predictions on the validation set.
4. Use these predictions as new "features" to train the Meta-Model.

**Advantages:**
*   Often yields higher accuracy than any single model or simpler ensemble methods because it captures the strengths of diverse algorithms.

---

### Q14) Confusion Matrix & Metrics Calculation

> [!IMPORTANT]
> **Data Given:**
> Total = 250
> Actually Diabetes = 90
> Actually No Diabetes = 160
> Correctly predicted Diabetes (True Positive, TP) = 75
> Incorrectly predicted Diabetes (False Positive, FP) = 20

**Step 1: Calculate missing values**
*   **False Negative (FN):** Actual Diabetes - TP = $90 - 75 = 15$
*   **True Negative (TN):** Actual No Diabetes - FP = $160 - 20 = 140$

**1. Construct the Confusion Matrix:**
| | Predicted Diabetes (Yes) | Predicted No Diabetes (No) |
|---|---|---|
| **Actual Diabetes (Yes)** | **TP = 75** | **FN = 15** |
| **Actual No Diabetes (No)** | **FP = 20** | **TN = 140** |

**2. Calculate Metrics:**
*   **Accuracy:** $\frac{TP + TN}{Total} = \frac{75 + 140}{250} = \frac{215}{250} = \mathbf{0.86 \text{ (or 86\%)}}$
*   **Precision:** $\frac{TP}{TP + FP} = \frac{75}{75 + 20} = \frac{75}{95} = \mathbf{0.7894 \text{ (or 78.94\%)}}$
*   **Recall (Sensitivity):** $\frac{TP}{TP + FN} = \frac{75}{75 + 15} = \frac{75}{90} = \mathbf{0.8333 \text{ (or 83.33\%)}}$
*   **Specificity:** $\frac{TN}{TN + FP} = \frac{140}{140 + 20} = \frac{140}{160} = \mathbf{0.875 \text{ (or 87.5\%)}}$
*   **F1-Score:** $2 \times \frac{Precision \times Recall}{Precision + Recall} = 2 \times \frac{0.7894 \times 0.8333}{0.7894 + 0.8333} = 2 \times \frac{0.6578}{1.6227} = \mathbf{0.8107 \text{ (or 81.07\%)}}$

---

## Part C: Quick Revision Cheat Sheet ⚡

### 🎯 One-Liner Concept Summaries
*   **Supervised Learning:** Learning with labeled answers (teacher present).
*   **Unsupervised Learning:** Finding hidden structures in unlabeled data (no teacher).
*   **Overfitting:** Memorizing the textbook but failing the exam (high variance).
*   **Underfitting:** Skimming the textbook and failing the exam (high bias).
*   **Bagging:** Parallel trees voting to reduce variance (Random Forest).
*   **Boosting:** Sequential trees correcting errors to reduce bias (AdaBoost).

### 📐 Formula Arsenal
| Metric / Concept | Formula |
| :--- | :--- |
| **Linear Regression Slope ($m$)** | $\frac{n(\Sigma XY) - (\Sigma X)(\Sigma Y)}{n(\Sigma X^2) - (\Sigma X)^2}$ |
| **Linear Regression Intercept ($c$)** | $\frac{\Sigma Y - m(\Sigma X)}{n}$ |
| **Gini Index** | $1 - \sum (P_i)^2$ |
| **Sigmoid Function (Logistic)** | $\frac{1}{1 + e^{-z}}$ |
| **F1 Score** | $\frac{2 \cdot P \cdot R}{P + R}$ |

### 🚨 Common Exam Mistakes to Avoid
1.  **Calculator Mode:** Ensure your calculator is in regular computational mode, not STAT mode, if you are doing matrix multiplication manually for Multiple Linear Regression.
2.  **Gini Index Calculation:** Remember to calculate the *Weighted* Gini Index for the final attribute split, not just the raw probabilities of the branches.
3.  **Confusion Matrix Axes:** Always double-check which axis is "Actual" and which is "Predicted". Reversing them will ruin Precision and Recall calculations.
4.  **Gradient Descent Minus/Plus:** For Logistic Regression log-loss, the update rule adds if using standard gradient descent notation with $(y - h)$, or subtracts if using $(h - y)$. Be consistent with the formula you state!

---
*Best of luck for your PT-1 exams! 🎓*
