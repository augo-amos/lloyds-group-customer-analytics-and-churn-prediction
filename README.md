# Lloyds Group Forage Project

## Project Overview
This project analyzes customer churn data for Lloyds Banking Group as part of the Forage virtual internship program. The analysis focuses on customer demographics and transaction history to identify patterns and insights that could help predict and prevent customer churn.

## Project Structure
```
Lloyds-Group-Forage-Project/
│
├── Lloyds_Group_Forage_Project.ipynb    # Main Jupyter notebook with analysis
├── Customer_Churn_Data_Large.xlsx       # Dataset (not included in repo)
├── README.md                            # Project documentation
└── requirements.txt                     # Python dependencies
```

## Dataset
The analysis uses an Excel file `Customer_Churn_Data_Large.xlsx` containing two sheets:
- **Customer_Demographics**: Customer information including Age, Gender, Marital Status, and Income Level
- **Transaction_History**: Customer transaction records including dates, amounts, and product categories

**Note**: The actual dataset file is not included in this repository due to privacy considerations.

## Analysis Steps

### 1. Data Loading and Exploration
- Import necessary libraries (pandas, numpy, matplotlib, seaborn)
- Load customer demographics and transaction history data
- Perform initial data exploration and basic information display

### 2. Data Cleaning and Preprocessing
- Check for missing values
- Handle data types (convert TransactionDate to datetime)
- Merge datasets for comprehensive analysis

### 3. Exploratory Data Analysis
- Customer demographics analysis:
  - Age distribution
  - Gender distribution
  - Marital status distribution
  - Income level distribution
- Transaction analysis:
  - Total spending by product category
  - Transaction trends over time

## Key Features
- Comprehensive data cleaning and preprocessing pipeline
- Visualizations using matplotlib and seaborn
- Customer segmentation analysis
- Transaction pattern identification
- Merged dataset for holistic customer view

## Requirements
To run this project, you'll need the following Python packages:

```bash
pandas>=1.3.0
numpy>=1.21.0
matplotlib>=3.4.0
seaborn>=0.11.0
openpyxl>=3.0.0
jupyter>=1.0.0
```

Install all dependencies using:
```bash
pip install -r requirements.txt
```

## Usage
1. Clone this repository
2. Ensure you have the dataset file `Customer_Churn_Data_Large.xlsx` in the project directory
3. Open the Jupyter notebook:
   ```bash
   jupyter notebook Lloyds_Group_Forage_Project.ipynb
   ```
4. Run the cells sequentially to reproduce the analysis

## Future Enhancements
- Implement machine learning models for churn prediction
- Add more sophisticated visualizations
- Incorporate additional data sources
- Create automated reporting dashboards

## About Forage
This project was completed as part of the Lloyds Banking Group Virtual Internship Program on Forage, providing practical experience in data analysis within the financial services industry.

## License
This project is for educational purposes as part of the Forage virtual internship program.
```

