Power BI - Pizza Sales Analysis Dashboard
This project presents a comprehensive sales analysis dashboard for a fictional pizza restaurant, built using Microsoft Power BI. The goal was to transform raw sales data into actionable insights for business growth. The dashboard provides a high-level overview of key performance indicators (KPIs) and allows for a deep dive into sales trends over time, product performance, and daily operational patterns.

You can view the final dashboard in the screenshots below.

Final Dashboard![alt text](main.PNG)


Problem Statement
The management needed to move beyond raw sales figures and understand the core drivers of their business. They needed answers to critical questions such as:

What are our overall sales performance and key metrics?

How do our sales fluctuate throughout the year?

Which pizza categories and specific products are our bestsellers?

What are our busiest days of the week, and how can we optimize staffing and inventory accordingly?

Tools Used
Power BI Desktop: For data modeling, analysis, and visualization.

Power Query Editor: For data cleaning, transformation, and feature engineering.

Data Cleaning and Transformation
The initial dataset, while rich, contained several inconsistencies that needed to be addressed before any analysis could be performed. This was a critical phase of the project.

1. Handling Inconsistent Date Formats:

Challenge: The order_date column contained mixed date formats (e.g., DD-MM-YYYY, M/D/YYYY, and dates with - vs. / separators). This caused Power BI to misinterpret the column as text, leading to incorrect chronological sorting.

Solution:

Used Replace Values in Power Query to standardize separators from - to /.

Leveraged the Change Type -> Using Locale feature to correctly parse all dates. By setting the locale to English (United Kingdom), we instructed Power BI to interpret ambiguous dates in Day/Month/Year format, which resolved all DataFormat.Error issues.

Feature Engineering
To answer deeper business questions, new data columns (features) were engineered from the existing data:

1. Day Name Extraction:

A Day Name column was extracted from the order_date column using the built-in Date functions in the "Add Column" tab.

2. Custom Week Sort Order:

Challenge: By default, Power BI sorts text fields alphabetically (e.g., Friday, Monday, Saturday...). To display the days of the week in a custom chronological order (starting from Saturday), a helper column was needed.

Solution:

A Conditional Column named Custom Week Sort was created. This column assigned a numerical value to each day of the week (Saturday = 1, Sunday = 2, ..., Friday = 7).

The Day Name column was then sorted based on the Custom Week Sort column using the Sort by Column feature in the Data Model. This ensured all visuals correctly displayed the week in our desired order.

Key Insights from the Dashboard
The final interactive dashboard revealed several key business insights:

Peak Sales Period: July is the highest-grossing month, indicating a potential summer season rush. Sales see a gradual decline into the autumn, with October being the lowest point.

Top Performing Category: The "Classic" category is the most significant revenue driver, outperforming Supreme, Chicken, and Veggie categories.

Bestselling Product: Within the top-performing Classic category, "The Classic Deluxe Pizza" is the single most profitable pizza.

Busiest Day of the Week: Friday is consistently the busiest day, generating the most revenue, followed closely by Thursday. Business slows down considerably on Sunday.

These insights can be used to make informed, data-driven decisions regarding marketing campaigns (e.g., promotions for autumn months), inventory management (stocking up for Classic Deluxe ingredients), and staff scheduling (allocating more resources for Fridays).