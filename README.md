# Python-Project---Goods-and-Service-Tax-GST-Returns-2017---2025
This project provides a comprehensive, data-driven analysis of India's Goods and Services Tax (GST) compliance and filing trends from its inception phases through recent years (2017–2025).By leveraging Python for data engineering, cleaning, and predictive feature creation, this repository uncovers systemic trends in taxpayer behavior, seasonal administrative loads, and geographic compliance disparities across states.

The core focus is to evaluate how compliance has scaled alongside the rapid expansion of India's formal economy and to pinpoint exact operational bottlenecks.

🛠️ Tech Stack & Architecture:

Language: Python

Data Libraries: pandas, numpy

Visualization: matplotlib, seaborn, plotly

Environment: Google Colab

🚀 Data Pipeline:

1. Data Ingestion & Schema:
The raw dataset contains chronological monthly tax return attributes split by state and filing type. The core schema processes the following primary attributes:

Temporal: Financial Year, Month

Geographical: Country, State Code, State

Operational: Return Type, Number Of Tax Payers Eligible To File, Number Of Tax Payers Filed By Due Date, Number Of Tax Payers Filed After Due Date, Total Returns Filed, Filing Percentage(%)

2. Data Cleaning & Imputation:
   
Handling Missing Values: Numeric taxpayer counts were highly skewed due to industrial scale disparities between states. Missing values in counts and percentage columns were systematically imputed using the Median to prevent outlier distortion. Categorical gaps were resolved using Mode or structural placeholders.

Datetime Unification: Parsed custom string formats (e.g., "January, 2026") using exact directives (format='%B, %Y') to generate a standardized GST_Date timeline object for precise time-series analysis.

3. Feature Engineering (Calculated Columns):
   
To extract deeper analytical layers, the following columns were engineered:

Financial_Year_Clean & Financial_Quarter: Maps dates to the Indian Fiscal Cycle (April–March) to isolate Q1 through Q4 behaviors.

Filing_Season: Categorizes peak transactional periods (Fiscal Year End, Festive Season, Normal Month).

Late_Filing_Ratio: Tracks the proportion of delayed returns

📊 Visualizations & Analytical Insights:

Section 1: Compliance Trajectory (Timeline Trend):

Insight: Shows a flat baseline up to mid-2020, followed by a sharp structural break during the COVID-19 pandemic due to relaxed compliance deadlines. Post-2022, the sharp linear upward climb highlights a massive scaling surge in absolute late filing volume as millions of new taxpayers integrated into the portal ecosystem.

Section 2: Regional Deficit Analysis (Top 10 States):

Insight: Isolates geographic risk profiles. Major economic powerhouses and heavily populated states—led by Maharashtra, Uttar Pradesh, and Tamil Nadu—register the largest cumulative Filing_Gap. This reveals that volume is directly tied to a state's baseline taxpayer registration scale.

Section 3: Seasonal Taxpayer Behavior (Distribution Distribution):

Insight: Advanced box plot distribution confirms a significant "Year-End Rush." The median and upper limits for return volumes spike dramatically during the Fiscal Year End (March) compared to standard months or festive periods, indicating predictable infrastructural stress phases.

Section 4: Quarterly Operational Filing Load:

Insight: Tracks macroeconomic velocity across uniform quarters. While showing stable step-like economic expansion from 2017 onwards, the visualization exposes a critical data anomaly/truncation in Q4 of 2024, showcasing data auditing capabilities.

Section 5: Portal Traffic Drivers by Return Type
Insight: Filters out administrative noise to evaluate system pillars. The analysis proves that GSTR-3B (summary tax payment filings) holds a higher operational volume average than GSTR-1 (sales declarations), establishing where portal optimization pays the highest dividends.

📈 Key Conclusions & Recommendations:

Infrastructure Scaling: Tax portal engines must structurally scale processing boundaries specifically around the March Fiscal Year-End window to mitigate systemic transaction loads.

Targeted Compliance Drives: Compliance recovery measures and automated SMS/email reminders should be geospatially targeted at high-volume deficits (e.g., Maharashtra and UP hubs) to maximize tax collection efficiency.

Data Normalization: Future repository updates will focus on normalizing late-filing counts against total active taxpayers per state to map true per-capita behavioral shifts.


#DataAnalytics #DataScience #PythonProgramming #DataVisualization #Pandas #NumPy #Matplotlib #Plotly #Seaborn #DataEngineering #ExploratoryDataAnalysis #PortfolioProject
