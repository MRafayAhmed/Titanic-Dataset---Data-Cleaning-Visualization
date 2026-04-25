# Titanic-Dataset---Data-Cleaning-Visualization
## Project Steps (Explanation)

## 1. Load the Dataset
* We use `pandas` to load the Titanic dataset from a CSV file on your local machine.
* The dataset includes passenger details like age, sex, fare, survival status, etc.

## 2. Data Cleaning
a. Handle Missing Values
* Missing values in **numerical columns** are filled using the **median** (more robust to outliers).
* Missing values in **categorical columns** are filled using the **most frequent value (mode)**.
b. Remove Duplicates**
* Duplicate rows (if any) are removed using `drop_duplicates()` to avoid skewed analysis.
c. Manage Outliers**
* Outliers in numeric columns are removed using the **Interquartile Range (IQR)** method.
* This ensures extreme values don’t distort visualizations or statistical summaries.

## 3. Visualizations
a. Bar Charts (Categorical Variables)
* Visualize counts of categories (like `sex`, `embarked`, `pclass`, etc.) using bar charts.
b. Histograms (Numeric Variables)**
* Show the distribution and shape of numeric features (`age`, `fare`, etc.) using histograms with KDE curves.
c. Correlation Heatmap**
* Explore relationships between numeric features using a heatmap of their correlation matrix.

## 4. Summary of Insights**
* The final output includes written observations based on patterns discovered in the visualizations.


## How to Run the Script
1. Install Required Libraries (if not already installed):
   ```bash
   pip install pandas matplotlib seaborn scikit-learn
   ```
2. Place the CSV File:
* Make sure `tested.csv` is available at the path:
     ```
     C:/Users/Ansar-PC/Desktop/developerhub-data-analysis/tested.csv
     ```
3. Run the Script:
   * You can run the Python script using:
* **Command Line (CMD or PowerShell)**:
       ```bash
       python your_script_name.py
       ```
     * **Jupyter Notebook**: Paste the code into cells and run each step interactively.
     * **VS Code / PyCharm**: Open the script file and click Run.

## Observations (Insights from the Script)
1. Missing Data:
   * Several rows had missing values in `age`, `fare`, and possibly categorical fields like `embarked`.
   * These were successfully imputed to preserve dataset size and balance.
2. Duplicates:
   * Duplicate rows (if any) were removed to avoid bias in model training or analysis.

3. Outliers:
   * High fare or age outliers were removed to produce more reliable statistics and plots.
4. Bar Charts:
   * Most passengers were male.
   * `Pclass` and `embarked` had class imbalances worth noting.
5. Histograms:
   * `Age` was right-skewed, showing more younger passengers.
   * `Fare` had some extreme values, which justified outlier removal.
6. Correlation Heatmap:
   * Some positive correlations existed between features like `fare` and `pclass`.
   * Low correlations between features like `age` and `survived` suggest nonlinear or weak linear relationships
