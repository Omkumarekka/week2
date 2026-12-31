# Week 2: Analyse with Formulas — Indian Rainfall (1901-2015)

This is my Week 2 assignment building on the cleaned Indian Rainfall dataset from Week 1. I used Excel formulas and 2 Pivot Tables to calculate key numbers and answer 2 of my Week 1 questions.

**Name:** Om Kumar Ekka 
**Google Sheet:** [Indian Rainfall Week 2 Analysis](https://docs.google.com/spreadsheets/d/1djbtjdj6VSjtUp2r3CxKU-pnYQsRySvYQhtUy_OxmQY/edit?usp=drivesdk)  
**Original Dataset:** [data.gov.in](https://data.gov.in/resource/sub-divisional-monthly-rainfall-1901-2017) | [Kaggle - Rainfall in India](https://www.kaggle.com/datasets/rajanand/rainfall-in-india)  
**Tool Used:** Microsoft Excel & Google Sheets

## Formulas Used (12 + VLOOKUP & IF)
- **SUM:** Total rainfall across all 4,116 rows = `58,33,307.0 mm`
- **AVERAGE / MEDIAN:** `1,417.2 mm` / `1,124.6 mm`
- **MAX / MIN + INDEX/MATCH:** Highest = `6,331.1 mm` (Arunachal Pradesh, 1948) | Lowest = `62.2 mm` (West Rajasthan, 1918)
- **COUNTIF:** `876` High rainfall years (>= 2,000 mm) | `1,660` Low rainfall years (< 1,000 mm)
- **SUMIF:** Total rainfall in Kerala (1901-2015) = `3,36,432.4 mm`
- **AVERAGEIF:** Average annual rainfall in West Rajasthan = `292.7 mm`
- **COUNTIFS:** Years in West Rajasthan below 250 mm = `40`
- **VLOOKUP + IF:** Interactive region lookup pulling Avg, Min, Max, Years, and Rainfall Zone

## Pivot Tables
1. **Pivot_Q1_Regions** (answers Question 1): Average, Min, and Max annual rainfall by Subdivision, sorted highest to lowest.
2. **Pivot_Q2_Seasons** (answers Question 2): Seasonal rainfall totals (Winter, Pre-Monsoon, Monsoon, Post-Monsoon) and average Monsoon share % by Decade (1900s to 2010s).

## Files Included
- `Indian_Rainfall_Week2_Analysis.xlsx` - Excel workbook (`Formula_Analysis`, `Pivot_Q1_Regions`, `Pivot_Q2_Seasons`, `Cleaned_Data`, `Summary_Stats`)
- `Week2_Indian_Rainfall_Report.docx` - 3-page Word report with Excel screenshots and Google Sheet link

