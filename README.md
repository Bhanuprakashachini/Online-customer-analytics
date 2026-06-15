Online Retail II Customer Analytics Project

I built this project as an end-to-end analytics pipeline on the Online Retail II dataset, a real-world transactional e-commerce dataset covering December 2009 through December 2011. The work spanned data cleaning, exploratory analysis, RFM customer segmentation, cohort retention analysis, MRR tracking, and an interactive Power BI executive dashboard.


Executive Summary

I analyzed 5,864 unique customers who generated £16.36M in total revenue across a 24-month window for a UK-based wholesale e-commerce retailer. The business sold gift and homewares to resellers across more than 40 countries, with the UK accounting for the overwhelming majority of revenue.

The raw data came directly from an operational transaction system and reflected the full messiness of production data: duplicate records, missing identifiers, mislabeled countries, non-product entries mixed into the sales ledger, and negative quantities from returns. Getting the data to a usable state required a deliberate and methodical cleaning pipeline before any analysis could begin.

The analysis revealed a business with strong revenue concentration in its top customer tier, Champions at 21.4% of the base, but a critical retention problem. 40.7% of the customer base had churned, and monthly churn among active customers ran between 60 and 64 percent. Fixing retention was the highest-leverage opportunity I identified for this business.


Business Problems Addressed

The first problem I tackled was retention and churn visibility. The business had no structured view of which customers were slipping away versus remaining active. Without a defined churn threshold or customer status classification, there was no way to act before revenue was already lost. I built a churn flag based on no purchase activity within 180 days, a monthly customer status classification covering New, Retained, Resurrected, and Churned states, and a cohort-based retention matrix showing exactly how each acquisition month's customers decayed over time.

The second problem was customer value concentration. Not all customers were equal, but without segmentation the business could not distinguish its best customers from its worst. Marketing spend and re-engagement resources were likely spread uniformly across very different customer tiers. I scored every customer using RFM methodology on a five-point scale for each dimension, then collapsed those scores into eight actionable segments ranging from Champions to Lost, and attached a predicted 12-month LTV figure to each customer.

The third problem was revenue predictability. Monthly revenue fluctuated significantly, and there was no framework for understanding why. A revenue spike could have come from new customer acquisition, retention of existing customers, or resurrection of previously dormant accounts. I decomposed MRR each month into New MRR, Retained MRR, and Resurrected MRR, and calculated a separate Churned MRR figure representing revenue lost from silent customers.

The fourth problem was data quality. The raw source data was not fit for analysis in its original form. It contained structural issues, inconsistent labeling, and non-transactional rows mixed into the sales ledger that would have silently distorted any downstream metric. I built a reproducible cleaning pipeline that documented every transformation and used explicit flags for anomalous records rather than silently dropping them.


Key Business Insights

Over the 24-month period I analyzed, the business generated £16.36M from 5,864 unique customers, averaging £2,787 per customer. Monthly revenue ranged from £498K to £678K. For active customers only, the mean predicted 12-month LTV was £3,414.56.

On retention and churn, I found that 2,389 customers, or 40.7% of the base, had churned by the end of the dataset. The remaining 3,475, or 59.3%, were still active. The average monthly churn rate ran between 60 and 64 percent, and cohort retention at month one was only 35.3%. By month seven, cumulative LTV per customer had grown to £3,089.48.

The month-one retention rate of 35.3% was the most critical number I found in this dataset. It meant that nearly two-thirds of customers who made a first purchase never returned the following month. This was a classic e-commerce retention problem and the clearest signal for where the business needed to focus.

On segment performance, I identified 1,254 Champions making up 21.4% of the customer base, 953 Lost customers at 16.3%, 795 Hibernating at 13.6%, 722 in the Other category at 12.3%, 715 Potential Loyalists at 12.2%, 604 Loyal customers at 10.3%, 581 At Risk at 9.9%, and 240 New Customers at 4.1%.

The most important actions I identified from segmentation were as follows. Champions drove disproportionate revenue and any churn in that group was expensive to recover. The 581 At Risk customers had already demonstrated strong purchase frequency and high spend, meaning a targeted re-engagement campaign carried high ROI because the behavior was already established. The 715 Potential Loyalists were recent buyers with growing engagement, and converting them to a second or third purchase would move them into Loyal or Champion territory with compounding returns. The 1,748 customers across the Lost and Hibernating segments were worth one final win-back attempt before removing from active marketing spend entirely.

On geography, the customer base was heavily UK-concentrated. Secondary international markets included Germany, France, the Netherlands, Spain, Switzerland, Belgium, Portugal, and Australia. Over 50 countries appeared in the data, but international customers were individually low-volume. Market diversification risk was low in aggregate, but UK concentration risk was high.


