<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/readme-header-dark.svg"><img src="assets/readme/readme-header-light.svg" width="880" alt="NFT Market Analysis: a SQL deep dive into 19,920 sales."></picture></p>

<div align="center">

**SQL · MySQL · DBeaver** · Completed July 2025

[![Results](https://img.shields.io/badge/Queries_&_Results-Read-2EA44F?style=flat&logo=github&logoColor=white)](Results/CryptoPunks%20NFT%20Analysis%20Report.md)
[![Data Portfolio](https://img.shields.io/badge/Data_Portfolio-View-6E40C9?style=flat&logo=github&logoColor=white)](https://github.com/LashawnFofung/Data-Analysis-Portfolio)

</div>

## Quick Tour

Dark blue cards are findings. Light blue cards are method and next steps.

<table>
<tr>
<td><a href="#-record-sales-all-came-in-2021"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/card-01-record-sales-dark.svg"><img src="assets/readme/card-01-record-sales-light.svg" width="420" alt="Record Sales: All five came in 2021. Finding."></picture></a></td>
<td><a href="#-a-few-punks-hold-extreme-value"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/card-02-extreme-value-dark.svg"><img src="assets/readme/card-02-extreme-value-light.svg" width="420" alt="Extreme Value: A few hold most of it. Finding."></picture></a></td>
</tr>
<tr>
<td><a href="#-whales-are-visible-in-the-data"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/card-03-whales-in-the-data-dark.svg"><img src="assets/readme/card-03-whales-in-the-data-light.svg" width="420" alt="Whales In The Data: Big buyers are visible. Finding."></picture></a></td>
<td><a href="#-time-based-trends-are-pending"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/card-04-time-trends-dark.svg"><img src="assets/readme/card-04-time-trends-light.svg" width="420" alt="Time Trends: Pending: next step. Next."></picture></a></td>
</tr>
<tr>
<td><a href="#sql-techniques"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/card-05-sql-techniques-dark.svg"><img src="assets/readme/card-05-sql-techniques-light.svg" width="420" alt="SQL Techniques: Window functions, CTEs, views. SQL."></picture></a></td>
<td><a href="#data-notes--next-steps"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/card-06-data-notes-dark.svg"><img src="assets/readme/card-06-data-notes-light.svg" width="420" alt="Data Notes: Date cleaning and next steps. SQL."></picture></a></td>
</tr>
</table>

---

## Contents
[TL;DR](#tldr) · [Background](#background) · [Dataset](#dataset) · [Key Findings](#key-findings) · [Questions Answered](#questions-answered) · [SQL Techniques](#sql-techniques) · [Data Notes & Next Steps](#data-notes--next-steps) · [Files](#files)

---

## TL;DR

| | |
|---|---|
| **Question** | How big, volatile, and concentrated is the market for CryptoPunks, one of the best-known NFT collections? |
| **Data** | 19,920 CryptoPunks sales with prices in ETH and USD, buyers, sellers, and dates |
| **Headline** | Prices range from **$0 to $11.1M**, and all five record sales came in **2021**, at the height of the NFT boom |
| **Top sale** | **CryptoPunk #4156 at ~$11.1M** (2,500 ETH, December 2021) |
| **Skills** | Aggregations, window functions (moving average, `ROW_NUMBER`), multi-step CTEs, date cleaning, views, `UNION ALL`, `CASE` |

---

## Background

An **NFT (non-fungible token)** is a digital asset that records ownership of a unique item on a blockchain. **CryptoPunks** is a collection of 10,000 unique pixel-art characters, each numbered (for example, *CryptoPunk #4156*).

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

*From the query screenshots in [`Images/`](Images). See the [results report](Results/CryptoPunks%20NFT%20Analysis%20Report.md) for details.*

### 🏆 Record sales all came in 2021
| Rank | Punk | Price (ETH) | Price (USD) | Date |
|---|---|---|---|---|
| 1 | **CryptoPunk #4156** | 2,500 | **~$11.1M** | Dec 9, 2021 |
| 2 | CryptoPunk #3100 | 4,200 | ~$7.54M | Mar 11, 2021 |
| 3 | CryptoPunk #7804 | 4,200 | ~$7.54M | Mar 11, 2021 |
| 4 | CryptoPunk #8857 | 2,000 | ~$6.42M | Sep 11, 2021 |
| 5 | CryptoPunk #5217 | 2,250 | ~$5.36M | Jul 30, 2021 |

- **ETH and USD tell different stories.** #3100 and #7804 sold for the most ETH, but #4156 tops the list in dollars because ETH was worth more by December.

### 💎 A few punks hold extreme value
- **Highest average sale price:** CryptoPunk #4156 at ~$5.55M, then #6275 at ~$4.57M.
- **Prices range from $0 to $11.1M.** Some punks swing widely; for example, CryptoPunk #1000 sold for anywhere from ~$3,349 to ~$112,616.

### 🐋 Whales are visible in the data
- A view of one wallet's purchases shows a buyer repeatedly paying **60–300 ETH (about $189K to $1.2M+)** per punk.

### ⏳ Time-based trends are pending
- Day-of-week, monthly volume, and moving-average results need a rerun after fixing how dates were imported (see below).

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
| **Dates were misread on import** | The source dates are MM/DD/YY text, but MySQL read them as YY/MM/DD, so `12/09/21` became 2012-09-21. Outputs show years like 2001–2012, which are really months. Q3, Q5, Q9, and Q10 are affected. | Re-import `day` as text, then convert with `STR_TO_DATE(day, '%m/%d/%y')` |
| **Monthly volume sorts alphabetically** | `'%Y-%M'` gives month *names*, so April sorts before January | Group and sort by `'%Y-%m'` (month numbers) |
| **Some sales are $0** | Zero-price transfers (some to the 0x000… address) pull down averages and minimums | Filter `usd_price > 0` for price statistics |
| **Partial table in Q5** | The day-of-week counts add up to 7,102 sales, not 19,920 | Rerun on the full table |
| **Date range** | Some misread dates decode to early 2022, so the data may extend past 2021 | Confirm the date range once dates are cleaned |
| **Data file** | `Data/cryptopunkdata.csv` in this repo is empty | Re-upload the CSV so others can reproduce the analysis |

Findings that don't depend on dates (sales count, top sales, and per-punk prices) are unaffected. The [results report](Results/CryptoPunks%20NFT%20Analysis%20Report.md) includes corrected queries for the rest.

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

---

<p align="center"><sub>Built by Lashawn Fofung · LF™ · Learn. Apply. Grow. Repeat.</sub></p>
