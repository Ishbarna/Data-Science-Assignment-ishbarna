# Probability Distribution Function

## 1. Introduction

In statistics and data science, we constantly work with **uncertainty**. When the
outcome of an experiment cannot be predicted with certainty, we use **probability** to
measure how likely each possible outcome is. A **Probability Distribution** is the
tool that organises this information — it describes how probabilities are assigned to
the possible values of a random variable.

A **random variable** is a variable whose value depends on the outcome of a random
experiment. For example, when we roll a dice, the number that appears (1 to 6) is a
random variable, because we cannot know in advance which face will show up.

Random variables — and therefore probability distributions — are of two main types:

1. **Discrete Probability Distribution** — for variables that take countable values.
2. **Continuous Probability Distribution** — for variables that take any value within
   a range.

This assignment explains both types in detail, along with the **Probability Mass
Function (PMF)**, the **Probability Density Function (PDF)**, the **Cumulative
Distribution Function (CDF)**, their properties, examples, differences, and
real-world applications.

---

## 2. What is a Random Variable?

A **random variable** assigns a numerical value to every outcome of a random
experiment. It is usually denoted by a capital letter such as `X`, while the specific
values it can take are written with small letters such as `x`.

There are two kinds of random variables:

- **Discrete random variable:** takes separate, countable values (e.g., 0, 1, 2, 3).
  Example — the number of heads in 3 coin tosses.
- **Continuous random variable:** takes any value in a continuous range, including
  decimals. Example — the exact height of a person (165.3 cm, 165.34 cm, …).

The type of random variable decides which kind of probability function we use.

---

## 3. Discrete Probability Distribution

A **discrete probability distribution** describes a random variable that takes
**countable** values. Each possible value has a specific probability attached to it.
It is represented by the **Probability Mass Function (PMF)**.

### Probability Mass Function (PMF)
The PMF gives the probability that a discrete random variable is **exactly equal** to
a certain value.

```
P(X = x) = p(x)
```

### Properties
1. **Non-negative probability** — a probability can never be negative:
   ```
   P(X = x) ≥ 0
   ```
2. **Total probability equals 1** — the probabilities of all outcomes add up to 1:
   ```
   ∑ P(X = x) = 1
   ```
3. **Bounded between 0 and 1** — every probability lies in this range:
   ```
   0 ≤ P(X = x) ≤ 1
   ```

### Example: Rolling a Fair Dice
When a fair six-sided dice is rolled, each face is equally likely, so each outcome has
a probability of 1/6.

| Outcome (X) | Probability P(X = x) |
|-------------|----------------------|
| 1 | 1/6 |
| 2 | 1/6 |
| 3 | 1/6 |
| 4 | 1/6 |
| 5 | 1/6 |
| 6 | 1/6 |

Total probability:
```
∑ P(X = x) = 6 × (1/6) = 1
```

This confirms that the distribution is valid, because all the probabilities add up to
exactly 1.

### Other Common Discrete Distributions
- **Binomial Distribution** — number of successes in `n` trials.
- **Poisson Distribution** — number of events in a fixed interval of time or space.
- **Bernoulli Distribution** — a single trial with two outcomes.

---

## 4. Continuous Probability Distribution

A **continuous probability distribution** describes a random variable that can take
**any value within a given range**. Because there are infinitely many possible values,
we cannot assign a probability to each exact value. Instead, we describe probability
using the **Probability Density Function (PDF)**.

### Probability Density Function (PDF)
The PDF, written as `f(x)`, describes the **density** of probability at each point.
Probability is found as the **area under the curve** over an interval, not at a single
point.

Probability over an interval `[a, b]`:
```
P(a ≤ X ≤ b) = ∫ₐᵇ f(x) dx
```

### Properties
1. **Non-negative density** — the curve never goes below zero:
   ```
   f(x) ≥ 0
   ```
2. **Total area under the curve equals 1:**
   ```
   ∫₋∞^∞ f(x) dx = 1
   ```
3. **Probability of an exact value is zero** — for a continuous variable, a single
   point has no width, so no area:
   ```
   P(X = a) = 0
   ```

### Examples of Continuous Random Variables
- Height of a person.
- Weight of a student.
- Temperature of a city.
- Time taken to complete a task.

### Common Continuous Distributions
- **Normal (Gaussian) Distribution** — the bell curve.
- **Uniform Distribution** — all values in a range equally likely.
- **Exponential Distribution** — time between events.

---

## 5. Cumulative Distribution Function (CDF)

The **Cumulative Distribution Function (CDF)** gives the probability that a random
variable is **less than or equal to** a particular value. It accumulates (adds up)
probability as the value of `x` increases, which is why it is called "cumulative".

### General Formula
```
F(x) = P(X ≤ x)
```

### For a Discrete Random Variable
The CDF is the **sum** of all probabilities up to and including `x`:
```
F(x) = ∑ (t ≤ x) P(X = t)
```

### For a Continuous Random Variable
The CDF is the **integral** (area) of the PDF from −∞ up to `x`:
```
F(x) = ∫₋∞^x f(t) dt
```

### Key Points About the CDF
- It always starts at **0** (for very small x) and rises to **1** (for very large x).
- It is **non-decreasing** — it never goes down as x increases.
- The CDF can be used to find interval probabilities:
  `P(a < X ≤ b) = F(b) − F(a)`.

---

## 6. Difference Between PMF, PDF and CDF

| Function | Full Form | Used For | Purpose |
|----------|-----------|----------|---------|
| **PMF** | Probability Mass Function | Discrete variables | Probability of an individual (exact) discrete value |
| **PDF** | Probability Density Function | Continuous variables | Density of a continuous random variable (area gives probability) |
| **CDF** | Cumulative Distribution Function | Both types | Cumulative probability up to a given value |

---

## 7. Applications

Probability distributions are used in almost every field that deals with data and
uncertainty:

- **Machine Learning and Artificial Intelligence** — models like Naive Bayes and
  probabilistic classifiers rely on distributions.
- **Statistical analysis and Data Science** — describing data, hypothesis testing,
  and confidence intervals.
- **Weather forecasting** — predicting the probability of rain or temperature ranges.
- **Risk assessment** — insurance and safety analysis.
- **Financial analysis** — modeling stock returns and portfolio risk.
- **Scientific research** — analyzing experimental results and measurement errors.

---

## 8. Conclusion

A probability distribution is an important concept in statistics that explains how
probabilities are distributed among the possible values of a random variable.

- **Discrete** distributions use the **PMF** to give the probability of exact values.
- **Continuous** distributions use the **PDF**, where probability is measured as the
  area under the curve.
- The **CDF** represents cumulative probability up to a value and works for both
  discrete and continuous variables.

Together, these functions form the foundation for analyzing data, modeling
uncertainty, and making informed decisions in data science and many other fields.
