# Student Submission Checklist (Lab 3)

Before submitting your Lab 3 assignment, ensure that **all items below are completed**. Submissions that do not follow this checklist may receive partial or no credit.

---

## 🔹 Repository and Branching

* [ ] The repository is correctly created on GitHub.
* [ ] All work is committed to **exactly one branch** named
  `firstname_U20230xxx`.
* [ ] **No work is pushed to `master`**.
* [ ] The correct branch is pushed to GitHub.

---

## 🔹 Notebook Submission

* [ ] Exactly **one** Jupyter Notebook (`.ipynb`) is submitted.
* [ ] The notebook is placed at the **root of the repository**.
* [ ] The notebook is named **exactly**:
  `lab3_results_<roll_number>.ipynb`.
* [ ] The notebook runs **top to bottom without errors**.
* [ ] All outputs (plots, tables, metrics) are visible in the notebook.

---

## 🔹 Sampler Usage

* [ ] The provided `sampler` package is used **without modification**.
* [ ] The sampler is initialized using your correct roll number `i`.
* [ ] Rewards are obtained **only** via `sampler.sample(j)`.
* [ ] No hard-coded or synthetic rewards are used.

---

## 🔹 Contextual Bandit Implementation

* [ ] User category is treated as the **context**.
* [ ] News category is treated as the **bandit arm**.
* [ ] The arm index mapping follows the specification in the lab handout.
* [ ] All three algorithms are implemented:

  * Epsilon-Greedy
  * Upper Confidence Bound (UCB)
  * SoftMax

---

## 🔹 Evaluation and Plots

* [ ] Classification accuracy is reported on `test_users.csv`.
* [ ] Reinforcement learning simulation is run for **T = 10,000 steps**.
* [ ] Plots include:

  * Average Reward vs. Time (per context)
  * Hyperparameter comparison plots
* [ ] All plots have labeled axes, legends, and titles.

---

## 🔹 README.md Requirements

* [ ] README.md is present at the repository root.
* [ ] It explains the overall approach and design decisions.
* [ ] It summarizes key results and observations.
* [ ] It includes clear instructions to reproduce the experiments.
* [ ] All external references (if any) are properly cited.

---

## Important Note

> Submissions that do not follow the specified branch name, notebook naming convention, or sampler usage rules may not be evaluated.

--------------------------------------------------

# Lab 3 Report

## Objective

The goal of this lab was to build a Contextual Multi-Armed Bandit based news recommendation system.  
The system first predicts the user type using a classification model and then selects the best news category using bandit algorithms to maximize reward.

---

## Data Preprocessing

The following steps were performed:

- Removed missing values
- Encoded labels
- One-hot encoded categorical features
- Standardized features
- Split data into 80% training and 20% validation

---

## User Classification

We trained three classifiers to detect the user context.

Model accuracies:

- Decision Tree: 0.908
- Random Forest: 0.854
- Logistic Regression: 0.835

Decision Tree achieved the highest accuracy, so it was selected as the final context detector.

---

## Contextual Bandit Setup

- 3 user contexts
- 4 news categories
- Total arms = 12

Each context has 4 arms.  
At every step:
1. Predict user context
2. Select best arm
3. Get reward from sampler
4. Update average reward

---

## Bandit Algorithms and Results

### Epsilon-Greedy

- epsilon = 0.01 → 1.72
- epsilon = 0.1 → 1.47
- epsilon = 0.3 → 0.73

Best epsilon = 0.01

---

### UCB (Upper Confidence Bound)

- C = 0.5 → 1.84
- C = 2 → 1.78
- C = 5 → 1.72

Best C = 0.5

UCB achieved the highest reward overall.

---

### Softmax

Final average reward ≈ 1.53

---

## Comparison

Performance ranking:

1. UCB (best)
2. Softmax
3. Epsilon-Greedy

UCB gave the most stable and highest reward.

---

## Expected Reward Distribution

For each arm, the running average reward was computed.  
These values represent the expected reward for each (context, category) pair and are used to choose the best recommendation.

---

## Recommendation Engine

The complete pipeline is:

User features → Decision Tree → Context → Bandit → Category → Random article

The system successfully recommends a news article based on the predicted user type.

---

## Observations

- Classification accuracy is high (around 90%)
- Context information improves recommendations
- UCB performs better than other strategies
- Too much exploration reduces reward
- Average reward increases over time

---

## Conclusion

This project combines classification and reinforcement learning to build a personalized recommendation system.  
The final model using Decision Tree + UCB gives the best performance.  

All required tasks were implemented successfully.

---