
An end-to-end data analytics project focused on identifying key variables in revenue growth and common trends in customer behavior. This project demonstrates a complete analytics workflow—from raw data ingestion and cleaning in Python, to database querying in PostgreSQL, interactive visualization in Power BI, and executive storytelling via a written report and Gamma presentation.

Dataset

• Source: [cleaned_shopping_behavior.csv]
• Size: [ 3900 rows and 20 columns]

Tools & Technologies

• Python (Pandas,): Data loading, exploratory data analysis (EDA), and data cleaning.
• PostgreSQL: Relational database storage, data validation, and business metric querying.
• Power BI: Data modeling, DAX calculations, and interactive dashboard development.
• Gamma: AI-assisted executive presentation deck creation.
• Microsoft Word / Google Docs / PDF: Comprehensive written findings and business recommendations report.

Project Workflow & Steps

1. Data Loading & EDA (Python): Imported the raw dataset into a Jupyter Notebook to inspect data types, summary statistics, distributions, and initial correlations.
2. Data Cleaning & Preprocessing (Python): Handled missing values, removed duplicates, standardized column formats, and exported the cleaned dataset for database ingestion.
3. Database Querying (PostgreSQL): Loaded the cleaned data into a PostgreSQL database and wrote SQL queries (using CTEs, window functions, and aggregations) to answer core business questions.
4. Dashboard Development (Power BI): Connected Power BI to the PostgreSQL database, built custom DAX measures, and designed an interactive multi-page dashboard.
5. Reporting & Presentation (Report & Gamma): Synthesized the technical findings into a formal business report and built a concise, stakeholder-ready slide deck using Gamma.

Dashboard

The interactive Power BI dashboard provides stakeholders with dynamic filtering across Categories, Age groups, Subscriptiong status and shipping types. 


Key Results & Insights

1.)Nurture the Loyal & Returning Base: Repeat buyers (Returning and Loyal segments) generate the overwhelming majority of total revenue. Implementing targeted loyalty rewards for Returning shoppers (2–10 purchases) creates a clear bridge into the high-retention Loyal tier (>10 purchases).
2.)Convert High-Frequency Buyers into Subscribers: Repeat shoppers with more than 5 previous purchases represent prime candidates for subscription enrollment—offering targeted perks (such as free Express shipping) can lift recurring revenue.
3.)Audit High-Discount Products: Products with unusually high discount_applied rates should be reviewed for margin erosion; bundling them with full-price bestsellers can protect profitability while maintaining volume.
4.)Double Down on Top-Performing Categories & Demographics: Align seasonal ad spend and inventory depth with the highest-grossing age_group cohorts and top-ranked category items identified in SQL.
