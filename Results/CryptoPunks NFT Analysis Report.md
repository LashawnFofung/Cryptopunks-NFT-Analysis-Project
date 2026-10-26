# CryptoPunks NFT Analysis — Queries & Results

[← Back to project overview](../README.md)

This report walks through 10 SQL questions about 19,920 CryptoPunks sales. For each question, it shows the original query, what the query returned (with a screenshot), and what the result means.

---

## Contents
- [Read This First: Data Issues](#read-this-first-data-issues)
- [Summary of Findings](#summary-of-findings)
- [Q1. Total sales](#q1-how-many-sales-are-in-the-dataset)
- [Q2. Top 5 most expensive sales](#q2-what-were-the-5-most-expensive-sales)
- [Q3. 50-sale moving average](#q3-what-is-the-50-sale-moving-average-price)
- [Q4. Average price per punk](#q4-what-is-each-punks-average-sale-price)
- [Q5. Sales by day of the week](#q5-how-do-sales-vary-by-day-of-the-week)
- [Q6. One-line sale summaries](#q6-can-each-sale-be-summarized-in-one-sentence)
- [Q7. Purchases by one wallet](#q7-what-did-one-specific-wallet-buy)
- [Q8. Highest and lowest price per punk](#q8-what-were-each-punks-highest-and-lowest-prices)
- [Q9. Most-sold punk each month](#q9-which-punk-sold-most-each-month)
- [Q10. Monthly sales volume](#q10-what-is-the-total-sales-volume-by-month)
- [Recommended Fixes](#recommended-fixes)

**Status key:** ✅ result is reliable · ⚠️ affected by the date issue; rerun after fixing

---

## Read This First: Data Issues

Reviewing the query outputs turned up two issues that affect several results.

**1. The sale dates were misread on import.** The source data stores dates as text in MM/DD/YY format (e.g., `12/09/21` for December 9, 2021). When loaded into MySQL as a date, they were read as YY/MM/DD instead, so `12/09/21` became **2012-09-21**. That's why outputs show years like 2001–2012: the "year" is really the month. Every query that sorts, groups, or filters by date is affected (Q3, Q5, Q9, Q10).

**2. Some sales are $0.** Zero-price transfers (for example, CryptoPunk #0, and sales to the `0x000…` address) pull down averages and minimums.

Results that don't depend on dates — sales counts, top sales, and per-punk prices (Q1, Q2, Q4, Q6, Q7, Q8) — are unaffected.

---

## Summary of Findings

| Finding | Evidence | Status |
|---|---|---|
| **19,920 sales** in the dataset | Q1 | ✅ |
| **Top sale: CryptoPunk #4156 at ~$11.1M** (2,500 ETH, Dec 9, 2021) | Q2 | ✅ |
| **All five top sales happened in 2021,** at $5.4M–$11.1M each, during the NFT boom | Q2 | ✅ |
| **#3100 and #7804 each sold for 4,200 ETH (~$7.54M) on the same day** (Mar 11, 2021) | Q2 | ✅ |
| **Highest average price: #4156 at ~$5.55M,** followed by #6275 (~$4.57M) | Q4 | ✅ |
| **Prices range from $0 to $11.1M,** so the market is extremely concentrated at the top | Q2, Q8 | ✅ |
| Day-of-week, monthly, and moving-average trends | Q3, Q5, Q9, Q10 | ⚠️ Rerun needed |

---

## Q1. How many sales are in the dataset?

**Status:** ✅ Reliable

```sql
/*Total number of sales within the specified period.*/
SELECT COUNT(*) AS total_sales
FROM cryptopunkdata;
```

**Result:** **19,920** sales.

<img src="../Images/Total%20Sales.png" width="420" alt="Query result: 19,920 total sales">

**Insight:** This is the baseline for every other analysis: each row is one sale.

---

## Q2. What were the 5 most expensive sales?

**Status:** ✅ Reliable

```sql
/*Identification of the top 5 most expensive transactions by USP price*/
SELECT
	name, 
	eth_price,
	ROUND(usd_price,0) AS usd_price_no_decimals, -- Rounds to 0 decimal places
	day
FROM 
	cryptopunkdata 
ORDER BY 
	usd_price DESC
LIMIT 5;
```

**Result**

| Rank | Punk | Price (ETH) | Price (USD) | Date |
|---|---|---|---|---|
| 1 | **CryptoPunk #4156** | 2,500 | **$11,102,350** | Dec 9, 2021 |
| 2 | CryptoPunk #3100 | 4,200 | $7,541,310 | Mar 11, 2021 |
| 3 | CryptoPunk #7804 | 4,200 | $7,541,310 | Mar 11, 2021 |
| 4 | CryptoPunk #8857 | 2,000 | $6,418,580 | Sep 11, 2021 |
| 5 | CryptoPunk #5217 | 2,250 | $5,362,808 | Jul 30, 2021 |

<img src="../Images/Top%205%20Most%20Expensive%20Cryptopunk%20NFT%20Transaction.png" width="700" alt="Query result: top 5 most expensive sales">

**Insight**
- **Every top sale happened in 2021,** the peak of the NFT boom.
- **ETH price and USD price tell different stories.** #3100 and #7804 sold for the most ETH (4,200 each), but #4156 is the top sale in dollars because ETH was worth much more in December than in March.
- **Two punks sold for identical prices on the same day,** which suggests a single buyer purchasing both.

---

## Q3. What is the 50-sale moving average price?

**Status:** ⚠️ Rerun needed — the query is correct, but it orders sales by the misread dates, so the averages aren't in true time order.

```sql
/*Calculation of a moving average of USD prices that averages the last 50 transactions.*/
SELECT
    name,
    eth_price,
 	ROUND(usd_price,0) AS usd_price_no_decimals, -- Revoved decimals from usd_price 
 	ROUND(AVG(usd_price) OVER
 		(ORDER BY day ASC, `utc_timestamp` ASC ROWS BETWEEN 49 PRECEDING
 		AND CURRENT ROW),0) AS moving_average_usd_price -- Removed decimals from moving average usd-price
 FROM 
 	cryptopunkdata
 ORDER BY 
 	day ASC, `utc_timestamp` ASC;
```

<img src="../Images/Calculating%20Moving%20Average%20USD%20Prices%20of%20Last%2050%20Transactions.png" width="700" alt="Query result: 50-sale moving average">

**Insight:** A moving average smooths out volatile single sales to show the price trend. The technique is sound: `AVG(...) OVER (ORDER BY ... ROWS BETWEEN 49 PRECEDING AND CURRENT ROW)`. Once dates are fixed, rerun it to see the real trend from 2018 through the 2021 boom.

---

## Q4. What is each punk's average sale price?

**Status:** ✅ Reliable

```sql
/*Determination of average sale prices for each NFT name. Sort descending. Name the average column as average_price.*/
SELECT 
	name,
	ROUND(AVG(usd_price),0) AS average_price
FROM 
	cryptopunkdata 
GROUP BY 
	name 
ORDER BY 
	average_price DESC;
```

**Result (top 5)**

| Rank | Punk | Average sale price |
|---|---|---|
| 1 | **CryptoPunk #4156** | **$5,551,175** |
| 2 | CryptoPunk #6275 | $4,568,500 |
| 3 | CryptoPunk #7804 | $3,770,655 |
| 4 | CryptoPunk #3100 | $3,770,655 |
| 5 | CryptoPunk #8857 | $3,210,128 |

<img src="../Images/AVG%20Sales%20Prices%20by%20name.png" width="700" alt="Query result: average sale price by punk">

**Insight:** Four of the top five punks by average price also appear among Q2's record sales. For #4156, #3100, and #7804, the average is about half the record price, so each also sold at least once for far less — a sign of how fast values rose in 2021.

---

## Q5. How do sales vary by day of the week?

**Status:** ⚠️ Rerun needed — `DAYOFWEEK()` runs on the misread dates, so the weekdays are wrong.

```sql
/*Analysis of sales volume, average ETH price, and USD Price by day of the week.
 * Order by the count of transactions in ascending order.
 */

SELECT 
	CASE 
		WHEN DAYOFWEEK(day) = 1 THEN 'Sunday'
		WHEN DAYOFWEEK(day) = 2 THEN 'Monday'
		WHEN DAYOFWEEK(day) = 3 THEN 'Tuesday'
		WHEN DAYOFWEEK(day) = 4 THEN 'Wednesday'
		WHEN DAYOFWEEK(day) = 5 THEN 'Thursday'
		WHEN DAYOFWEEK(day) = 6 THEN 'Friday'
		WHEN DAYOFWEEK(day) = 7 THEN 'Saturday'
		ELSE 'Unknown'
	END AS day_of_week,
	COUNT(*) AS number_of_sales,
	ROUND(AVG(eth_price),10) AS average_eth_price, -- Removed decimals if more than 10 places.
	CONCAT('$', FORMAT(AVG(usd_price),2)) AS average_usd_price -- Added '$' in front of value. Removed decimals if more than 2 places.
FROM 
	cryptopunkdata
GROUP BY 
	day_of_week 
ORDER BY 
	number_of_sales ASC;
```

<img src="../Images/Sales%20Volume%20%26%20Average%20ETH%20Price%20%26%20USD%20Price.png" width="700" alt="Query result: sales by day of the week">

**What the output shows:** counts from 813 (Thursday) to 1,262 (Monday), and average prices of ~$86K–$112K. The counts add up to **7,102 sales, not 19,920**, so this query ran on a partial table, and the weekday labels come from misread dates. **No weekday conclusions should be drawn until it's rerun.**

---

## Q6. Can each sale be summarized in one sentence?

**Status:** ✅ Reliable

```sql
/*Construction of a descriptive summary for each transaction.*/
SELECT
	CONCAT(
		name, ' was sold for $', FORMAT(ROUND(usd_price), 2),
		' to ', buyer_address,
		' from ', seller_address,
		' on ', day
	)	AS summary
FROM 
	cryptopunkdata;
```

<img src="../Images/Descriptive%20Summary%20for%20Each%20Transaction.png" width="700" alt="Query result: one-sentence summary for each sale">

**Insight:** `CONCAT` turns each row into a readable sentence (e.g., *"CryptoPunk #2354 was sold for $204,075.00 to 0xc66d… from 0x60e2… on …"*), which is useful for reports and audit trails. The output also reveals **$0 transfers**, such as sales to the `0x000…` address, which should be excluded from price statistics.

---

## Q7. What did one specific wallet buy?

**Status:** ✅ Reliable (dates in the output are misread)

```sql
/*Creation of a view called "1919_purchases" and contains any sales where
 * "0x1919db36ca2fa2e15f9000fd9cdc2edcf863e685" was the buyer. */
CREATE VIEW 1919_purchases AS
SELECT * FROM cryptopunkdata
WHERE 
	buyer_address = '0x1919db36ca2fa2e15f9000fd9cdc2edcf863e685';
```

```sql
/*To show 1919_purchases view in the current database.*/
SELECT * FROM 1919_purchases;
```

<img src="../Images/Creation%20of%20View.png" width="700" alt="Query result: purchases by wallet 0x1919…">

**Insight:** A view saves a reusable filter, here every purchase by wallet `0x1919db…f863e685`. The output shows a **very active buyer**, repeatedly paying 60–300 ETH ($189K to over $1.2M) per punk. Views like this make it easy to study whale behavior without rewriting the filter. *(The `day` column in this output also shows the misread years.)*

---

## Q8. What were each punk's highest and lowest prices?

**Status:** ✅ Reliable

```sql
/*Comparative analysis of highest and lowest sale prices for each NFT.
 * Formatted with commas and always 2 decimal places. */
SELECT 
	cryptopunkdata.name AS name,
	FORMAT(MAX(cryptopunkdata.usd_price),2) AS price,
	'highest' AS status
FROM 
	cryptopunkdata 
GROUP BY 
	cryptopunkdata.name
UNION ALL
SELECT 	
	name AS name,
	FORMAT(MIN(cryptopunkdata.usd_price),2) AS price,
	'lowest' AS status
FROM 
	cryptopunkdata 
GROUP BY 
	cryptopunkdata.name 
ORDER BY 
	name ASC, status ASC;
```

<img src="../Images/Comparative%20analysis%20of%20highest%20%26%20lowest%20sale%20price.png" width="700" alt="Query result: highest and lowest price per punk">

**Insight:** `UNION ALL` stacks each punk's maximum and minimum into one list. Some punks sold only once (same high and low), while others show wide swings — for example, **CryptoPunk #1000 ranged from $3,349 to $112,616**, more than 33×. The output also confirms **$0 sales** (CryptoPunk #0), so the market's true price floor is distorted by transfers.

---

## Q9. Which punk sold most each month?

**Status:** ⚠️ Rerun needed — the query includes a date-cleaning step, but the stored dates were already misread on import, so the months in the output are wrong.

```sql
/*Without comments
*Identification of the most sold NFT each month / year combination?*/

/*Clean the 'day' column to ensure consistent data format*/
WITH Cleaned_Data AS (
	SELECT
	    day,
	    name,
	    usd_price,
	    CASE  
	        WHEN STR_TO_DATE(day, '%m/%d/%y') IS NOT NULL THEN STR_TO_DATE(day, '%m/%d/%y') 
	        WHEN STR_TO_DATE(day, '%Y-%m-%d') IS NOT NULL THEN STR_TO_DATE(day, '%Y-%m-%d') 
	        WHEN STR_TO_DATE(day, '%m-%d-%y') IS NOT NULL THEN STR_TO_DATE(day, '%m-%d-%y') 
	        WHEN STR_TO_DATE(SUBSTRING_INDEX(day, ' ', 1), '%m/%d/%y') IS NOT NULL
	             THEN STR_TO_DATE(SUBSTRING_INDEX(day, ' ', 1), '%m/%d/%y')
	        ELSE NULL  
	    END AS cleaned_day
	FROM
	   cryptopunkdata
),
    
-- First step in multiple CTE is MonthlySales CTE - aggregrates the sales data.
Monthly_Sales AS (  
	SELECT
		DATE_FORMAT(cleaned_day, '%m/%y') AS sale_month_year, 
		name, 
		COUNT(*) AS nft_monthly_sales_count,  
		AVG(usd_price) AS average_monthly_usd_price  
	FROM
		Cleaned_Data  
	WHERE 
		cleaned_day IS NOT NULL  
	GROUP BY
		sale_month_year, name

),

-- Second step in multiple CTE is RankedMonthlySales CTE - ranks te NFTs within each sale_month_year based on their nft_monthly_sales_count.
Ranked_Monthly_Sales AS (
	SELECT 
		sale_month_year,
		name, 
		nft_monthly_sales_count,
		average_monthly_usd_price,
		ROW_NUMBER() OVER 
			(PARTITION BY sale_month_year ORDER BY nft_monthly_sales_count DESC, 
				name ASC)  
				AS rn  
	FROM
		Monthly_Sales
)

-- Third step/Final SELECT statement in multiple CTE - retrieves only the rows where ranked number (rn) is 1, 
-- effectively selecting the single most sold NFT for each month-year.
SELECT
	sale_month_year,
	name AS NFT_name,
	nft_monthly_sales_count AS sales_count_in_month,
	CONCAT('$', FORMAT(average_monthly_usd_price, 2)) AS price_in_usd 												
FROM 
	Ranked_Monthly_Sales
WHERE
	rn = 1 
ORDER BY 
	sale_month_year ASC; 
```

<details>
<summary>Show the fully commented version</summary>

```sql
/*Identification of the most sold NFT each month / year combination?
 * What was the name and the price in USD?
 * Order in chronological format
 * Multi-step query use of Commmon Table Expression (CTEs) to identify the most sold NFT for each month and year, 
 * 	along with its average price. 
 * First step is MonthlySales CTE - aggregrates the sales data.
 * Second step is RankedMonthlySales CTE - ranks te NFTs within each sale_month_year based on their nft_monthly_sales_count.
 * Third step/Final SELECT statement - retrieves only the rows where ranked number (rn) is 1, effectively selecting the single most sold NFT for each month-year.
 * %y is year
 * %m is (month)
 * %d is (date)*/

/*Clean the 'day' column to ensure consistent data format*/
WITH Cleaned_Data AS (
	SELECT
	    day,
	    name,
	    usd_price,
	    -- Attempt to convert 'day' using multiple formats, prioritizing your known format
	    CASE  -- Try MM/DD/YY first (your observed format)
	        WHEN STR_TO_DATE(day, '%m/%d/%y') IS NOT NULL THEN STR_TO_DATE(day, '%m/%d/%y') -- Add more WHEN clauses here if you identified other incorrect date formats in your data
	        																				-- For example, if some dates are 'YYYY-MM-DD':
	        WHEN STR_TO_DATE(day, '%Y-%m-%d') IS NOT NULL THEN STR_TO_DATE(day, '%Y-%m-%d') -- If some dates are 'MM-DD-YY':
	        WHEN STR_TO_DATE(day, '%m-%d-%y') IS NOT NULL THEN STR_TO_DATE(day, '%m-%d-%y') -- Handle cases where 'day' might be a full datetime string like 'MM/DD/YY HH:MM:SS'
	        WHEN STR_TO_DATE(SUBSTRING_INDEX(day, ' ', 1), '%m/%d/%y') IS NOT NULL
	             THEN STR_TO_DATE(SUBSTRING_INDEX(day, ' ', 1), '%m/%d/%y')
	        ELSE NULL  -- For any value that still doesn't match, return NULL
	    END AS cleaned_day
	FROM
	   cryptopunkdata
),
    
-- First step in multiple CTE is MonthlySales CTE - aggregrates the sales data.
Monthly_Sales AS (  
	SELECT
		DATE_FORMAT(cleaned_day, '%m/%y') AS sale_month_year, -- Formats the cleaned date into 'YY-MM' for grouping
		name, -- Uses 'name' column for NFT name
		COUNT(*) AS nft_monthly_sales_count,  -- Counts sales for each NFT per month/year
		AVG(usd_price) AS average_monthly_usd_price  -- Calculates average USD price for each NFT per month/year
	FROM
		Cleaned_Data  -- Selecting from the Cleaned_Data CTE
	WHERE 
		cleaned_day IS NOT NULL  -- Exclude rows where data cleaning failed 
	GROUP BY
		sale_month_year, name

),

-- Second step in multiple CTE is RankedMonthlySales CTE - ranks te NFTs within each sale_month_year based on their nft_monthly_sales_count.
Ranked_Monthly_Sales AS (
	SELECT 
		sale_month_year,
		name, 
		nft_monthly_sales_count,
		average_monthly_usd_price,
		ROW_NUMBER() OVER 
			(PARTITION BY sale_month_year ORDER BY nft_monthly_sales_count DESC, -- divides the data into separate groups for each month-year
																				-- ORDER BY ranks NFTs from highest sales count to lowest within each month-year group
				name ASC)  -- arranges NFTs by name alphabetically if two NFTs have the same nft_monthly_sales_count with same month-year
				AS rn  -- columns assigns a unique rank number to each NFT within montly group. The NFT with the highest sales count gets rn = 1
	FROM
		Monthly_Sales
)

-- Third step/Final SELECT statement in multiple CTE - retrieves only the rows where ranked number (rn) is 1, 
-- effectively selecting the single most sold NFT for each month-year.
SELECT
	sale_month_year,
	name AS NFT_name, -- renamed for clarity in output
	nft_monthly_sales_count AS sales_count_in_month,
	CONCAT('$', FORMAT(average_monthly_usd_price, 2)) AS price_in_usd -- Added '$' in front of value for usd_price. 
																	 -- Formated for easier readability. Removing decimals if more than 2 places.												
FROM 
	Ranked_Monthly_Sales
WHERE
	rn = 1 -- Filters to keep only the top-ranked NFT for each month-year
ORDER BY 
	sale_month_year ASC;  -- Ensures the final results are in chronological order by month-year	
```

</details>

<img src="../Images/Multiple%20CTE%20Most%20Sold%20NFT%20Each%20Month.png" width="700" alt="Query result: most-sold punk each month">

**Insight:** This is the most advanced query in the project: three CTEs that **clean dates → aggregate by month → rank with `ROW_NUMBER()`**, then keep the top punk per month. The output shows top punks selling **1 to 4 times in a month**, so some punks did change hands repeatedly. Because the month labels come from misread dates, rerun this after the fix to see which punks were most traded each real month.

---

## Q10. What is the total sales volume by month?

**Status:** ⚠️ Rerun needed — misread dates, and months sort alphabetically.

```sql
/*Calculation of total montly sales volume*/
SELECT
	DATE_FORMAT(day,'%Y-%M') AS month_year,
	ROUND(SUM(usd_price), -2) AS total_monthly_volume_rounded_hundreds
FROM 
	cryptopunkdata
GROUP BY 
	month_year 
ORDER BY 
	month_year ASC;
```

<img src="../Images/Calculation%20of%20Total%20Volume.png" width="700" alt="Query result: monthly sales volume">

**What went wrong:** the output shows months like *"2001-April"* and *"2001-August."* Two separate issues:
1. **Wrong years:** "2001" is really January (the misread date issue).
2. **Wrong order:** `'%Y-%M'` returns month *names*, so April sorts before January. Use `'%Y-%m'` (month numbers) instead.

---

## Recommended Fixes

**1. Re-import the data with the date as text, then convert it properly.**

```sql
-- After loading `day` as VARCHAR, add a real date column
ALTER TABLE cryptopunkdata ADD COLUMN sale_date DATE;

UPDATE cryptopunkdata
SET sale_date = STR_TO_DATE(day, '%m/%d/%y');   -- '12/09/21' → 2021-12-09
```

**2. Use `sale_date` everywhere dates matter.**

```sql
-- Q3: moving average in true time order
SELECT name, ROUND(usd_price) AS usd_price,
       ROUND(AVG(usd_price) OVER (ORDER BY sale_date, utc_timestamp
             ROWS BETWEEN 49 PRECEDING AND CURRENT ROW)) AS moving_avg_usd
FROM cryptopunkdata
ORDER BY sale_date, utc_timestamp;

-- Q5: day of week
SELECT DAYNAME(sale_date) AS day_of_week,
       COUNT(*) AS number_of_sales,
       ROUND(AVG(usd_price), 2) AS avg_usd_price
FROM cryptopunkdata
GROUP BY day_of_week
ORDER BY number_of_sales;

-- Q10: monthly volume, in calendar order
SELECT DATE_FORMAT(sale_date, '%Y-%m') AS month,
       ROUND(SUM(usd_price), -2) AS total_volume_usd
FROM cryptopunkdata
GROUP BY month
ORDER BY month;
```

**3. Exclude $0 transfers from price statistics, and add a summary query.**

```sql
SELECT COUNT(*)                 AS paid_sales,
       ROUND(SUM(usd_price))    AS total_volume_usd,
       ROUND(AVG(usd_price))    AS mean_price,
       ROUND(MIN(usd_price), 2) AS min_price,
       ROUND(MAX(usd_price))    AS max_price,
       ROUND(STDDEV(usd_price)) AS std_dev
FROM cryptopunkdata
WHERE usd_price > 0;
```

**4. Check the time column too.** `utc_timestamp` shows `00:00:00` for every row in Q7's output, so the time of day may also have been lost on import.
