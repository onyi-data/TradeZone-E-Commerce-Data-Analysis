# TradeZone E-Commerce Data Analysis

## Project Overview
A complete end-to-end data analysis project 
on TradeZone, a fictional Nigerian e-commerce 
platform connecting buyers and sellers across 
Lagos, Abuja, Kano, Port Harcourt and Ibadan.

## Tools Used
- PostgreSQL 18
- pgAdmin 4
- Microsoft Word

## Database Structure
| Table       | Rows  |
|-------------|-------|
| customers   | 865   |
| sellers     | 90    |
| products    | 280   |
| orders      | 3,015 |
| order_items | 6,426 |
| payments    | 2,262 |
| reviews     | 812   |

## Project Structure

### Part A — Data Cleaning
- Removed 5 invalid review ratings
- Flagged 15 duplicate customer records
- Standardised all city names across 
  customers and sellers tables
- Standardised all product and seller 
  category names to title case
- Fixed typos including "Electronis" 
  and "Fashon"
- Recovered 131 missing order totals 
  from line item data
- Flagged 19 unrecoverable orders
- Flagged 124 orders with amount 
  mismatches greater than ₦10
- Flagged 4 products with no unit price

### Part B — Business Queries
8 SQL queries answering real business 
questions:

| Query | Business Question |
|-------|------------------|
| Q1 | Customer acquisition and 30-day conversion |
| Q2 | Top 10 products by revenue |
| Q3 | Seller fulfilment efficiency |
| Q4 | Quarterly revenue trends 2023 vs 2024 |
| Q5 | Customer spend segmentation |
| Q6 | Payment method preferences by state |
| Q7 | Review ratings vs sales performance |
| Q8 | Top seller bonus qualification |

### Part C — Analyst Memo
A structured business memo addressed to 
the Head of Growth and Head of Seller 
Operations covering:
- Executive Summary
- 3 Key Findings
- 2 Actionable Recommendations
- Data Quality Notes
- Limitations of the Dataset

## Key Findings
- 603 customers generated 99.7% of all 
  2024 revenue (₦866.5M)
- All top 10 revenue products were 
  Electronics
- Only 16 of 90 sellers completed 20+ 
  delivered orders
- 39 sellers maintained a 4.0+ customer 
  rating but only 10 excelled across 
  revenue, volume and quality combined

## Files
- Q1.sql — Q8.sql
- cleaned_dump.sql
- Analyst_Memo.pdf

  ## Project Files
All project files including SQL scripts, 
database dump and analyst memo are available 
via the link below:

🔗 [View Project Files on Google Drive] https://drive.google.com/drive/folders/1c4HRbIWh7lb81WUc2QFi3ltT2pO0xYgs?usp=drive_link
