# Customer_Behavior_Analysis
Data analytics project showcasing behavior analysis using Python, SQL and Power BI
# Customer Shopping Behavior Analysis

## Overview
This project explores customer shopping behavior using Python, PostgreSQL, and Power BI. The goal is to analyze customer purchasing patterns, identify meaningful insights, and present findings through an interactive dashboard and a business-oriented report.

The project follows an end-to-end data analysis workflow, from data loading and cleaning to SQL analysis and visualization.

## Dataset
The dataset contains **3,900 customer shopping records** with 18 columns describing customer demographics, shopping preferences, purchase details, and customer behavior.

Key attributes include:
- Customer ID, Age, and Gender
- Item Purchased and Category
- Purchase Amount and Review Rating
- Season, Size, and Color
- Subscription Status
- Discount and Promo Code Usage
- Previous Purchases and Purchase Frequency
- Payment Method and Shipping Type

## Tools & Technologies
- **Python** – Data loading, cleaning, and exploratory data analysis
- **Pandas & NumPy** – Data manipulation and preprocessing
- **Matplotlib & Seaborn** – Data visualization
- **PostgreSQL** – SQL querying and data analysis
- **SQLAlchemy & Psycopg2** – Python to PostgreSQL connection
- **Power BI** – Interactive dashboard development
- **Jupyter Notebook** – Analysis and documentation

## Project Workflow

### 1. Data Loading
- Imported the dataset into Python using Pandas
- Inspected the dataset structure, columns, and data types
- Reviewed summary statistics to understand the data

### 2. Exploratory Data Analysis (EDA)
- Analyzed customer demographics and purchasing behavior
- Explored product categories and shopping preferences
- Examined purchase amounts, ratings, and frequency
- Identified patterns and relationships within the dataset

### 3. Data Cleaning & Transformation
- Checked for missing values and data quality issues
- Handled missing review ratings using category-level median values
- Standardized column names for better readability
- Created additional features such as age groups and purchase frequency in days
- Removed redundant columns to improve data consistency

### 4. SQL Analysis using PostgreSQL
- Loaded the cleaned dataset into PostgreSQL
- Connected Python to PostgreSQL using SQLAlchemy and Psycopg2
- Used SQL queries to analyze customer behavior and purchasing trends
- Prepared aggregated data for reporting and visualization

### 5. Power BI Dashboard
- Built an interactive dashboard to visualize customer shopping behavior
- Presented key metrics and customer purchasing patterns
- Organized insights into clear and business-friendly visuals

### 6. Reporting
- Summarized the analysis process and key observations
- Presented findings in a structured report
- Highlighted insights to support data-driven business decisions

## Dashboard
The Power BI dashboard provides a visual overview of customer shopping behavior, purchasing patterns, and customer preferences.

## Results
The project demonstrates a complete data analysis workflow and provides a foundation for understanding customer shopping behavior.

Key outcomes include:
- Cleaned and structured customer shopping data
- Enhanced dataset with additional analytical features
- SQL-based analysis using PostgreSQL
- Interactive Power BI dashboard
- Business-oriented analytical report

## How to Run

### Prerequisites
Make sure you have installed:
- Python 3.x
- Jupyter Notebook
- PostgreSQL
- Power BI Desktop

### Steps

**1. Clone the repository**

```bash
git clone https://github.com/your-username/customer-shopping-behavior-analysis.git
cd customer-shopping-behavior-analysis
```

**2. Install Python dependencies**

```bash
pip install pandas numpy matplotlib seaborn sqlalchemy psycopg2-binary jupyter
```

**3. Load the dataset**

Place `customer_shopping_behavior.csv` in the project directory.

**4. Run the Python notebook**

```bash
jupyter notebook Customer_Behavior.ipynb
```

Run the notebook cells sequentially to perform data loading, EDA, cleaning, transformation, and database connection.

**5. Set up PostgreSQL**

- Create a PostgreSQL database named `customer_behavior`
- Update the database connection details in the notebook
- Load the cleaned dataset into PostgreSQL
- Execute the SQL analysis queries

**6. Open the Power BI dashboard**

Open `customer_behavior_dashboard.pbix` using Power BI Desktop and connect or refresh the data if required.

## Project Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── customer_shopping_behavior.csv
├── Customer_Behavior.ipynb
├── customer_behavior_dashboard.pbix
├── README.md
└── report.pdf
```

## Author
VEDANT SHINDE

Data Analysis | Python | SQL | PostgreSQL | Power BI


