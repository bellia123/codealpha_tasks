# CUSTOMER SATISFACTION AND PRODUCT REVIEW ANALYTICS

## CodeAlpha Data Analytics Internship
### Task 3: Data Visualization

---

## 1. Executive Summary

This project applies Python-based data visualization techniques to a
Women's Clothing E-Commerce Reviews dataset containing 23,486 customer
records.

The objective is to examine customer satisfaction, product ratings,
recommendation behaviour, customer demographics and product performance.

The analysis produced 21 visualizations, 11 CSV analysis files, an
executive dashboard, automated business insights and actionable
recommendations.

The findings provide a visual and analytical understanding of customer
review patterns that can support e-commerce business decisions.

## 2. Introduction

Customer reviews provide useful information about how consumers perceive
products and their shopping experiences. However, large collections of
reviews can be difficult to interpret without appropriate analysis.

Data visualization helps convert numerical and categorical information
into charts that make patterns, differences and relationships easier
to understand.

This project uses a Women's Clothing E-Commerce Reviews dataset to
investigate customer satisfaction and product review performance.

## 3. Project Objectives

The objectives were to:

1. Examine the distribution of customer ratings.
2. Measure the proportion of customers recommending products.
3. Compare review volumes and satisfaction across departments.
4. Investigate customer age distributions and rating patterns.
5. Analyse positive feedback counts.
6. Compare customer satisfaction across product divisions.
7. Explore relationships between numerical variables.
8. Identify frequently reviewed product classes.
9. Communicate findings through an executive dashboard.
10. Develop business recommendations from the results.

## 4. Dataset Description

The dataset contains 23,486 records and 11 original columns.

After removing the unnecessary index column, 10 columns were retained:

- Clothing ID
- Age
- Title
- Review Text
- Rating
- Recommended IND
- Positive Feedback Count
- Division Name
- Department Name
- Class Name

The dataset includes customer demographic information, product
identifiers, ratings, written reviews, recommendation indicators and
product category information.

### Data quality observations

The original dataset contained missing values in review titles,
review text and product category fields.

The preparation process replaced missing review titles with
"No title" and missing product category values with "Unknown".

The 845 missing review text values were retained because the numerical
and categorical analyses did not require review text.

The unnecessary index column was removed.

## 5. Tools and Technologies

The following tools and libraries were used:

- Python: primary programming language.
- Jupyter Notebook: interactive development environment.
- Pandas: data manipulation and analysis.
- NumPy: numerical operations.
- Matplotlib: chart creation.
- Seaborn: statistical visualization.

## 6. Methodology

The project followed these stages:

### 6.1 Data loading

The CSV dataset was loaded into a Pandas DataFrame.

### 6.2 Data preparation

The unnecessary index column was removed, missing categorical values
were handled, and numerical columns were converted to appropriate
data types.

### 6.3 Customer rating analysis

Rating frequencies and percentages were calculated to understand
the distribution of customer satisfaction scores.

### 6.4 Recommendation analysis

The recommendation indicator was used to calculate the number and
percentage of customers recommending products.

### 6.5 Department and division analysis

Customer review counts, average ratings and recommendation rates
were compared across product departments and divisions.

### 6.6 Demographic analysis

Customer ages were grouped into six categories:

- 18–24
- 25–34
- 35–44
- 45–54
- 55–64
- 65+

These groups were compared by review volume and average rating.

### 6.7 Positive feedback analysis

Positive feedback counts were examined across customer rating
categories using summary statistics and distribution charts.

### 6.8 Correlation analysis

A correlation matrix was used to explore relationships among age,
rating, recommendation status and positive feedback count.

### 6.9 Product class analysis

Product classes were compared based on review volume and average rating.

### 6.10 Dashboard development

An executive dashboard was developed to combine selected findings
into a single visual summary.

## 7. Key Analytical Findings

The following findings were generated directly from the dataset.

