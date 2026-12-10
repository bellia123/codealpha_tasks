# Customer Satisfaction and Product Review Analytics
## CodeAlpha Internship - Task 3: Data Visualization

### 1. Project Overview

This project explores and visualizes customer reviews from a Women's Clothing E-Commerce dataset.

The purpose is to transform customer review data into meaningful visual insights that can help an e-commerce business understand customer satisfaction, product performance, customer preferences and recommendation patterns.

The project uses Python-based data analysis and visualization techniques to communicate findings through charts, summary tables and an executive dashboard.

### 2. Dataset Information

- Dataset: Women's Clothing E-Commerce Reviews
- Total records: 23,486
- Original columns: 11
- Columns used after removing the unnecessary index column: 10
- Missing review text values: 845

The dataset contains customer ages, product ratings, review titles, review text, recommendation indicators, positive feedback counts, product divisions, departments and clothing classes.

### 3. Project Objectives

1. Understand the distribution of customer product ratings.
2. Examine customer product recommendation patterns.
3. Compare performance across clothing departments and divisions.
4. Investigate customer age distributions and rating patterns.
5. Analyse positive feedback received by customer reviews.
6. Explore relationships between numerical review variables.
7. Identify popular product classes.
8. Present business insights through an executive dashboard.
9. Develop recommendations based on the analysis.

### 4. Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

### 5. Data Preparation

The project involved:

- Loading the original CSV dataset.
- Removing the unnecessary Unnamed: 0 index column.
- Filling missing product category values with Unknown.
- Replacing missing review titles with No title.
- Converting numerical fields to appropriate data types.
- Creating customer age groups for segmentation.

The 845 missing review text values were retained because they do not prevent the numerical and categorical analyses.

### 6. Visualisation and Analysis

The project contains 21 visualisations covering:

1. Customer rating distribution.
2. Customer recommendation analysis.
3. Review volume by department.
4. Average rating by department.
5. Recommendation rate by department.
6. Customer age distribution.
7. Review volume by age group.
8. Average rating by age group.
9. Rating distribution across age groups.
10. Positive feedback analysis.
11. Product division performance.
12. Correlation analysis.
13. Age and rating relationship.
14. Positive feedback and rating relationship.
15. Top 10 most reviewed product classes.
16. Product class rating comparison.
17. Executive customer insights dashboard.

Some analyses use multiple charts to explore the same business question from different perspectives.

### 7. Business Insights

The notebook automatically generates findings relating to:

- Overall average customer rating.
- Most common customer rating.
- Customer recommendation rate.
- Most reviewed department.
- Highest-rated department.
- Lowest-rated department.
- Largest customer age group.
- Most reviewed product class.

Actual findings are available in outputs/business_insights.csv and outputs/business_insights_report.txt.

### 8. Business Recommendations

The project generates recommendations covering customer satisfaction, customer loyalty, department improvement, product demand, customer segmentation and product category management.

See outputs/business_recommendations.csv.

### 9. Project Structure

```text
CodeAlpha_DataVisualization/
|
|-- CodeAlpha_DataVisualization.ipynb
|-- README.md
|-- PROJECT_REPORT.md
|
|-- data/
|   |-- Womens_Clothing_Reviews.csv
|
|-- outputs/
|   |-- age_group_analysis.csv
|   |-- age_rating_analysis.csv
|   |-- business_insights.csv
|   |-- business_recommendations.csv
|   |-- business_insights_report.txt
|   |-- correlation_matrix.csv
|   |-- department_performance.csv
|   |-- division_performance.csv
|   |-- positive_feedback_analysis.csv
|   |-- product_class_performance.csv
|   |-- rating_distribution.csv
|   |-- recommendation_summary.csv
|
|-- outputs/figures/
    |-- 21 generated PNG visualisations
```

### 10. How to Run the Project

1. Install Python and Jupyter Notebook.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Open the project folder.
4. Launch Jupyter Notebook.
5. Open CodeAlpha_DataVisualization.ipynb.
6. Run the notebook cells in order.

### 11. Limitations

- The analysis is based on the available historical customer review dataset.
- Missing review text limits text-based interpretation within this project.
- Customer ratings and recommendations represent the opinions of reviewers, not necessarily all customers.
- Correlation does not establish causation.
- Review volume alone does not establish sales volume or profitability.
- Departments with different numbers of reviews should be compared with appropriate caution.

### 12. Conclusion

This project demonstrates how data visualization can transform raw e-commerce customer reviews into useful business information.

Through 21 visualisations, statistical summaries, business insights and recommendations, the analysis provides a structured view of customer satisfaction and product review patterns.

The project demonstrates practical skills in data preparation, exploratory analysis, visual communication and data-driven business interpretation.

---

**Project:** Customer Satisfaction and Product Review Analytics

**Internship:** CodeAlpha Data Analytics Internship

**Task:** Task 3 - Data Visualization