Dataset Overview and the Messy Reality

I worked with the Online Retail II dataset from the UCI Machine Learning Repository. The raw file, stored at raw data/online_retail_II.csv, contained 1,067,371 rows across eight columns and ran approximately 91 MB in size. It covered December 2009 through December 2011.

This was a real extract from an operational transaction database, not a curated teaching dataset, and it reflected the full spectrum of problems found in production data.

The eight raw columns were Invoice, which held transaction IDs with a C prefix indicating cancellations; StockCode, which contained product codes mixed with non-product codes such as POST, DOT, M, D, S, C2, BANK CHARGES, AMAZONFEE, and PADS; Description, which held product names with whitespace padding and occasional garbage entries; Quantity, which held units purchased with negative values indicating returns or cancellations; InvoiceDate, which was a full timestamp; Price, which held unit price in GBP including £0.00 entries for free or adjustment items; Customer ID, which was a numeric identifier with 22% of rows having no value at all; and Country, which included non-standard values like EIRE, RSA, USA, Unspecified, European Community, and West Indies.

The quality issues I found were significant. There were 34,335 duplicate rows representing 3.2% of the data, which I dropped. There were 235,151 rows with missing Customer IDs representing 22% of the data, which I also dropped since revenue could not be attributed to a customer. I found whitespace padding in descriptions on 210,671 rows, which I stripped. There were 6,014 zero-price items which I flagged with an is_free column. There were 5,604 non-product transactions which I flagged with an is_non_product column. There were 19,104 cancellation records which I flagged with an is_cancellation column. And there were several non-standard country names which I standardized.

For country names, I remapped EIRE to Ireland, RSA to South Africa, USA to United States, Unspecified to null and removed it, European Community to Europe Other, and West Indies to Caribbean.

The non-product stock codes I identified and flagged were POST for postage charges, DOT for dotcom fees, M for manual adjustments, D for discounts, S for samples, C2 for carriage, BANK CHARGES for bank fees, AMAZONFEE for Amazon marketplace fees, and PADS for padding or adjustments. I flagged all of these with is_non_product equal to True and excluded them from all revenue and customer behavior calculations.

After cleaning I was left with 797,885 rows across 12 columns at approximately 82 MB, representing genuine product sales attributable to known customers.


Project Structure and File Locations

The project root contained this README, a Dashboard.png screenshot of the Power BI dashboard, and four Jupyter notebooks: Data_Cleaning.ipynb for Step 1, EDA.ipynb for Step 2, EDA_1.ipynb for Step 3, and month_fact.ipynb for Step 4.

The raw data folder held the original source file, online_retail_II.csv, at 1.07 million rows and 91 MB. This file should not be modified.

The cleaned data folder contained three output files. online_retail_clean.csv was the main cleaned dataset at 797,885 rows and 12 columns. customer_table.csv was the customer dimension table at 5,864 rows and 17 columns. monthly_fact.csv was the monthly fact table built for Power BI at 26,699 rows and 5 columns.

The Visualization folder contained power_bi_viz.pbix, the Power BI dashboard file at 675 KB.


Data Pipeline Walkthrough

I ran the four notebooks in sequence, each producing outputs consumed by the next.

In Data_Cleaning.ipynb I started with 1,067,371 raw rows and produced online_retail_clean.csv at 797,885 rows. I removed 34,335 exact duplicates, split InvoiceDate into separate date and Time columns, dropped 235,151 rows with null Customer IDs and converted the remaining IDs from float to Int64 as a nullable integer type, stripped whitespace from 210,671 description fields, standardized country names, and created three boolean flag columns for is_free, is_cancellation, and is_non_product.

The deliberate choice to flag rather than drop anomalous records was intentional. Cancellations, free items, and non-product transactions were real business events that could be relevant to some analyses such as return rate tracking or delivery cost analysis. Flagging them let downstream notebooks include or exclude them explicitly depending on the question being answered.

In EDA.ipynb I loaded the cleaned dataset and filtered to genuine product sales by excluding cancellations, non-products, and free items. I then built the retention framework by classifying each customer each month as New if it was their first purchase month, Retained if they had also purchased the previous month, Resurrected if they had purchased before but not in the immediately preceding month, or Churned if they had purchased previously but did not purchase that month.

I decomposed MRR each month into New MRR from first-time buyers, Retained MRR from continuously active customers, Resurrected MRR from returning dormant customers, and Churned MRR for revenue lost from customers who went silent.

