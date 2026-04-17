# Study Group Recommender System

**DATA 322 · Machine Learning for Data Science · Cal Poly Humboldt · Spring 2026**

---

## Overview

A clustering-based recommender system that forms compatible study groups from real student survey responses. Built as a class-wide collaborative mini-project in DATA 322, where each team was responsible for a specific phase of the machine learning pipeline.

**Our team's contribution:** Survey design and feature engineering — we designed the questions, selected the features, and determined the appropriate data type (numerical vs. categorical) for each variable, which directly shaped the distance metric and clustering approach used downstream.

---

## The Problem

Forming effective study groups is harder than it looks. Matching students purely by schedule ignores compatibility factors like learning pace, preferred group size, and comfort asking questions. This project treats study group formation as a clustering problem: given survey responses from ~72 students, find groupings that maximize compatibility.

---

## Approach

### 1. Survey Design & Feature Engineering
We designed a 9-question survey capturing:

| Feature | Type | Question |
|---------|------|----------|
| `speed` | Numerical | How fast do you prefer to move through material? |
| `need` | Numerical | How much help do you expect from a study group? |
| `avail_day` | Categorical (multi-select → 7 binary columns) | What days are you available to meet? |
| `session_len` | Categorical | What is your ideal study session length? |
| `pref_format` | Categorical | What is your preferred meeting format? |
| `learn` | Numerical | I learn best when someone... |
| `comfort` | Numerical | Rate your comfort asking questions (1–5) |
| `group_type` | Categorical | What study group do you prefer? |
| `exam_prep` | Categorical | What is your preference when prepping for exams? |

Availability was encoded as 7 binary columns (one per day of the week), bringing the total feature count to 15.

### 2. Distance Metric: Gower's Distance
We chose **Gower's distance** because the survey contains a mix of numerical and categorical variables — standard metrics like Euclidean distance cannot handle this combination. Gower's distance normalizes each variable by its range and handles missing values by computing distances only over available features. It also supports **custom feature weighting**, which we used to emphasize the variables most predictive of compatibility.

**Feature weights applied:**

| Feature | Weight | Rationale |
|---------|--------|-----------|
| `need` | 1.6 | Strong predictor of group dynamic |
| `comfort` | 1.4 | Affects participation and group function |
| `group_type` | 1.2 | Directly reflects collaboration preference |
| `session_len` | 1.1 | Practical scheduling compatibility |
| Each `avail_day` | 2/7 ≈ 0.29 | Normalized across 7 binary columns |
| All others | 1.0 | Baseline weight |

### 3. Clustering: Hierarchical with Complete Linkage
We used **agglomerative hierarchical clustering with complete linkage** to form tight, compact groups. Complete linkage was chosen over single linkage (prone to chaining) and centroid linkage (poorly suited for categorical data) because it prioritizes forming cohesive clusters — critical when controlling group size.

**Recommended:** `n_clusters = 18` for groups of 4–5 students from a class of ~72.

---

## Visualizations

**Gower's Distance Matrix**
![Gower's Distance Matrix](gowers_method.png)

**Complete Linkage Dendrogram**
![Complete Linkage Dendrogram](complete_linkage.png)

---

## Limitations

- `cut_tree` from SciPy does not guarantee cluster size bounds — some clusters may have 1–2 or 6+ students. Adjusting `n_clusters` up or down is a manual workaround.
- Students in clusters of 1–2 should be advised to merge with a nearby group.
- Survey responses are self-reported and may not fully reflect actual study behavior.

---

## Files

| File | Description |
|------|-------------|
| `miniproject.ipynb` | Full analysis notebook — data cleaning, distance matrix, clustering, group assignments |
| `presentation.qmd` | Quarto source for the presentation |
| `presentation.html` | Rendered presentation (open in browser) |
| `complete_linkage.png` | Dendrogram visualization of student clusters |
| `gowers_method.png` | Gower's distance matrix heatmap |

---

## Tech Stack

`Python` · `Pandas` · `NumPy` · `Scikit-learn` · `SciPy` · `Gower` · `Matplotlib` · `Google Colab` · `Quarto`

---

## How to Run

1. Open `miniproject.ipynb` in Google Colab or Jupyter
2. The notebook pulls live survey data from a Google Sheet — you will need to authenticate with a Google account
3. Run all cells top to bottom
4. Adjust `n_clusters` in the clustering cell as needed based on class size

---

## Authors

Cal Poly Humboldt — DATA 322, Spring 2026
