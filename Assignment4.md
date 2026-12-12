# Binomial Distribution vs Normal Distribution

Probability distributions describe how the values of a random variable are spread out
and how likely each outcome is. Two of the most important distributions in statistics
and data science are the Binomial Distribution and the Normal Distribution. The
**Binomial Distribution** is a *discrete* distribution that models the number of
successes in a fixed number of independent trials, where each trial has only two
possible outcomes (success or failure) and the probability of success stays constant.
It is defined by two parameters: the number of trials `n` and the success probability
`p`, and its values are whole numbers between 0 and `n`. A classic example is counting
the number of heads obtained when a coin is tossed several times.

The **Normal Distribution** (also called the Gaussian distribution) is a *continuous*
distribution that forms a symmetric, bell-shaped curve. Most values cluster around the
center (the mean) and become less frequent as we move away from it. It is defined by
its mean (μ) and standard deviation (σ), and it extends in theory from −∞ to +∞. It is
used to model natural measurements such as heights, weights, and test scores. The two
distributions are closely linked by the **Central Limit Theorem**: as the number of
trials `n` becomes large, the binomial distribution begins to resemble a normal
distribution and can be approximated by one. This makes calculations easier, because
exact binomial probabilities are hard to compute for large `n`, whereas the normal
distribution is far simpler to work with.

## Difference

| # | Aspect | Binomial Distribution | Normal Distribution |
|---|--------|-----------------------|---------------------|
| 1 | **Type of data** | Discrete — the variable takes only whole-number, countable values (0, 1, 2, …). | Continuous — the variable can take any value on a measurement scale, including decimals. |
| 2 | **Also known as** | Bernoulli trials distribution (a sum of independent Bernoulli trials). | Gaussian distribution, after mathematician Carl Friedrich Gauss. |
| 3 | **Discovered / associated with** | Jacob Bernoulli. | Carl Friedrich Gauss and Pierre-Simon Laplace. |
| 4 | **Definition** | Models the number of successes in a fixed number of independent trials. | Models continuous data that clusters symmetrically around a central mean value. |
| 5 | **Random variable** | Number of successes `X` (a count). | A measured quantity `X` (a magnitude). |
| 6 | **Outcomes per trial** | Exactly two — success or failure. | Not based on trials; any value within a range is possible. |
| 7 | **Parameters** | n (number of trials) and p (probability of success). | μ (mean) and σ (standard deviation). |
| 8 | **Number of parameters** | 2 (n and p). | 2 (μ and σ). |
| 9 | **Formula** | P(X=k) = C(n,k) · pᵏ · (1−p)ⁿ⁻ᵏ | f(x) = (1 / σ√2π) · e^(−(x−μ)² / 2σ²) |
| 10 | **Function type** | Probability Mass Function (PMF) — gives probability of an exact value. | Probability Density Function (PDF) — gives density; probability needs an area. |
| 11 | **Mean (expected value)** | μ = n × p | μ (the parameter itself) |
| 12 | **Variance** | σ² = n × p × (1 − p) | σ² (the parameter squared) |
| 13 | **Standard deviation** | σ = √(n × p × (1 − p)) | σ |
| 14 | **Range of values** | Bounded — from 0 to n. | Unbounded — from −∞ to +∞. |
| 15 | **Shape of graph** | Separate vertical bars (a bar chart / histogram). | One smooth, continuous bell-shaped curve. |
| 16 | **Symmetry** | Symmetric only when p = 0.5; otherwise skewed. | Always perfectly symmetric about the mean. |
| 17 | **Skewness** | Right-skewed if p < 0.5, left-skewed if p > 0.5, symmetric if p = 0.5. | Zero skewness in all cases. |
| 18 | **Kurtosis** | Varies with n and p. | Fixed (mesokurtic), kurtosis = 3. |
| 19 | **Mean, Median, Mode** | May differ from one another (equal only when p = 0.5). | All three are equal and located at the center. |
| 20 | **Tails of the curve** | Finite — the graph stops at 0 and n. | Infinite — tails approach but never touch the x-axis (asymptotic). |
| 21 | **Total probability** | Sum of all P(X=k) for k = 0…n equals 1. | Total area under the curve equals 1. |
| 22 | **How probability is found** | Directly, for an exact count (e.g., P(X = 3)). | As the area under the curve over an interval (e.g., P(a < X < b)). |
| 23 | **P(X = exact value)** | A meaningful non-zero probability. | Exactly 0 (probability only exists over a range). |
| 24 | **Empirical (68-95-99.7) rule** | Does not apply directly. | Applies: 68% within 1σ, 95% within 2σ, 99.7% within 3σ. |
| 25 | **Standardization** | Not standardized directly. | Converted to Z-scores: Z = (X − μ) / σ. |
| 26 | **Effect of parameters** | Larger n makes it more bell-shaped and symmetric. | μ shifts the curve left/right; σ makes it wider or narrower. |
| 27 | **Assumptions** | Fixed n, constant p, independent trials, two outcomes. | Data is continuous and roughly symmetric around the mean. |
| 28 | **Relationship** | Approaches the normal distribution as n grows large (CLT). | Serves as an approximation of the binomial for large n. |
| 29 | **Python function** | `scipy.stats.binom` | `scipy.stats.norm` |
| 30 | **Example** | Number of heads in 10 coin tosses; defective items in a batch. | Heights of students; exam scores; measurement errors. |
| 31 | **Common uses** | Quality control, pass/fail tests, surveys, yes/no polls. | Natural measurements, errors, sampling, statistical inference. |

## Relationship Between Them

As the number of trials `n` increases, the binomial distribution's bars form a shape
that closely matches the normal bell curve. The **normal approximation to the
binomial** uses a normal distribution with mean `μ = n × p` and standard deviation
`σ = √(n × p × (1 − p))`. This approximation works well when both `n × p ≥ 5` and
`n × (1 − p) ≥ 5`.

## Conclusion

Both distributions are fundamental tools for modeling uncertainty. The **Binomial
Distribution** handles discrete, two-outcome situations with a fixed number of trials,
while the **Normal Distribution** handles continuous measurements that follow a
bell-shaped pattern. Knowing which one applies — and how they connect through the
Central Limit Theorem — is an essential skill for analyzing data and making sound
statistical decisions.
