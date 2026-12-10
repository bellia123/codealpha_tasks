# PROJECT REPORT
## CUSTOMER REVIEW SENTIMENT ANALYSIS

**Internship:** CodeAlpha Data Analytics Internship

**Task:** Task 4 – Sentiment Analysis

**Project Theme:** Customer Satisfaction and Product Review Analytics

---

## 1. INTRODUCTION

Customer reviews provide businesses with valuable information
about customer experiences, product quality and satisfaction.

However, analysing thousands of written reviews manually can be
time-consuming. Sentiment analysis provides a way to automatically
identify opinions expressed in customer feedback.

This project uses Python and VADER sentiment analysis to examine
customer reviews from a Women's Clothing E-Commerce dataset.

## 2. PROJECT OBJECTIVES

The objectives were to:

1. Load and inspect the customer review dataset.
2. Clean and prepare review text for analysis.
3. Apply VADER sentiment analysis.
4. Classify reviews as positive, neutral or negative.
5. Examine relationships between ratings and sentiment.
6. Analyse sentiment across departments and divisions.
7. Investigate sentiment patterns across customer age groups.
8. Identify frequently occurring words in positive and negative reviews.
9. Generate visualizations and business recommendations.

## 3. TOOLS AND TECHNOLOGIES

The following tools and libraries were used:

- Python for programming and analysis.
- Jupyter Notebook for development.
- Pandas and NumPy for data manipulation.
- Matplotlib and Seaborn for visualization.
- VADER Sentiment for sentiment classification.
- WordCloud for word-frequency visualization.
- Regular Expressions for text preprocessing.

## 4. DATASET DESCRIPTION

The project uses a Women's Clothing E-Commerce Reviews dataset.

The dataset contains customer information and review-related
attributes, including:

- Age
- Clothing ID
- Title
- Review Text
- Rating
- Recommended IND
- Positive Feedback Count
- Division Name
- Department Name
- Class Name

The dataset contains **23,486 records**.

A total of **22,641 reviews** had usable review text
for sentiment analysis.

## 5. METHODOLOGY

### 5.1 Data Preparation

The dataset was loaded using Pandas. Unnecessary columns were
removed, missing categorical values were handled, and numerical
columns were converted to appropriate data types.

### 5.2 Text Cleaning

Review text was processed to remove HTML tags, URLs, email
addresses, unnecessary characters and extra spaces.

The original review text was also retained for reference.

### 5.3 Sentiment Analysis

VADER was used to calculate positive, negative, neutral and
compound sentiment scores.

The compound score was used to classify each review:

- Positive: compound score greater than or equal to 0.05.
- Neutral: compound score between -0.05 and 0.05.
- Negative: compound score less than or equal to -0.05.

Reviews without usable text were excluded from the sentiment
classification analysis.

### 5.4 Exploratory Sentiment Analysis

The project examined sentiment patterns across:

- Customer ratings.
- Departments.
- Product divisions.
- Customer age groups.
- Frequently occurring review words.

### 5.5 Visualization

Charts were generated to communicate the findings clearly.
The project includes 22 visualizations, including an executive
sentiment analysis dashboard.

## 6. RESULTS AND FINDINGS

### 6.1 Overall Sentiment

| Sentiment | Reviews | Percentage |
|---|---:|---:|
| Positive | 21,048 | 92.96% |
| Neutral | 306 | 1.35% |
| Negative | 1,287 | 5.68% |

The average compound sentiment score was **0.740**.

### 6.2 Department Analysis

The department with the highest number of reviews was
**Tops**.

The department with the highest average compound sentiment was
**Unknown**.

The department with the lowest average compound sentiment was
**Trend**.

### 6.3 Customer Age Analysis

The age group with the highest review volume was
**35-44**, with
**7,433 reviews**.

### 6.4 Product Division Analysis

The division with the highest review volume was
**General**.

### 6.5 Rating and Sentiment Relationship

The correlation between customer ratings and compound sentiment
scores was **0.471**.

This indicates an association between the two variables; it does
not establish a causal relationship.

## 7. BUSINESS RECOMMENDATIONS

Based on the analysis, the following actions are recommended:


### 1. Customer Satisfaction

**Finding:** Negative sentiment is 5.68%.

**Recommendation:** Continue monitoring negative feedback and maintain existing customer satisfaction practices.

### 2. Customer Experience

**Finding:** Positive sentiment is 92.96%.

**Recommendation:** Identify the experiences customers appreciate and maintain these strengths.

### 3. Department Performance

**Finding:** Trend has the lowest average compound sentiment score.

**Recommendation:** Review customer feedback from this department to identify specific product and service issues.

### 4. Department Performance

**Finding:** Unknown has the highest average compound sentiment score.

**Recommendation:** Study the customer experiences and product characteristics associated with this department's stronger sentiment.

### 5. Product Divisions

**Finding:** General has the highest number of usable reviews.

**Recommendation:** Monitor feedback volume and customer satisfaction in this division to understand its importance to customers.

### 6. Customer Segmentation

**Finding:** 35-44 is the largest age group by review volume.

**Recommendation:** Consider this customer segment when developing customer engagement and product communication strategies.

### 7. Review Monitoring

**Finding:** Positive and negative customer reviews contain recurring words.

**Recommendation:** Monitor frequently occurring words in customer feedback to identify recurring product strengths and complaints.

### 8. Analytical Improvement

**Finding:** VADER uses a general-purpose sentiment lexicon and rule-based scoring.

**Recommendation:** Manually review a sample of classified reviews and consider a domain-specific NLP model to improve classification accuracy.


## 8. LIMITATIONS

1. VADER is a rule-based sentiment tool and may not fully
   understand sarcasm or complex expressions.
2. Fashion-specific language may not always be interpreted correctly.
3. Automated sentiment classifications are estimates and should
   be validated against manually reviewed examples.
4. Missing or limited review text can affect the analysis.
5. The dataset may not represent every customer or retailer.

## 9. CONCLUSION

This project demonstrates the use of Natural Language Processing
and sentiment analysis to extract useful information from written
customer reviews.

By classifying reviews and comparing sentiment across customer
ratings, departments, divisions and age groups, the analysis
provides insights that can support customer experience monitoring
and product improvement.

The project also demonstrates practical skills in Python,
data cleaning, text preprocessing, data analysis, visualization
and business reporting.

## 10. PROJECT DELIVERABLES

- Jupyter Notebook containing the analysis.
- Cleaned review dataset.
- Sentiment analysis results.
- Sentiment summary CSV files.
- Business insights and recommendations.
- 22 visualization files.
- Executive dashboard.
- Business insights report.
- Project README.

---

**End of Project Report**