I built a cohort retention matrix covering 325 cohort-period combinations across 25 months. Month zero was the acquisition month and month seven was the furthest cohort tracked. Retention at month one was 35.3%, and cumulative LTV grew from £712 at month zero to £3,089 at month seven.

In EDA_1.ipynb I scored every customer on Recency, Frequency, and Monetary dimensions. For Recency I used days since last purchase quantile-ranked from 1 to 5 with 5 being the most recent. For Frequency I bucketed order counts where 1 order mapped to level 1, 2 to 3 orders mapped to level 2, 4 to 5 orders mapped to level 3, 6 to 9 orders mapped to level 4, and 10 or more orders mapped to level 5. For Monetary I used total spend quantile-ranked from 1 to 5 with 5 being the highest spend. I combined these into a single RFM score using R times 100 plus F times 10 plus M, giving a possible range of 111 to 555.

I defined a customer as churned if their last purchase was more than 180 days before the dataset end date of December 9, 2011. This threshold reflected the wholesale purchase cycle for this type of business. A retail business with daily transactions would have used a much shorter window.

For predicted 12-month LTV I used the formula of total lifetime spend divided by tenure in months multiplied by 12. I applied this only to active customers. Churned customers received a predicted LTV of £0.00 and were excluded from forward-looking revenue forecasts. This was a conservative run-rate estimate rather than a probabilistic survival model.

In month_fact.ipynb I validated the monthly fact table by filtering to only rows where month_index was 0 or greater, ensuring no future-period rows contaminated the historical analysis loaded into Power BI.


Customer Segmentation

I defined eight segments based on RFM score thresholds and assigned every customer to exactly one.

Champions had Recency, Frequency, and Monetary scores all at 4 or above. They bought often, recently, and spent heavily. My recommended action was to reward and upsell them and position them as brand advocates.

Loyal customers had Recency at 2 or above, Frequency at 3 or above, and Monetary at 3 or above. They were consistent buyers with moderate recency. My recommendation was loyalty programs and early access offers.

Potential Loyalists had Recency at 3 or above, Frequency between 2 and 3, and Monetary at 2 or above. They showed a recent and growing purchase pattern. My recommendation was second-purchase incentives and onboarding nurture campaigns.

New Customers had Recency at 4 or above and Frequency of exactly 1. They had just made their first purchase. My recommendation was a welcome campaign and education on the full product range.

At Risk customers had Recency at 2 or below, Frequency at 3 or above, and Monetary at 3 or above. They had a strong purchase history but declining recency. My recommendation was a win-back campaign with direct outreach given their high historical value.

Hibernating customers had Recency, Frequency, and Monetary scores all at 2 or below. They showed low engagement across every dimension. My recommendation was light re-engagement or suppression from active campaigns.

Lost customers had Recency of 1 and Frequency of 1 regardless of Monetary. They had no meaningful recent activity. My recommendation was one final win-back attempt before marking them permanently inactive.

Other captured mixed profiles that did not fit cleanly into the above criteria. I recommended analyzing these as sub-cohorts individually.


Cohort and Retention Analysis

The datasets I produced for Power BI were as follows. fact_transactions.csv contained 776,624 rows at the individual transaction grain for ad hoc analysis. customer_monthly.csv contained 25,522 rows of customer behavior aggregated by month. mrr_monthly.csv contained 25 rows of monthly revenue decomposition across the New, Retained, Resurrected, and Churned categories. cohort_retention.csv contained 325 rows of retention rates by cohort month and period. dim_customer.csv contained 5,861 rows as the customer master dimension produced by EDA.ipynb. customer_table.csv contained 5,864 rows as the customer master with RFM scores produced by EDA_1.ipynb. monthly_fact.csv contained 26,699 rows as the validated monthly fact table for Power BI relationships.

The slight discrepancy between dim_customer.csv at 5,861 rows and customer_table.csv at 5,864 rows was due to different filtering applied in each notebook. customer_table.csv was the authoritative customer dimension for the Power BI dashboard.


Dashboard

The Power BI dashboard file was stored at Visualization/power_bi_viz.pbix. A screenshot was saved as Dashboard.png in the project root.

![Dashboard](Dashboard.png)

The dashboard connected to the cleaned data files and provided an interactive executive view of the customer base on a single sixteen-by-nine canvas, laid out as a KPI row above a two-by-two chart grid, with both slicers in a right-hand rail. I held to a deliberately restrained design system throughout: a light neutral background, a single accent color reserved only for KPI values and highlighted chart elements, muted greys for everything else, and white visual panels with consistent rounded borders. The goal was a dashboard that read as something a stakeholder would actually use, not a gallery of every chart I could produce.

