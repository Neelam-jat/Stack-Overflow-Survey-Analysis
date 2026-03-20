# 📊 Stack Overflow Developer Survey Analysis (2024)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Pandas](https://img.shields.io/badge/Library-Pandas-orange)
![Analysis](https://img.shields.io/badge/Focus-Exploratory_Data_Analysis-green)

## 📖 Project Overview

Understanding the software development landscape is critical for both aspiring developers and hiring managers. This project performs an **Exploratory Data Analysis (EDA)** on the 2024 Stack Overflow Developer Survey, one of the most comprehensive datasets in the tech industry with over 89,000 respondents globally.

The goal was not just to visualize the data, but to answer specific, career-oriented questions about **compensation**, **remote work trends**, and **the value of formal education**.

---

## 🎯 Key Questions & Business Insights

This analysis sought to provide data-driven answers to the following questions:

### 1. Does Company Size Impact Salary?
*   **Hypothesis:** Larger companies pay more due to resources.
*   **Finding:** The data suggests a correlation, but mid-sized tech companies often compete aggressively on salary.
*   **Business Value:** Useful for job seekers deciding between startups vs. enterprise roles.

### 2. Is Remote Work Still the Norm?
*   **Hypothesis:** Post-pandemic, remote work is declining.
*   **Finding:** A significant portion of the workforce remains fully remote or hybrid.
*   **Business Value:** Helps companies benchmark their WFH policies against industry standards.

### 3. How Much Does Experience Actually Pay?
*   **Hypothesis:** Salary growth is linear with experience.
*   **Finding:** Salary jumps significantly in the first 5-10 years, then plateaus or grows slower.
*   **Technical Detail:** Used median values to avoid skew from extreme outliers (e.g., CEOs earning $5M+).

### 4. Is a Master's Degree Necessary?
*   **Hypothesis:** A Master's degree is required for high-paying roles.
*   **Finding:** The data indicates that while a Bachelor's is common, a Master's is not a strict requirement for the majority of professional developers. Practical skills and self-teaching (documentation, online courses) rank highly.

---

## 🛠️ The Technical Approach

This project utilized **Python** and the **Pandas** library for data manipulation.

### Data Cleaning Challenges
Real-world survey data is messy. Here is how I handled specific issues:

1.  **Salary Parsing:**
    *   **Problem:** Salaries were reported in different currencies and frequencies (Weekly, Monthly, Yearly).
    *   **Solution:** Utilized the `ConvertedCompYearly` column, where Stack Overflow pre-calculated the annualized USD equivalent using exchange rates.

2.  **Experience Formatting:**
    *   **Problem:** The `YearsCode` column contained strings like `"Less than 1 year"` and `"More than 50 years"`.
    *   **Solution:** Wrote a custom function to map these text values to floats (`0.5` and `50.0`) and converted the column to numeric type for correlation analysis.

3.  **Multiple Choice Responses:**
    *   **Problem:** Columns like `LanguageHaveWorkedWith` contained multiple values separated by semicolons (e.g., `Python;JavaScript;SQL`).
    *   **Solution:** Used the `.str.split(';', expand=True)` method to separate these into distinct rows/columns for accurate counting.

---

## 📂 File Structure

*   `Survey_Analysis.ipynb`: The main Jupyter Notebook containing all code, visualizations, and commentary.
*   `survey_results_public.csv`: The raw dataset (ensure this is in your local folder).
*   `survey_results_schema.csv`: The dictionary file explaining each column code.
*   `README.md`: This documentation file.

---

## 🚀 How to Replicate

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/YourUsername/StackOverflow_Survey_Analysis.git
    ```
2.  **Install Dependencies:**
    ```bash
    pip install pandas matplotlib
    ```
3.  **Run the Analysis:**
    Open the `.ipynb` file in Jupyter Notebook or VS Code and run all cells.

---

## 🔮 Future Improvements

If I had more time, I would expand this project by:

*   **Visualizing the Data:** Using `Matplotlib` or `Seaborn` to create box plots for salary distributions by country.
*   **Machine Learning:** Building a **Salary Prediction Model** (Linear Regression) to predict a developer's expected salary based on their Country, Years of Experience, and Education Level.

---

**Author:** Neelam
**Tools:** Python, Pandas, Jupyter
