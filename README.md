🌱 Sustainable Shopping Behaviour Analysis — Power BI Dashboard
📊 Project Overview

This project analyzes consumer shopping behaviors with a focus on sustainability and eco-conscious purchasing trends. Using Power BI, it visualizes key insights from data related to shopping habits, product preferences, and environmental awareness.

The goal is to help businesses and researchers understand how sustainability influences purchase decisions and identify actionable insights to promote greener consumer behavior.

🎯 Objectives

Analyze consumer demographics and their correlation with sustainable shopping habits.

Measure the proportion of eco-friendly purchases versus conventional items.

Identify factors influencing sustainable buying decisions (price, brand, awareness, etc.).

Provide interactive dashboards for data-driven decision-making.

🛠️ Tools & Technologies

Microsoft Power BI — For data modeling, visualization, and dashboard creation

Microsoft Excel / CSV — For initial data storage and cleaning

Power Query — Data transformation and ETL

DAX (Data Analysis Expressions) — For calculated measures and KPIs

📈 Dashboard Features
1. Overview Dashboard

Summary of key KPIs: total customers, % sustainable purchases, average spend

Trend analysis over time
2. Product & Category Analysis

Top-performing sustainable product categories

Correlation between price and sustainability preference

🧮 Key Metrics & DAX Measures

Example DAX formulas used in the report:

Sustainable Purchase % = 
DIVIDE(
    CALCULATE(COUNTROWS('Purchases'), 'Purchases'[Sustainability_Score] > 7),
    COUNTROWS('Purchases')
)

Avg Spend per Sustainable Purchase = 
CALCULATE(AVERAGE('Purchases'[Purchase_Amount]), 'Purchases'[Sustainability_Score] > 7)

🧠 Insights & Findings (Example)

Customers aged 25–40 show the highest engagement with sustainable products.

Income level is positively correlated with eco-friendly purchases.

Awareness campaigns significantly increase sustainable shopping rates.

🚀 How to Use

Open the .pbix file in Power BI Desktop.

Refresh the dataset connection (if applicable).

Navigate through report pages using the tabs at the bottom.

Use filters and slicers to interact with the data dynamically.

💡 Future Improvements

Integrate real-time data sources (e.g., Google Analytics, e-commerce APIs).

Include predictive modeling (using Python + Power BI integration).

Add regional insights for localization strategies.

🧾 License

This project is licensed under the MIT License
.

👤 Author

swetha manikandan
📧 swetha030405@gmail.com

🌍https://www.linkedin.com/in/swetha-manikandanm
