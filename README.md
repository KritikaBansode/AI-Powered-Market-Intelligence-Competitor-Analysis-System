# AI-Powered Market Intelligence & Competitor Analysis System

## Project Overview

The **AI-Powered Market Intelligence & Competitor Analysis System** is a data analytics project designed to analyse Google Play Store applications, evaluate competitor performance, understand customer sentiment, and identify common customer complaints.

The project uses Python, SQL, Natural Language Processing (NLP), and Power BI to transform raw application and customer review data into meaningful business insights.

## Objectives

- Analyse application performance using ratings, installs, reviews, and pricing.
- Identify top-performing competitors across different app categories.
- Analyse customer feedback using sentiment analysis.
- Identify frequently reported customer complaints.
- Build interactive dashboards to communicate business insights.
- Support data-driven product and business decisions.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data processing and analysis |
| Pandas, NumPy | Data cleaning and manipulation |
| Matplotlib, Seaborn | Exploratory data analysis and visualization |
| TextBlob / NLP | Sentiment analysis |
| SQLite | Database management and SQL analysis |
| SQL | Business queries and competitor analysis |
| Power BI | Interactive business intelligence dashboards |
| Excel | Data validation and reporting |
| Jupyter Notebook | Development environment |

## Dataset

The project uses publicly available Google Play Store datasets from Kaggle.

**Dataset:** Google Play Store Apps and User Reviews

The datasets contain information such as:

### Apps Dataset
- Application name
- Category
- Rating
- Number of reviews
- Installs
- Price

### User Reviews Dataset
- Application name
- Translated review
- Sentiment
- Sentiment polarity
- Sentiment subjectivity

## Project Workflow

### 1. Data Collection
- Downloaded publicly available Google Play Store datasets.
- Loaded CSV files into Python using Pandas.

### 2. Data Cleaning and Preprocessing
- Handled missing values.
- Removed duplicate records.
- Converted rating, reviews, installs, and price into appropriate numeric formats.
- Cleaned application and customer review data.

### 3. Exploratory Data Analysis (EDA)
- Analysed application ratings.
- Compared application categories.
- Identified popular applications based on installs.
- Examined customer review patterns.

### 4. Customer Sentiment Analysis
- Analysed customer feedback.
- Classified reviews into positive, negative, and neutral sentiment.
- Explored frequently occurring customer complaints.

### 5. SQL Business Analysis
Used SQLite to store processed datasets and perform business queries.

Key analyses:
- Top 10 applications based on installs.
- Customer sentiment by application.
- Most common customer complaints.
- Competitor performance by category.

### 6. Power BI Dashboard

The planned dashboard includes three analytical sections:

**Market Overview**
- Total applications
- Average application rating
- Total installs
- Category-wise application distribution

**Competitor Analysis**
- Top-performing applications
- Application rating comparison
- Category-wise competitor performance

**Customer Sentiment**
- Positive, negative, and neutral reviews
- Negative review percentage
- Common customer complaints
- Sentiment distribution by application

## Business Questions Answered

1. Which applications have the highest number of installs?
2. Which categories have the highest average ratings?
3. Which applications receive the most negative feedback?
4. What are the most common customer complaints?
5. How does customer sentiment vary across applications?
6. Which competitors demonstrate strong market performance?

## Project Structure

```text
AI-Market-Intelligence/
│
├── AI_Market_Intelligence.ipynb
│
├── cleaned_apps.csv
├── cleaned_reviews.csv
│
├── market_intelligence.db
│
├── top_competitors.csv
├── sentiment_analysis.csv
├── complaints_analysis.csv
├── category_analysis.csv
│
├── PowerBI/
│   └── Market_Intelligence_Dashboard.pbix
│
└── README.md
```

*Add the Power BI file and SQL output CSV files as they are created.*

## How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/KritikaBansode/AI-Market-Intelligence.git
```

### Step 2: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn textblob scikit-learn
```

### Step 3: Download the Dataset

Download the Google Play Store dataset from Kaggle and place the CSV files in the project directory.

### Step 4: Open Jupyter Notebook

```bash
jupyter notebook
```

Open `AI_Market_Intelligence.ipynb` and execute the notebook cells in order.

### Step 5: Perform SQL Analysis

Use SQLite to create the Apps and Reviews tables and execute the business analysis queries.

### Step 6: Build the Power BI Dashboard

Import the processed CSV files into Power BI Desktop and create interactive reports.

## Expected Business Impact

The project aims to help businesses:

- Understand competitor performance.
- Identify customer satisfaction trends.
- Discover common product issues.
- Evaluate application market performance.
- Make data-driven product improvement decisions.

## Limitations

- The project uses a publicly available historical dataset, which may not represent current market conditions.
- Sentiment analysis can misinterpret sarcasm, context, and ambiguous reviews.
- Keyword-based complaint classification may not identify every customer issue.
- Findings depend on the quality and coverage of the source data.

## Future Enhancements

- Integrate live data through REST APIs where available.
- Implement LLM-based customer feedback summarization.
- Improve complaint classification using machine learning.
- Automate periodic market intelligence reports.
- Enhance Power BI dashboards with additional KPIs.

## Author

**Kritika Dattu Bansode**

B.E. Artificial Intelligence and Data Science

GitHub: [KritikaBansode](https://github.com/KritikaBansode)

LinkedIn: [Kritika Bansode](https://www.linkedin.com/in/kritika-bansode-062657281/)

---

*This project is developed for learning and demonstrating practical skills in Data Analytics, SQL, Natural Language Processing, and Business Intelligence.*
