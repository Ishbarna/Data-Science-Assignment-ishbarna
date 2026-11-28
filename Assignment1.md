# Difference Between KDD and Data Mining

## 1. Introduction

**KDD (Knowledge Discovery in Databases)** is the complete, end-to-end process of
discovering useful, valid, and understandable knowledge from large volumes of data.

**Data Mining** is one *step* within the KDD process — the step in which algorithms
are applied to extract patterns from the prepared data.

In short: **Data Mining is a part of KDD, not a synonym for it.**

---

## 2. What is KDD?

KDD refers to the overall process of turning raw data into useful knowledge. It is
*iterative* and *interactive*, meaning steps may be repeated and the analyst is
involved in guiding the process.

### The KDD Process Steps

1. **Data Selection** – Choose the relevant data set / subset for analysis.
2. **Data Pre-processing (Cleaning)** – Remove noise, handle missing values and
   inconsistencies.
3. **Data Transformation** – Convert data into forms suitable for mining
   (normalization, aggregation, feature selection).
4. **Data Mining** – Apply intelligent methods/algorithms to extract patterns.
5. **Interpretation / Evaluation** – Interpret the patterns and present the
   discovered knowledge to the user.

```
Raw Data → Selection → Pre-processing → Transformation → Data Mining → Evaluation → Knowledge
```

---

## 3. What is Data Mining?

Data Mining is the specific stage of applying algorithms and techniques to discover
hidden patterns, relationships, and trends in the transformed data.

### Common Data Mining Tasks
- **Classification** – Predict categorical labels (e.g., spam / not spam).
- **Clustering** – Group similar records without predefined labels.
- **Association Rule Mining** – Find relationships (e.g., market-basket analysis).
- **Regression** – Predict continuous numeric values.
- **Anomaly Detection** – Identify outliers / unusual records.

---

## 4. Key Differences

| Aspect | KDD | Data Mining |
|--------|-----|-------------|
| **Definition** | Complete process of discovering knowledge from data | A single step within the KDD process |
| **Scope** | Broad — covers everything from data selection to evaluation | Narrow — only pattern extraction |
| **Steps Involved** | Selection, cleaning, transformation, mining, evaluation | Applying mining algorithms |
| **Output** | Useful, validated *knowledge* | Patterns / models |
| **Focus** | The entire workflow and its quality | Algorithms and techniques |
| **Human Involvement** | High — iterative and interactive throughout | Mainly during algorithm selection and tuning |
| **Relationship** | The whole | A part of the whole |

---

## 5. Analogy

Think of **KDD** as *cooking a complete meal* — buying ingredients, cleaning,
chopping, cooking, and serving.
**Data Mining** is just the *cooking* step — important, but only one part of the
full process.

---

## 6. Conclusion

KDD is the overarching process of extracting meaningful knowledge from data, while
Data Mining is the core computational step inside KDD responsible for discovering
patterns. Therefore, every data mining activity happens inside a KDD process, but
KDD includes much more than data mining alone.
