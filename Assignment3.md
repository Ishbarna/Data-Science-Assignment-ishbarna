# Normalization and Standardization in Data Science

## 1. Introduction

In data science and machine learning, raw datasets are rarely ready for direct use.
One of the most common problems is that different features (columns) are measured on
very different scales. For example, in a dataset about people, the feature *Age* may
range from 0 to 100, while *Annual Salary* may range from 10,000 to 1,000,000. These
two features are on completely different scales.

Many machine learning algorithms are sensitive to such differences in scale. If one
feature has a much larger range than others, it can unfairly dominate the model's
calculations. To solve this problem, we use a pre-processing technique called
**Feature Scaling**.

The two most widely used feature scaling techniques are:
1. **Normalization** (Min-Max Scaling)
2. **Standardization** (Z-Score Scaling)

This assignment explains both techniques in detail, including their formulas,
characteristics, advantages, disadvantages, examples, and when to use each one.

---

## 2. What is Feature Scaling?

**Feature Scaling** is the process of transforming the values of numeric features so
that they fall within a similar range or follow a similar distribution. It is a key
step in the **data pre-processing** stage of the data science pipeline.

### Why Feature Scaling is Needed

- **Prevents feature domination:** Features with large numeric ranges can overpower
  features with smaller ranges during model training.
- **Improves distance-based algorithms:** Algorithms like **K-Nearest Neighbors
  (KNN)**, **K-Means Clustering**, and **Support Vector Machines (SVM)** rely on
  distance calculations, which are badly affected by unscaled data.
- **Faster convergence:** Gradient-descent-based algorithms (used in Linear
  Regression, Logistic Regression, and Neural Networks) converge much faster when
  features are on a similar scale.
- **Better accuracy:** Scaled data often leads to more stable and accurate models.
- **Required for some techniques:** Methods like **Principal Component Analysis
  (PCA)** assume data is centered and scaled.

### Algorithms that NEED scaling
- KNN, K-Means, SVM, PCA, Linear/Logistic Regression, Neural Networks.

### Algorithms that do NOT need scaling
- Decision Trees, Random Forests, and other tree-based models (they are not
  affected by the scale of features).

---

## 3. Normalization (Min-Max Scaling)

### Definition
**Normalization** rescales the values of a feature into a fixed range, usually
**[0, 1]** (sometimes [-1, 1]). It is also called **Min-Max Scaling** because it uses
the minimum and maximum values of the feature.

### Formula
```
X_norm = (X - X_min) / (X_max - X_min)
```

Where:
- `X`      = the original value
- `X_min`  = minimum value of the feature
- `X_max`  = maximum value of the feature
- `X_norm` = the normalized value (between 0 and 1)

### Step-by-Step Example
Consider the feature values: `[10, 20, 30, 40, 50]`
- Minimum (X_min) = 10
- Maximum (X_max) = 50
- Range = 50 − 10 = 40

| Original (X) | Calculation | Normalized |
|--------------|-------------|------------|
| 10 | (10−10)/40 | 0.00 |
| 20 | (20−10)/40 | 0.25 |
| 30 | (30−10)/40 | 0.50 |
| 40 | (40−10)/40 | 0.75 |
| 50 | (50−10)/40 | 1.00 |

After normalization, all values lie neatly between 0 and 1.

### Characteristics
- Output range is **bounded** (typically 0 to 1).
- Preserves the **relationships / shape** of the original data.
- Does **not** change the distribution, only the scale.
- Very **sensitive to outliers**, because a single extreme value changes the
  min or max and squeezes all other values.

### Advantages
- Keeps all values within a known, fixed range.
- Useful when the algorithm requires bounded input (e.g., neural networks, image
  pixel values between 0–255 scaled to 0–1).
- Simple and intuitive to understand.

### Disadvantages
- Highly affected by outliers.
- If new data has values outside the original min–max range, it may fall outside
  [0, 1].

---

## 4. Standardization (Z-Score Scaling)

### Definition
**Standardization** rescales data so that it has a **mean (μ) of 0** and a **standard
deviation (σ) of 1**. It is also called **Z-Score Normalization**. Instead of
bounding the data to a range, it centers the data around zero.

### Formula
```
X_std = (X - μ) / σ
```

Where:
- `X`     = the original value
- `μ`     = mean (average) of the feature
- `σ`     = standard deviation of the feature
- `X_std` = the standardized value (z-score)

