<div align="center">

# 🖼️ CryptoPunks NFT Market Analysis
### How big, volatile, and concentrated is the CryptoPunks market? A SQL deep dive into 19,920 sales

**SQL · MySQL · DBeaver** · Completed July 2025

[![Results](https://img.shields.io/badge/Queries_&_Results-Read-2EA44F?style=flat&logo=github&logoColor=white)](Results/CryptoPunks%20NFT%20Analysis%20Report.md)
[![Data Portfolio](https://img.shields.io/badge/Data_Portfolio-View-6E40C9?style=flat&logo=github&logoColor=white)](https://github.com/LashawnFofung/Data-Analysis-Portfolio)

</div>

---

## Contents
[TL;DR](#tldr) · [Background](#background) · [Dataset](#dataset) · [Key Findings](#key-findings) · [Questions Answered](#questions-answered) · [SQL Techniques](#sql-techniques) · [Data Notes & Next Steps](#data-notes--next-steps) · [Files](#files)

---

## TL;DR

| | |
|---|---|
| **Question** | How big, volatile, and concentrated is the market for CryptoPunks, one of the best-known NFT collections? |
| **Data** | 19,920 CryptoPunks sales with prices in ETH and USD, buyers, sellers, and dates |
| **Headline** | **About $3.53B** traded. The **mean sale (~$177K) is more than 3× the median (~$56K)**: a few huge sales distort the "average." |
| **Top sale** | **CryptoPunk #5822 at ~$23.7M** |
| **Skills** | Aggregations, window functions (moving average, `ROW_NUMBER`), multi-step CTEs, date cleaning, views, `UNION ALL`, `CASE` |

---

## Background

An **NFT (non-fungible token)** is a digital asset that records ownership of a unique item on a blockchain. **CryptoPunks** is a collection of 10,000 unique pixel-art characters, each numbered (for example, *CryptoPunk #5822*).

Because every blockchain sale is public, NFT markets produce rich, transparent data. This project uses SQL to measure the size of the CryptoPunks market, how prices are distributed, and how often individual punks trade.

---

## Dataset

| | |
|---|---|
| **Rows** | 19,920 sales |
| **Columns** | 9 |
| **Period** | Sales from January 2018 (see [Data Notes](#data-notes--next-steps) on the end date) |

| Column | Description |
|---|---|
| `buyer_address` | Buyer's blockchain wallet address |
| `seller_address` | Seller's blockchain wallet address |
| `eth_price` | Sale price in Ethereum (ETH) |
| `usd_price` | Sale price in US dollars |
| `day` | Sale date (stored as text, MM/DD/YY) |
| `utc_timestamp` | Sale time (UTC) |
| `token_id` | The punk's unique ID |
| `transaction_hash` | Unique blockchain transaction ID |
| `name` | The punk's name, e.g., "CryptoPunk #1234" |

---

## Key Findings

### 💰 A multi-billion-dollar market
- **About $3.53 billion** (1.35 million ETH) changed hands across 19,920 sales.

### 📊 Prices are extremely skewed
| Measure | Value |
|---|---|
| Mean sale | ~$177,358 |
| **Median sale** | **~$55,776** |
| Highest sale | ~$23.7M |
| Standard deviation | ~$405,108 |

The mean is more than **3× the median**, so the "average" price is misleading: a small number of record sales pull it up. The median is a better measure of a typical sale.

### 🏆 A few punks command extreme prices
| Rank | Punk | Sale price |
|---|---|---|
| 1 | **CryptoPunk #5822** | **~$23.7M** |
| 2 | CryptoPunk #5577 | ~$7.82M |
| 3 | CryptoPunk #3100 | ~$7.58M |

- Some punks consistently sell high: **CryptoPunk #7078** averages over **$2.8M** per sale.

### 🔁 Individual punks rarely trade often
- In nearly every month, the most-traded punk sold **only once**. Owners tend to hold rather than flip, so the market is broad but individual tokens are illiquid.

---

## Questions Answered

All queries, results, and screenshots are in the **[Queries & Results report](Results/CryptoPunks%20NFT%20Analysis%20Report.md)**.

| # | Question | Technique |
|---|---|---|
| 1 | How many sales are in the dataset? | `COUNT` |
| 2 | What were the 5 most expensive sales? | `ORDER BY` · `LIMIT` |
| 3 | What's the 50-sale moving average price? | Window function (`AVG … OVER … ROWS BETWEEN`) |
| 4 | What's each punk's average sale price? | `GROUP BY` · `AVG` |
| 5 | How do volume and price vary by day of the week? | `CASE` · `DAYOFWEEK` |
| 6 | Can each sale be summarized in one sentence? | `CONCAT` · `FORMAT` |
| 7 | What did one specific wallet buy? | `CREATE VIEW` |
| 8 | What were each punk's highest and lowest prices? | `MAX` / `MIN` · `UNION ALL` |
| 9 | Which punk sold most each month? | Multi-step CTE · date cleaning · `ROW_NUMBER` |
| 10 | What's the total sales volume by month? | `DATE_FORMAT` · `SUM` |

---

## SQL Techniques

| Technique | Where |
|---|---|
| Aggregations (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`) | Q1, Q4, Q8, Q10 |
| Window functions (`AVG … OVER`, `ROW_NUMBER`) | Q3, Q9 |
| Common table expressions (3-step CTE) | Q9 |
| Date cleaning (`STR_TO_DATE` across mixed formats) | Q9 |
| Conditional logic (`CASE`) | Q5, Q9 |
| Views (`CREATE VIEW`) | Q7 |
| Set operations (`UNION ALL`) | Q8 |
| String building (`CONCAT`, `FORMAT`) | Q6 |

---

## Data Notes & Next Steps

Reviewing the outputs turned up issues worth fixing, which are a normal part of working with real-world data:

| Issue | Effect | Fix |
|---|---|---|
| **`day` is stored as text (MM/DD/YY)** | Queries that use it directly misread the dates. The monthly volume output shows years like "2001" and "2002," which are really months. Day-of-week (Q5) and the moving-average order (Q3) are affected too. | Convert once with `STR_TO_DATE(day, '%m/%d/%y')`, as Q9 already does, and use that clean date in every query |
| **Monthly volume sorts alphabetically** | `'%Y-%M'` gives month *names*, so April sorts before January | Group and sort by `'%Y-%m'` (month numbers) |
| **Some sales are $0** | Zero-price transfers (some to the 0x000… address) pull down averages and minimums | Filter `usd_price > 0` for price statistics |
| **End date** | The README listed 2018–2021, but the record #5822 sale is widely reported as February 2022, and Q3's write-up mentions January 2022 | Confirm the date range once dates are cleaned |
| **Data file** | `Data/cryptopunkdata.csv` in this repo is empty | Re-upload the CSV so others can reproduce the analysis |

Findings above that don't depend on dates (totals, price distribution, top sales, and per-punk averages) are unaffected. Day-of-week and monthly trends will be added once the date fix is applied.

---

## Files

| Folder | What's inside |
|---|---|
| [`Results/`](Results) | The full report: each question, its SQL, the result, and the insight |
| [`Images/`](Images) | Screenshots of each query and its output |
| [`Data/`](Data) | `cryptopunkdata.csv` (needs re-upload) |

**To reproduce:** load the CSV into MySQL as a table named `cryptopunkdata`, then run the queries from the [results report](Results/CryptoPunks%20NFT%20Analysis%20Report.md).

**Tools:** MySQL · DBeaver

<div align="center">

**Lashawn Fofung** · Technical Product Manager · [LinkedIn](https://www.linkedin.com/in/lashawnfofung/) · [Data Portfolio](https://github.com/LashawnFofung/Data-Analysis-Portfolio) · [All Projects](https://github.com/LashawnFofung/LashawnFofung-Portfolio)

</div>
