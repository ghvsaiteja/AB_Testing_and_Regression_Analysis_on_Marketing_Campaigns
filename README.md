# AB_Testing_and_Regression_Analysis_on_Marketing_Campaigns
A/B Testing and Regression Analysis on Facebook vs AdWords Marketing Campaigns.
Executive Summary

As a Product Analyst at a digital marketing agency, the objective was to determine which advertising platform—Facebook or AdWords—drives higher ROI through deeper engagement, better conversion, and cost efficiency.

Using real-world 2019 campaign data, this project performs A/B testing, exploratory data analysis (EDA), and regression modeling to guide product and marketing teams in data-driven decision-making for ad budget allocation.

Business Problem

The agency runs ads across multiple digital platforms for its clients, but ad spend allocation is inconsistent and intuition-based.
To maximize ROI, we need to:

Identify which platform yields more cost-effective conversions

Understand the relationship between ad spend, clicks, and conversions

Recommend budget adjustments and future campaign strategies

The key question:

“Which platform — Facebook or AdWords — provides higher engagement and conversion efficiency per dollar spent?”

Dataset Overview
Feature	Description
Date	Daily data for the year 2019
Ad Views	Number of times the ad was shown
Ad Clicks	Number of clicks generated
Ad Conversions	Successful conversions
Cost per Ad	Total cost of the campaign for that day
Click-Through Rate (CTR)	Clicks ÷ Views
Conversion Rate	Conversions ÷ Clicks
Cost per Click (CPC)	Cost ÷ Clicks

Total rows: 365 days

Campaigns analyzed: Facebook Ads and AdWords Ads

Methodology
1️⃣ Data Cleaning & Preparation

Removed currency symbols and converted cost columns into numeric format

Parsed dates into datetime objects

Calculated new metrics: CTR, Conversion Rate, and CPC if missing

Validated data consistency (no missing or duplicate days)

2️⃣ Exploratory Data Analysis (EDA)

Visualized distributions of clicks, conversions, and ad costs for both platforms

Compared average CTR, conversion rate, and CPC

Grouped conversion data into 4 performance buckets:

<6, 6–10, 10–15, and >15 conversions per day

3️⃣ A/B Testing

Defined the null hypothesis:

There is no significant difference in conversion rates between Facebook and AdWords.

Applied two-sample t-tests and p-value analysis to validate statistical significance.

Found that Facebook’s higher conversion rate was statistically significant (p < 0.05).

4️⃣ Regression Analysis

Built a linear regression model to understand how variables like cost and clicks impact conversions.

Used metrics such as R² score and RMSE to assess model performance.

Identified key predictors of conversion efficiency.

5️⃣ Insights & Recommendations

Created visual summaries (bar plots, histograms, and trend lines) for stakeholder communication.

ey Insights
Metric	Facebook	AdWords
Avg. Ad Views/day	2,180	4,717
Avg. Clicks/day	44	60
Avg. Conversions/day	11.7	5.9
Avg. CTR (%)	1.2	1.3
Avg. Conversion Rate (%)	34%	9%
Avg. CPC ($)	$3.9	$2.6

Interpretation:

📊 Facebook drives fewer clicks but double the conversions, indicating higher-quality engagement.

💰 AdWords has cheaper clicks but lower conversion efficiency.

⚙️ Regression shows conversion growth is more sensitive to cost changes on Facebook (i.e., investment scales better).

🧩 The distribution of conversions for Facebook is more balanced, while AdWords shows clustering at the lower end (<10)

Strategic Recommendations

Budget Allocation:
Redirect a higher proportion of ad spend to Facebook, where conversion quality is stronger.

Platform Optimization:

For AdWords: Refine keyword targeting and landing page relevance to improve conversion rate.

For Facebook: Maintain current creative and audience segmentation strategy.

Experimentation Framework:

Continue A/B testing monthly for new creatives and copy.

Introduce multi-variate testing to capture interaction effects (cost, audience segment, ad design).

Reporting Dashboard:
Build a live Power BI or Tableau dashboard to visualize daily CTR, CPC, and conversion performance.

Tech Stack
Category	Tools Used
Programming	Python (Pandas, NumPy, Matplotlib, Seaborn)
Statistical Analysis	SciPy, Statsmodels
Machine Learning	Scikit-learn (Linear Regression)
Visualization	Matplotlib, Seaborn
Data Handling	CSV file via Pandas

Key Visuals
Histogram — Click & Conversion Distribution

Shows that Facebook’s conversion distribution is more centered, indicating consistency.

Conversion Frequency Bar Chart

Compares how often each platform reached conversion buckets.

Regression Line

Visualizes cost vs conversion correlation — slope steeper for Facebook (stronger ROI impact).

Author

Hema Venkata Sai Teja Ginnegolla
🎓 M.S. Data Analytics Engineering, Northeastern University, Boston