Four KPI cards ran across the top, displaying Total Revenue at £16.36M, Total Customers at 5,864, Churn Rate at 40.7%, and Average Revenue per Customer at £2.79K.

Below them sat four charts, each chosen to answer a single question well. A Customers by Status donut split the base into Active and Churned, giving the 40.7% churn figure immediate visual weight. A Segment Value Map plotted all eight RFM segments by customer count against average revenue per customer, with bubble size representing total contribution and quadrant reference lines separating small-but-high-value segments from large-but-low-value ones; it exposed Champions as the lone high-value engine while the rest of the base clustered at low per-customer value. A Revenue Concentration chart drew cumulative revenue share against customer percentile as a Pareto curve, bowing far above a forty-five-degree equality line, showing that the top ten percent of customers accounted for roughly 63% of revenue. A Revenue Trend line tracked monthly revenue across the window, with the partial final month trimmed so the series would not read as a false decline.

Two slicers controlled the entire canvas. The Segment slicer allowed multi-select filtering across the eight RFM segments, and the Country slicer filtered by customer country. I kept country as a slicer rather than a chart on purpose: with the UK accounting for roughly 91% of customers, a country breakdown would have been one dominant bar beside a row of slivers, so a filter was the more honest and more useful treatment.

The cohort retention analysis described earlier in this README lived in the notebook layer and in cohort_retention.csv. For the executive dashboard I chose to foreground the concentration and churn story rather than the denser cohort matrix, which was harder to read at a glance in a single panel.

If the file paths need to be updated after moving the project, open power_bi_viz.pbix in Power BI Desktop, navigate to Home, then Transform Data, then Data Source Settings, update the folder path to point to the local cleaned data directory, and click Refresh to reload all tables.


Design Philosophy

I built the dashboard around a single principle: answer a few important questions extremely well rather than many questions poorly. Every visual on the canvas had to earn its place by answering a distinct business question, and anything that merely repeated information shown elsewhere was cut. An early revenue-by-segment bar chart was removed because segment revenue was already implied by the KPI cards and the segment slicer, and a country breakdown chart was rejected because the UK's roughly 91% share would have produced one dominant bar beside a row of slivers; country became a filter instead. Removing weak visuals mattered as much as choosing strong ones.

The aesthetic was deliberately minimal. I worked from a fixed design system rather than styling each visual independently: a light neutral background, one accent color used only for KPI values and the elements I wanted the eye drawn to, muted greys for supporting labels and gridlines, and white panels with a single consistent border treatment. I avoided default rainbow palettes, drop shadows, redundant axes, and decorative formatting. The result reads as one designed system rather than a collection of charts assembled separately, which is the difference between a dashboard that looks credible to a stakeholder and one that looks like a class exercise.

Visual hierarchy did the rest of the work. The KPI cards sit at the top so the headline numbers are read first, the four charts sit in a clean grid below them in a logical order, and the slicers are isolated in a rail so controls stay separate from content. Each chart type was chosen for its question rather than for variety: a Pareto curve for concentration because thousands of customers cannot be drawn as individual bars, a scatter value map for segments because it separates how many customers a segment holds from how much each one is worth, and a donut used only for the genuine two-part Active-versus-Churned split, the one case where a donut is the correct tool rather than a weak default.

I treated honesty in the visuals as part of the design as well. The revenue trend's partial final month was trimmed so it would not read as a real decline, the Pareto curve and its equality line share a single axis so the gap between them is true rather than an artifact of dual scales, and the retention measure was labeled as active-month retention rather than survival retention so the numbers would not be over-interpreted. A clean dashboard that quietly misleads is worse than a cluttered one that is correct. The minimalism was always in service of clarity, never decoration for its own sake.


Power BI DAX Measures and Calculated Columns

The dashboard's metrics were driven by a set of DAX measures stored in a dedicated _Measures table, plus two calculated columns on customer_table. The full inventory is below.

Total Revenue returned net revenue across all monthly transactions, with returns included as negatives, totaling approximately £16.36M.

```
Total Revenue = SUM ( monthly_fact[monthly_revenue] )
```

Total Customers returned the distinct customer count of 5,864.

```
Total Customers = DISTINCTCOUNT ( customer_table[Customer ID] )
```

Churn Rate % returned the share of customers flagged as churned, approximately 40.7%.

```
Churn Rate % =
DIVIDE (
    CALCULATE ( COUNTROWS ( customer_table ), customer_table[churned] = TRUE() ),
    COUNTROWS ( customer_table )
)
```

Avg Revenue per Customer divided total revenue by the distinct customer count, approximately £2.79K.

