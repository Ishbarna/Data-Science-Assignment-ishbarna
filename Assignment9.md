#  Linear Regression

## 1. Definition

**Linear Regression** is a statistical method — and one of the foundational supervised machine learning algorithms — that captures how a **dependent variable** ($y$) responds to one or more **independent variables** ($x$) by drawing the **straight line** that best describes their relationship. Its main purpose is to **estimate continuous outcomes**.

> **Example:** Estimating how many marks a student will score based on the hours they spend studying.

---

## 2. Types of Linear Regression

### (a) Simple Linear Regression

Relies on a **single** predictor variable.

$$
\hat{y} = b_0 + b_1 x
$$

### (b) Multiple Linear Regression

Combines **two or more** predictor variables.

$$
\hat{y} = b_0 + b_1 x_1 + b_2 x_2 + \cdots + b_k x_k
$$

| Symbol | Meaning |
| :-: | --- |
| $\hat{y}$ | Estimated value of the dependent variable |
| $x$ | Predictor (independent) variable |
| $b_0$ | Intercept: the value of $\hat{y}$ at $x = 0$ |
| $b_1$ | Slope (regression coefficient): how much $\hat{y}$ shifts when $x$ rises by one unit |
| $e = y - \hat{y}$ | Residual (the leftover error) |

---

## 3. Least Squares Method

Among all possible lines, the best fit is the one whose **total squared error between the observed and estimated values is as small as possible**:

$$
SSE = \sum_{i=1}^{n} (y_i - \hat{y}_i)^2
$$

Working out the minimum of this quantity yields the expressions for the slope and intercept:

$$
b_1 = \frac{\sum (x - \bar{x})(y - \bar{y})}{\sum (x - \bar{x})^2} = \frac{n\sum xy - \sum x \sum y}{n\sum x^2 - \left(\sum x\right)^2}
$$

$$
b_0 = \bar{y} - b_1 \bar{x}
$$

> Whatever the data, the fitted line is guaranteed to pass through the average point $(\bar{x}, \bar{y})$.

---

## 4. Goodness of Fit ($R^2$)

The **coefficient of determination** reports the share of the variation in $y$ that the line manages to account for:

$$
R^2 = 1 - \frac{SSE}{SST}, \qquad SST = \sum (y - \bar{y})^2
$$

- $R^2$ always falls between **0** and **1**.
- A value of $R^2 = 1$ signals a flawless fit, while $R^2 = 0$ means the line explains none of the variation.
- For simple linear regression, $R^2$ equals $r^2$ — the square of Pearson's correlation coefficient.

---

## 5. Numerical Example

**Question:** The following table lists the study hours and marks of 5 students. Build the regression line of $y$ on $x$, use it to estimate the marks for 6 hours of study, and compute $R^2$.

| Study Hours ($x$) | 1 | 2 | 3 | 4 | 5 |
| --- | :-: | :-: | :-: | :-: | :-: |
| **Marks ($y$)** | 2 | 4 | 5 | 4 | 5 |

### Step 1: Find the averages

$$
\bar{x} = \frac{1 + 2 + 3 + 4 + 5}{5} = \frac{15}{5} = 3, \qquad \bar{y} = \frac{2 + 4 + 5 + 4 + 5}{5} = \frac{20}{5} = 4
$$

### Step 2: Build the working table

| $x$ | $y$ | $x - \bar{x}$ | $y - \bar{y}$ | $(x - \bar{x})(y - \bar{y})$ | $(x - \bar{x})^2$ |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 1 | 2 | -2 | -2 | 4 | 4 |
| 2 | 4 | -1 | 0 | 0 | 1 |
| 3 | 5 | 0 | 1 | 0 | 0 |
| 4 | 4 | 1 | 0 | 0 | 1 |
| 5 | 5 | 2 | 1 | 2 | 4 |
| **Total** | | | | **6** | **10** |

### Step 3: Determine the slope and intercept

$$
b_1 = \frac{\sum (x - \bar{x})(y - \bar{y})}{\sum (x - \bar{x})^2} = \frac{6}{10} = 0.6
$$

$$
b_0 = \bar{y} - b_1 \bar{x} = 4 - 0.6 \times 3 = 2.2
$$

### Step 4: Write the regression equation

$$
\boxed{\hat{y} = 2.2 + 0.6x}
$$

**Interpretation:** Every additional hour of study is predicted to raise a student's marks by **0.6**.

### Step 5: Estimate for $x = 6$

$$
\hat{y} = 2.2 + 0.6(6) = 5.8
$$

### Step 6: Work out the coefficient of determination

| $x$ | $y$ | $\hat{y} = 2.2 + 0.6x$ | $(y - \hat{y})^2$ | $(y - \bar{y})^2$ |
| :-: | :-: | :-: | :-: | :-: |
| 1 | 2 | 2.8 | 0.64 | 4 |
| 2 | 4 | 3.4 | 0.36 | 0 |
| 3 | 5 | 4.0 | 1.00 | 1 |
| 4 | 4 | 4.6 | 0.36 | 0 |
| 5 | 5 | 5.2 | 0.04 | 1 |
| **Total** | | | **SSE = 2.4** | **SST = 6** |

$$
R^2 = 1 - \frac{2.4}{6} = 1 - 0.4 = 0.6
$$

> **Answer:** The fitted line is $\hat{y} = 2.2 + 0.6x$, the estimated marks for 6 hours of study are $5.8$, and $R^2 = 0.6$ — meaning study hours account for **60%** of the variation in marks (correlation $r = \sqrt{0.6} \approx 0.775$).

---

## 6. Assumptions

1. **Linearity:** $x$ and $y$ are connected by a straight-line relationship.
2. **Independence:** No observation influences another.
3. **Homoscedasticity:** The residuals keep a constant spread across all values of $x$.
4. **Normality:** The residuals follow an approximately normal distribution.
5. **No multicollinearity:** In multiple regression, the predictors are not strongly correlated with one another.

---

## Conclusion

Linear Regression identifies the straight line $\hat{y} = b_0 + b_1 x$ that keeps the sum of squared errors to a minimum. The least squares method supplies the slope and intercept, while $R^2$ tells us how closely the line tracks the data. For the worked example, the result was $\hat{y} = 2.2 + 0.6x$ with $R^2 = 0.6$.