### 7.1 Overall customer satisfaction

- Total customer reviews: {len(df):,}
- Overall average rating: {overall_average_rating:.2f} out of 5.
- Most common rating: {most_common_rating} stars.
- Number of reviews receiving the most common rating: {most_common_rating_count:,}.

### 7.2 Customer recommendation behaviour

The overall customer recommendation rate was
{recommendation_rate:.2f}%.

This indicator represents the proportion of records with a positive
recommendation value.

### 7.3 Department performance

- Most reviewed department: {top_department_name} ({top_department_reviews:,} reviews).
- Highest average rating: {highest_department_name} ({highest_department_rating:.2f}).
- Lowest average rating: {lowest_department_name} ({lowest_department_rating:.2f}).

These results allow departments to be compared by both customer
engagement and satisfaction.

### 7.4 Customer age analysis

The largest age group by review volume was {largest_age_name},
contributing {largest_age_count:,} reviews.

Age group comparisons were also used to examine average ratings
and rating distributions.

### 7.5 Product class analysis

The most reviewed product class was {most_class_name},
with {most_class_reviews:,} reviews.

### 7.6 Additional findings

Additional analysis examined:

- Customer review volume across product divisions.
- Recommendation rates across departments and divisions.
- Positive feedback patterns across ratings.
- Relationships between age, rating, recommendations and feedback.
- The ten most reviewed clothing classes.

Detailed numerical results are available in the CSV files in
the outputs folder.

## 8. Business Recommendations

Based on the generated findings, the following actions are recommended:

1. **Maintain customer satisfaction:** Continue monitoring customer
   ratings and investigate recurring negative experiences.

2. **Encourage customer recommendations:** Use customer feedback to
   understand what encourages positive recommendations and maintain
   effective customer engagement.

3. **Study high-performing departments:** Identify practices,
   product characteristics and customer experiences associated with
   stronger ratings.

4. **Investigate lower-rated departments:** Examine customer reviews,
   product quality, sizing information and product descriptions to
   identify possible areas for improvement.

5. **Monitor product demand indicators:** Use review volume as one
   customer engagement signal, alongside actual sales and inventory
   data when available.

6. **Understand customer segments:** Consider the preferences of
   different age groups when planning product communication and
   customer engagement.

7. **Monitor frequently reviewed product classes:** Track customer
   satisfaction and product availability in highly reviewed categories.

These recommendations are intended as decision-support suggestions,
not proof of business outcomes.

## 9. Project Deliverables

The project produced:

- A Jupyter Notebook containing the complete analysis.
- 21 PNG visualizations.
- 11 CSV analysis and summary files.
- An executive customer insights dashboard.
- An automated business insights CSV.
- An automated business recommendations CSV.
- A readable business insights text report.
- Project documentation.

## 10. Limitations

The analysis has several limitations:

1. The dataset represents the available customer reviews and may not
   represent every customer.
2. Missing review text limits the interpretation of written feedback.
3. Review volume does not necessarily represent product sales.
4. Correlation does not establish causation.
5. Department comparisons should consider differences in review volume.
6. The analysis is based on the fields available in the dataset.

## 11. Conclusion

This project demonstrates how Python and data visualization can be
used to transform raw e-commerce customer reviews into meaningful
analytical information.

Through rating analysis, recommendation analysis, customer
segmentation, department comparisons, feedback analysis, correlation
analysis and product class comparisons, the project provides a
structured view of customer satisfaction and product review patterns.

The 21 visualizations and supporting reports communicate the findings
in a format that can assist business stakeholders in understanding
customer behaviour and identifying opportunities for improvement.

The project strengthened practical skills in data preparation,
statistical summarization, visualization, analytical interpretation
and business reporting.

---

**Internship:** CodeAlpha Data Analytics Internship

**Project:** Customer Satisfaction and Product Review Analytics

**Task:** Task 3 - Data Visualization

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn and Jupyter Notebook