### Step-by-Step Example
Consider the feature values: `[10, 20, 30, 40, 50]`
- Mean (μ) = (10+20+30+40+50) / 5 = **30**
- Standard Deviation (σ) ≈ **14.14**

| Original (X) | Calculation | Standardized |
|--------------|-------------|--------------|
| 10 | (10−30)/14.14 | −1.41 |
| 20 | (20−30)/14.14 | −0.71 |
| 30 | (30−30)/14.14 |  0.00 |
| 40 | (40−30)/14.14 | +0.71 |
| 50 | (50−30)/14.14 | +1.41 |

After standardization, the mean of the new values is 0 and the spread is measured in
units of standard deviation.

### Characteristics
- Output is **not bounded** to a fixed range.
- **Centers** data around 0.
- A z-score tells how many standard deviations a value is from the mean.
- **Less sensitive to outliers** than normalization.
- Works best when data roughly follows a **Gaussian (normal) distribution**.

### Advantages
- Handles outliers better than normalization.
- Preferred for algorithms that assume normally distributed, zero-centered data
  (PCA, SVM, linear models).
- Not affected by the choice of a fixed range.

### Disadvantages
- Output is unbounded, so values are not guaranteed to be within a specific range.
- Less intuitive to interpret than a simple 0–1 scale.
- Assumes the data is approximately normally distributed for best results.

---

## 5. Key Differences

| Aspect | Normalization | Standardization |
|--------|---------------|-----------------|
| **Also called** | Min-Max Scaling | Z-Score Scaling |
| **Formula** | (X − Xmin) / (Xmax − Xmin) | (X − μ) / σ |
| **Output Range** | Fixed, usually [0, 1] | Not bounded (mean 0, std 1) |
| **Based on** | Minimum and Maximum values | Mean and Standard Deviation |
| **Effect** | Rescales data to a range | Centers data around the mean |
| **Outlier Sensitivity** | High (uses min/max) | Lower |
| **Distribution** | Does not require normal distribution | Works best with normal distribution |
| **Best When** | Bounded range needed; no strong outliers | Data is normally distributed |
| **Common Use** | KNN, Neural Networks, Image data | Linear/Logistic Regression, SVM, PCA |

---

## 6. Python Implementation (Using scikit-learn)

```python
from sklearn.preprocessing import MinMaxScaler, StandardScaler
import numpy as np

# Sample data
data = np.array([[10], [20], [30], [40], [50]])

# ---- Normalization (Min-Max Scaling) ----
minmax = MinMaxScaler()
normalized = minmax.fit_transform(data)
print("Normalized:\n", normalized.ravel())
# Output: [0.   0.25 0.5  0.75 1.  ]

# ---- Standardization (Z-Score Scaling) ----
standard = StandardScaler()
standardized = standard.fit_transform(data)
print("Standardized:\n", standardized.ravel())
# Output: [-1.41 -0.71  0.    0.71  1.41]
```

---

## 7. When to Use Which

- **Use Normalization when:**
  - The data does **not** follow a Gaussian distribution.
  - The algorithm requires bounded input (e.g., neural networks, image pixels).
  - You know the approximate min and max of the data and there are few outliers.

- **Use Standardization when:**
  - The data is approximately **normally distributed**.
  - You are using algorithms that assume zero-centered data (PCA, SVM, linear and
    logistic regression).
  - The dataset contains **outliers** (standardization handles them better).

> **Tip:** When unsure, Standardization is often the safer default choice for most
> machine learning algorithms.

---

## 8. Common Mistakes to Avoid

- **Scaling before splitting data:** Always split data into train/test sets first,
  then fit the scaler on the training set only. Fitting on the whole dataset causes
  **data leakage**.
- **Scaling the target variable unnecessarily:** Usually only input features are
  scaled, not the output label (unless required).
- **Scaling categorical data:** Scaling should be applied to numeric features, not
  to encoded categorical values without reason.

---

## 9. Conclusion

Both **Normalization** and **Standardization** are essential feature scaling
techniques used to bring data onto a comparable scale, which improves the
performance and accuracy of many machine learning algorithms.

**Normalization** rescales values into a fixed range (usually 0 to 1) and is simple
but sensitive to outliers. **Standardization** transforms data to have a mean of 0
and a standard deviation of 1, handles outliers better, and works well with normally
distributed data.

There is no single "best" technique — the right choice depends on the **distribution
of the data** and the **machine learning algorithm** being used. A good data
scientist understands both methods and applies the one most suitable for the problem
at hand.
