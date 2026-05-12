# 🦠 COVID-19 Global Health Data Analysis

## 📝 Project Overview
This project focuses on analyzing global COVID-19 data to extract meaningful insights regarding infection, recovery, and fatality rates. Using Python and Pandas, I cleaned and explored the dataset to understand how the pandemic impacted different World Health Organization (WHO) regions.

## 📊 Dataset
The dataset (`covid data set.csv`) contains global metrics on the pandemic. 
* **Key Features:** Country/Region, Confirmed Cases, Deaths, Recovered, Active Cases, WHO Region, and 1-week percentage increases.

## 🛠️ Tools & Libraries Used
* **Python 3**
* **Pandas & NumPy**: For data manipulation and metric engineering.
* **Matplotlib & Seaborn**: For statistical visualization and correlation analysis.

## 🚀 Key Insights & Steps Performed
1. **Data Preprocessing:** Standardized data types across 15 distinct features and handled missing values to ensure accurate calculations.
2. **Metric Engineering:** Calculated critical health ratios, including:
   * `Deaths / 100 Cases` (Case Fatality Rate)
   * `Recovered / 100 Cases`
   * `Deaths / 100 Recovered` (Measure of outcome severity)
3. **Correlation Analysis:** Analyzed how key metrics (Confirmed, Deaths, Recovered, Active) correlate with one another using statistical matrices.
4. **Regional Grouping:** Aggregated data by WHO Regions to compare global outcomes and active patient counts.

## 💡 How to Run
1. Clone this repository to your local machine.
2. Ensure you have Pandas, Matplotlib, and Seaborn installed.
3. Open `covid_analysis.ipynb` in Jupyter Notebook to view the code and visual insights.