```
Avg Revenue per Customer = DIVIDE ( [Total Revenue], [Total Customers] )
```

Retention Rate returned the share of a cohort still active at a given month offset, dividing active customers at month N by the cohort's size at month 0. It originally powered the cohort retention matrix, which I later replaced with the customer concentration (Pareto) chart; the measure remains in the model.

```
Retention Rate =
DIVIDE (
    DISTINCTCOUNT ( monthly_fact[Customer ID] ),
    CALCULATE ( DISTINCTCOUNT ( monthly_fact[Customer ID] ), monthly_fact[month_index] = 0 )
)
```

Cumulative Revenue % returned the running share of revenue accumulated from the top spender down to the current percentile. It formed the Y-axis of the customer concentration (Pareto) curve.

```
Cumulative Revenue % =
VAR CurrentPctile = MAX ( customer_table[Spend Percentile] )
VAR CumRevenue =
    CALCULATE (
        SUM ( customer_table[total_spend] ),
        FILTER ( ALL ( customer_table ), customer_table[Spend Percentile] <= CurrentPctile )
    )
VAR TotalRev =
    CALCULATE ( SUM ( customer_table[total_spend] ), ALL ( customer_table ) )
RETURN
    DIVIDE ( CumRevenue, TotalRev )
```

Equality Line returned each percentile expressed as a fraction, drawing the 45-degree perfect-equality reference line on the Pareto chart against which the concentration curve is read.

```
Equality Line = DIVIDE ( MAX ( customer_table[Spend Percentile] ), 100 )
```

Two calculated columns on customer_table supported the dashboard.

Spend Percentile ranked every customer from 1 to 100 by total spend, with 1 representing the top one percent. It provided the X-axis for the Pareto chart.

```
Spend Percentile =
ROUNDUP (
    DIVIDE (
        RANKX ( customer_table, customer_table[total_spend], , DESC ),
        COUNTROWS ( customer_table )
    ) * 100,
    0
)
```

Customer Status converted the churned flag into a readable text label of Active or Churned. It served as the category field for the customer status donut.

```
Customer Status = IF ( customer_table[churned] = TRUE(), "Churned", "Active" )
```


Technology Stack

I built this project using Python 3.12 with pandas for data manipulation and numpy for numerical operations, running in Jupyter Notebook. The interactive dashboard was built in Power BI Desktop. The project was version-controlled with Git. Data was stored in CSV format for all source and analytical tables, and in the Power BI binary pbix format for the dashboard.


How to Run

To reproduce this project, Python 3.8 or later with pandas and numpy installed is required, along with Jupyter Notebook or JupyterLab and Power BI Desktop for the dashboard. Dependencies can be installed by running: pip install pandas numpy jupyter

The notebooks must be run in sequence because each step produces outputs consumed by the next.

First, run Data_Cleaning.ipynb. It reads from raw data/online_retail_II.csv and writes online_retail_clean.csv to the cleaned data folder.

Second, run EDA.ipynb. It reads online_retail_clean.csv and writes fact_transactions.csv, customer_monthly.csv, mrr_monthly.csv, cohort_retention.csv, and dim_customer.csv.

Third, run EDA_1.ipynb. It reads online_retail_clean.csv and writes customer_table.csv and a pre-filtered version of monthly_fact.csv to the cleaned data folder.

Fourth, run month_fact.ipynb. It reads and overwrites monthly_fact.csv, keeping only rows where month_index was 0 or greater.

Finally, open Visualization/power_bi_viz.pbix in Power BI Desktop, connect it to the cleaned data folder, and refresh all tables.


Data Notes and Caveats

Twenty-two percent of raw rows had no Customer ID and were dropped. These represented guest transactions or data entry gaps in the source system. Revenue figures in this project excluded these rows entirely, meaning total company revenue was higher than the £16.36M reported here.

Cancellation records with is_cancellation equal to True were present in online_retail_clean.csv but excluded from customer behavior metrics. Net revenue calculations that included returns would produce lower figures than the gross revenue figures reported here.

The predicted 12-month LTV was a simple annualized spend rate based on historical tenure, not a survival model or probabilistic CLV model. It was directionally correct for ranking customers relative to one another but should not be used as a financial forecast.

The 180-day churn threshold was a business-defined choice based on the wholesale purchase cycle for this type of business. A retail business with daily transactions would use a much shorter window of 30 to 60 days. This threshold should be validated with the business before operationalizing any segmentation based on it.

All recency and churn metrics were calculated relative to the dataset end date of December 9, 2011, which was the date of the last transaction in the dataset.
