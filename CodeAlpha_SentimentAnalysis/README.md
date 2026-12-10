# Customer Review Sentiment Analysis

## CodeAlpha Data Analytics Internship – Task 4

### Project Overview

This project applies Natural Language Processing (NLP) and VADER
sentiment analysis to customer reviews from a Women's Clothing
E-Commerce dataset.

The objective is to understand customer opinions, identify
positive and negative feedback, and discover sentiment patterns
across ratings, departments, age groups and product divisions.

### Project Objectives

- Clean and prepare customer review text.
- Perform sentiment analysis using VADER.
- Classify reviews as positive, neutral or negative.
- Examine sentiment across customer ratings.
- Compare sentiment across departments and product divisions.
- Identify frequently occurring positive and negative words.
- Generate business insights and recommendations.

### Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- VADER Sentiment
- WordCloud
- Regular Expressions (re)

### Dataset

The project uses the Women's Clothing E-Commerce Reviews dataset.

The analysis includes customer review text, ratings, age,
department, product division and recommendation information.

Total records: 23,486

Reviews with usable text: 22,641

### Methodology

1. Data loading and inspection.
2. Review text cleaning and preprocessing.
3. Sentiment scoring using VADER.
4. Positive, neutral and negative classification.
5. Sentiment analysis by rating.
6. Department and division sentiment analysis.
7. Customer age-group analysis.
8. Positive and negative word-frequency analysis.
9. Business insights and recommendations.
10. Data visualization and reporting.

### Sentiment Classification

| Compound Score | Classification |
|---|---|
| 0.05 and above | Positive |
| Between -0.05 and 0.05 | Neutral |
| -0.05 and below | Negative |

### Overall Results

| Sentiment | Number of Reviews | Percentage |
|---|---:|---:|
| Positive | 21,048 | 92.96% |
| Neutral | 306 | 1.35% |
| Negative | 1,287 | 5.68% |

Average compound sentiment score: **0.740**

### Visualizations

The project contains 22 visualizations, including:

- Overall sentiment distribution.
- Sentiment distribution by rating.
- Sentiment comparison by department.
- Sentiment analysis by age group.
- Positive and negative word frequencies.
- Positive and negative word clouds.
- Sentiment analysis by product division.
- Sentiment score distributions.
- Executive sentiment analysis dashboard.

All charts are available in `outputs/figures/`.

### Project Structure

```text
CodeAlpha_SentimentAnalysis/
|
|-- CodeAlpha_SentimentAnalysis.ipynb
|-- README.md
|-- PROJECT_REPORT.md
|
|-- data/
|   |-- Womens_Clothing_Reviews.csv
|
|-- outputs/
|   |-- cleaned_sentiment_reviews.csv
|   |-- sentiment_analysis_results.csv
|   |-- sentiment_distribution.csv
|   |-- business_insights.csv
|   |-- business_recommendations.csv
|   |-- business_insights_report.txt
|   |
|   |-- figures/
|       |-- 22 visualization files
```

Additional CSV analysis files are also included in the outputs folder.

### Limitations

VADER is a rule-based sentiment analysis tool. It may not fully
understand sarcasm, complex expressions or fashion-specific context.
The classifications are automated estimates and should not be
treated as verified customer emotions.

### Conclusion

This project demonstrates how Python and NLP techniques can
transform unstructured customer feedback into useful analytical
insights. The results can support customer experience monitoring,
product improvement and business decision-making.

---

**Project:** Customer Review Sentiment Analysis

**Internship:** CodeAlpha Data Analytics Internship

**Task:** Task 4 – Sentiment Analysis
