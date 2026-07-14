# Python-Project---Goods-and-Service-Tax-GST-Returns-2017---2025
This project provides a comprehensive, data-driven analysis of India's Goods and Services Tax (GST) compliance and filing trends from its inception phases through recent years (2017–2025).By leveraging Python for data engineering, cleaning, and predictive feature creation, this repository uncovers systemic trends in taxpayer behavior, seasonal administrative loads, and geographic compliance disparities across states.

The core focus is to evaluate how compliance has scaled alongside the rapid expansion of India's formal economy and to pinpoint exact operational bottlenecks.

Objectives:

1. Investigate whether taxpayers have become more compliant over the years by tracking the shift from late filings to on-time filings.

2. Rank the states to identify which regions consistently hit their filing marks versus which states struggle with massive backlogs of unsubmitted returns.

3. Analyze how filing behavior changes based on the time of year (e.g., assessing if deadlines or festive periods cause predictable surges)

4. Measure the workload and performance distribution across the uniform economic quarters (Q1 through Q4) to see if specific quarters carry an unequal burden of tax activity.

5. Determine which specific return types dominate the filing ecosystem and how their volumes scale against overall compliance percentages.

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

Section 1: Track how the Late_Filing_Ratio has changed over the months from 2017 to 2025.:

<img width="870" height="479" alt="Trend of late tax filling" src="https://github.com/user-attachments/assets/8031382b-bc15-4fa6-a65b-3eafece7d679" />



Interpretation:

--2017 – 2020 (Baseline Phase): Late filings hover near zero, indicating a period where late metrics were either unrecorded or highly minimized.

--2020 – 2021 (Pandemic Shock): A massive, sudden spike occurs in mid-2020, capturing the direct disruption of COVID-19 lockdowns and extended government deadlines.

--2022 – 2024 (Volume Expansion): The line enters a steep, steady climb, peaking over 800. This reflects the massive growth of the Indian economy, where a rapidly expanding taxpayer base naturally drove up the absolute volume of late filings.

Section 2: Show which 10 states have the largest overall gap (Filing_Gap) of unsubmitted returns.:

<img width="937" height="479" alt="Top 10" src="https://github.com/user-attachments/assets/591641d1-73b9-4878-96dd-a8c79e3ab693" />


Interpretation:

Top Risk Zones: Maharashtra, Uttar Pradesh, and Tamil Nadu have the largest absolute filing gaps, with Maharashtra leading at over 1.5 crore ( 1.5×107 ) unfiled returns.Economic Scale Factor:

The states topping this list are India's major economic engines and most populous regions, meaning they naturally have a significantly larger baseline of registered taxpayers.

The Volume Split: High-volume states like Karnataka, Delhi, and West Bengal form a substantial middle tier, each missing around 80 lakh to 1 crore returns cumulatively.

Section 3: Compare the distribution of Total Returns Filed across different filing seasons to spot spikes.:

<img width="865" height="479" alt="Tax Return" src="https://github.com/user-attachments/assets/c385c4e3-0f29-44d0-9d82-bd298aaeeea8" />


Interpretation:

The Year-End Rush: "Fiscal Year End" shows a noticeably higher box and upper limit, proving that businesses systematically file significantly larger volumes of returns as the financial year closes out.

Stable Baselines: "Normal Month" and "Festive Season" share very similar, lower median lines, meaning typical consumer seasons don't fundamentally change the typical monthly filing baseline.

Massive Peak Outliers: Every single category contains an intense vertical stack of circles extending past 1.25 million returns. These represent explosive, record-breaking outlier months across specific heavy-industry states.


Section 4: Look at the total volume of returns filed across different quarters (Q1 to Q4) grouped by calendar year:

<img width="1183" height="584" alt="Q" src="https://github.com/user-attachments/assets/63df7a09-2ee4-4431-a906-7f694331eb56" />


Interpretation:

Strong Economic Growth: The steady, step-like increase in the height of the bar clusters from 2017 to 2024 visually demonstrates a massive long-term expansion in total formal economic activity and tax base enrollment.

Consistent Quarterly Pattern: In almost every financial year cluster, Q2, Q3, and Q4 show a steady sequential climb, with Q4 (the fiscal year-end quarter) consistently peaking as the heaviest operational volume period.

The 2024 Anomaly: There is a severe, dramatic drop in the Q4 bar for the 2024 cluster (dropping below 2 crore). This strongly indicates incomplete data collection or truncated records for that specific period in your current raw dataset.

Section 5: See which Return Type handles the highest average total returns filed.

<img width="984" height="484" alt="Avg Return" src="https://github.com/user-attachments/assets/f48aa808-3c72-49ad-ad6e-cb3ed170839b" />




Interpretation:

Dominance of Core Forms: The chart narrows down your data to the two main pillars of the GST ecosystem: GSTR-1 (outward supplies/sales) and GSTR-3B (monthly self-declared summary and tax payment).

GSTR-3B Leads Volume: GSTR-3B shows a noticeably higher average filing volume (peaking well over 200,000) compared to GSTR-1, indicating a slight structural gap or a higher frequency of self-assessment summaries being finalized.

Balanced Distribution: Both return forms handle massive operational weight, maintaining stable six-figure averages which confirms they are the core traffic drivers for the portal.

📈 Key Conclusions & Recommendations:

Infrastructure Scaling: Tax portal engines must structurally scale processing boundaries specifically around the March Fiscal Year-End window to mitigate systemic transaction loads.

Targeted Compliance Drives: Compliance recovery measures and automated SMS/email reminders should be geospatially targeted at high-volume deficits (e.g., Maharashtra and UP hubs) to maximize tax collection efficiency.

Data Normalization: Future repository updates will focus on normalizing late-filing counts against total active taxpayers per state to map true per-capita behavioral shifts.


#DataAnalytics #DataScience #PythonProgramming #DataVisualization #Pandas #NumPy #Matplotlib #Plotly #Seaborn #DataEngineering #ExploratoryDataAnalysis #PortfolioProject
