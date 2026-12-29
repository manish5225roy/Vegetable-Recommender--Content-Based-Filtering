# Vegetable Recommender System

A machine learning project that recommends vegetables with similar nutritional profiles using **Content-Based Filtering** and **Cosine Similarity**. The system compares the nutritional attributes of vegetables and returns the top-N most similar items without requiring user ratings or interaction history.

## Problem Statement

Develop a content-based recommendation system that identifies vegetables with nutritional characteristics similar to a selected vegetable. The objective is to preprocess the available nutritional data, measure item-to-item similarity, and provide meaningful recommendations based on the selected item's features.

## Project Objectives

- Clean and explore the vegetable nutrition dataset.
- Handle duplicate records and missing nutritional values.
- Represent vegetables as numerical feature vectors.
- Calculate similarity using cosine similarity.
- Recommend the top-N similar vegetables.
- Visualize and evaluate the recommendation results.

## Dataset

The project uses the supplied `vegetables.csv` file, which contains nutritional information for vegetables in different preparation forms, such as raw and cooked.

| Dataset characteristic | Value |
|---|---:|
| Original records | 96 |
| Original columns | 22 |
| Duplicate records removed | 2 |
| Unique records after cleaning | 94 |
| Numerical features | 21 |
| Missing nutrient values imputed | 25 |

The nutritional features include energy, water, protein, fat, carbohydrates, fiber, sugars, minerals and vitamins. Raw and cooked forms are retained as separate items because their nutritional profiles may differ.

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook

## Methodology

```mermaid
flowchart TD
    A[Vegetable Nutrition Dataset] --> B[Data Cleaning and EDA]
    B --> C[Median Imputation]
    C --> D[Log Transformation]
    D --> E[Min-Max Scaling]
    E --> F[Cosine Similarity Matrix]
    F --> G[Select a Vegetable]
    G --> H[Rank Similar Items]
    H --> I[Top-N Recommendations]
    I --> J[Evaluation and Visualization]
```

### 1. Data Preprocessing

- Remove exact duplicate rows.
- Extract the energy value in kcal from the combined kcal/kJ column.
- Convert nutritional attributes to numerical values.
- Treat missing values represented by a dash as missing data.
- Fill missing nutritional values using median imputation.

### 2. Exploratory Data Analysis

Analyze feature distributions, missing values and correlations using histograms, bar charts and correlation heatmaps.

### 3. Feature Engineering

The system uses 21 numerical attributes to represent each vegetable. A logarithmic transformation (`log1p`) reduces the influence of extreme values, followed by Min-Max scaling to bring features into a comparable range of 0 to 1.

### 4. Content-Based Filtering

Cosine similarity measures how closely two vegetable feature vectors align:

$$
\operatorname{similarity}(A,B)=\frac{A\cdot B}{\lVert A\rVert\lVert B\rVert}
$$

Here, $A$ and $B$ represent two vegetable feature vectors. A higher similarity score indicates a more similar nutritional profile in the transformed feature space.

The recommender creates a 94 × 94 item-to-item similarity matrix, excludes the selected item, and sorts the remaining candidates in descending order of similarity. By default, other preparation forms of the selected vegetable are also excluded.

## Example Recommendations

**Selected vegetable:** Spinach, raw

| Rank | Recommended vegetable | Cosine similarity |
|---:|---|---:|
| 1 | Beet greens, raw | 0.9856 |
| 2 | Chard, swiss, cooked | 0.9840 |
| 3 | Beet greens, cooked | 0.9823 |
| 4 | Dandelion greens, raw | 0.9730 |
| 5 | Dandelion greens, cooked | 0.9669 |

These are actual outputs from the notebook. Similarity scores are not probabilities, predictions of user preference or guarantees of dietary suitability.

## Evaluation and Results

Since the dataset does not contain user ratings or labeled relevance data, the system is evaluated using **related preparation variants** of the same vegetable as proxy relevant items. The evaluation considers 60 eligible queries and compares retrieval performance with a uniformly random ranking baseline.

| Metric | Content-based recommender | Random baseline |
|---|---:|---:|
| Recall@1 | 81.67% | 1.08% |
| Recall@5 | 93.33% | 5.38% |
| Recall@10 | 95.00% | 10.75% |
| Mean Reciprocal Rank (MRR) | 0.8659 | — |

- **Recall@K:** The average proportion of known related preparation variants retrieved in the first K recommendations.
- **MRR:** Measures how early the first related item appears in the ranking.

The results show that the nutritional features retrieve related preparation variants more effectively than random ranking in this dataset. These are proxy retrieval metrics, not supervised model accuracy or evidence of user satisfaction. The evaluation permits same-vegetable variants, whereas the default recommendation mode excludes them.

## Repository Structure

```text
Vegetable-Recommender/
├── README.md
├── Vegetable_Recommender_Content_Based_Filtering.ipynb
└── vegetables.csv
```

## Installation and Usage

### 1. Install dependencies

Python 3 and Jupyter Notebook are required. Install the necessary libraries using:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn ipython notebook
```

### 2. Run the notebook

Download or clone this repository, keep the CSV and notebook in the same directory, and start Jupyter Notebook:

```bash
jupyter notebook
```

Open [Vegetable_Recommender_Content_Based_Filtering.ipynb](Vegetable_Recommender_Content_Based_Filtering.ipynb) and run all cells in order. The notebook includes executed outputs, plots and explanations of each step.

Alternatively, open the notebook on Google Colab and upload `vegetables.csv` to the session before running all cells.

### 3. Generate your own recommendations

In the **Try the recommender yourself** section, edit the following variables and run the cell:

```python
selected_vegetable = "Carrots, raw"
number_of_recommendations = 5
include_variants = False
```

Use the search function to find matching names in the dataset:

```python
find_vegetables("potato")
```

Or call the recommender directly after running the preceding cells:

```python
recommend_vegetables("Broccoli, raw", top_n=5)
```

## Advantages

- Provides recommendations without user ratings or interaction history.
- Uses actual nutritional attributes rather than vegetable names for similarity.
- Produces interpretable similarity scores and feature comparison visualizations.
- Supports flexible top-N recommendations and a searchable vegetable catalogue.

## Limitations

- Recommendations are based only on the supplied nutritional features.
- Taste, price, availability, personal preferences and allergies are not considered.
- Missing-value imputation and feature scaling can affect the rankings.
- Dataset units and source values have not been independently verified.
- The evaluation uses preparation variants as a relevance proxy rather than real user feedback.

## Future Improvements

- Include additional features such as taste, seasonality, availability and price.
- Introduce customizable feature weights and user preferences.
- Compare different similarity and scaling techniques.
- Collect genuine relevance feedback for more comprehensive evaluation.
- Develop a web interface for interactive recommendations.

## Conclusion

The project demonstrates the implementation of a content-based recommendation engine using data preprocessing, feature scaling and cosine similarity. It provides a practical example of how numerical item characteristics can be used to generate and evaluate recommendations without user interaction data.

This project is intended for educational purposes. Recommendations reflect similarity within the provided dataset and are not personalized dietary advice.

## Data Attribution

Dataset: `vegetables.csv` (supplied for the project). The original source and redistribution licence have not been verified; confirm these details and add the appropriate attribution before publishing the dataset in a public repository.
