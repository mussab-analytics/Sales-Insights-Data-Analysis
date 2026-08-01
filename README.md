# Overview:
AtliQ Hardware is a computer hardware and peripherals company based in Delhi, India, with regional offices spread across the country. The sales director was struggling to understand how the business was actually performing. Instead of hard data, he was relying on verbal updates from regional managers and scattered Excel files, which meant decisions were being made on gut feeling rather than facts.

I worked on this project to solve exactly that problem. I turned raw sales data into a live, interactive Power BI dashboard that the sales director could use to make real time, data driven decisions.

# Problem Statement
The company had no centralized way to track:

1. Which customers were generating the most revenue
2. How sales were trending year over year
3. Which markets were underperforming

Regional managers gave inconsistent, sometimes exaggerated reports, and there was no single source of truth. The sales director needed a dashboard that could answer these questions instantly, without waiting on phone calls or emailed spreadsheets.

# My Approach
# 1. Connecting the Data

I connected Power BI directly to the MySQL database holding the company's sales records, instead of relying on manual CSV exports. This meant the dashboard could stay up to date as new data came in.

# 2. Data Modeling

The dataset followed a star schema — one central fact table (transactions) connected to four dimension tables:

1. Customers linked via customer code
2. Products linked via product code
3. Markets linked via market code
4. Date linked via transaction date

I built these relationships in Power BI's Model view, making sure each was a clean one-to-many relationship so filters would flow correctly from the dimension tables into the fact table.

# 3. Data Cleaning

While exploring the data, I found a few issues that needed fixing before the numbers could be trusted:

Two cities (New York and Paris) had no real transaction activity — since the business only operates in India, I filtered these out.
A small number of transactions were recorded in USD instead of INR. I created a normalized revenue column so all values were consistent in INR.

# 4. Building Measures with DAX

I created core measures to power the dashboard:

1. Total Revenue — sum of transaction revenue
2. Sales Quantity — sum of units sold

These measures automatically recalculate based on whatever filters (year, customer, market) are applied on the report page.

# 5. Building the Dashboard

The final dashboard includes:

KPI cards showing total revenue and total sales quantity
A revenue-by-customer breakdown
A sales-quantity-by-customer breakdown
A year slicer, so the sales director can click a specific year and instantly see revenue and quantity for that period only

# Outcome

The result was a self-service dashboard that replaced manual reporting. Instead of waiting on regional managers for verbal updates, the sales director could open the dashboard, click on a year or customer, and immediately see accurate revenue and sales quantity figures — cutting down the time spent gathering data and giving him a reliable basis for decisions.

# Tools Used

Power BI · MySQL · DAX · Power Query · Data Modeling (Star Schema)

# What I Learned

This project gave me hands-on experience with the full analytics workflow — from connecting to a live database, to cleaning and modeling data correctly, to writing DAX measures, to designing a dashboard that's actually usable by a non-technical stakeholder. It also reinforced why data modeling is the foundation of any Power BI project: get the relationships wrong, and every visual downstream becomes unreliable.
