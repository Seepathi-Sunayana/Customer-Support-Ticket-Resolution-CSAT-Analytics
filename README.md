# Customer Support - Ticket Resolution & CSAT Analytics

Analysed 1,404 closed tickets to track resolution time and customer satisfaction using SQL and Power BI.

## What I Built
2-page Power BI dashboard.

**Page 1 - CSAT Overview:**
- 3 KPI Cards - Total Closed Tickets 1,404, Avg Resolution 7.58 Hrs, Avg CSAT 3.03/5
- Decomposition Tree - What drives Resolution Time? By Priority > Type > Channel
- Avg CSAT Bar Chart by Priority - Low 3.07, Medium 3.03, High 3.01, Critical 3.00
- Priority Slicer - Critical, Low, High, Medium
- Tickets By Channel Donut - Email 374, Chat 355, Phone 348, Social Media 327

**Page 2 - Forecast and Trend:**
- Ticket Trend + 30-day Forecast, AI Insight

## KPIs
- Total Closed Tickets: 1,404
- Avg Resolution: 7.58 Hrs
- Avg CSAT: 3.03 / 5

## SQL Queries
-- Total tickets --
SELECT COUNT(*) AS Total_RAW FROM Tickets_dataset;

-- Average Resolution time by Priority --
SELECT 
  "Priority",
  COUNT(*) AS Total_Tickets,
  ROUND(AVG("Resolution Hours"), 2) AS Avg_Resolution_Hours
FROM "Tickets_dataset"
GROUP BY "Priority"
ORDER BY Avg_Resolution_Hours DESC;

-- Average Satisfaction by Priority --
SELECT 
  "Priority",
  COUNT(*) AS Total_Tickets,
  ROUND(AVG("Customer Satisfaction Rating"), 2) AS Avg_Satisfaction
FROM "Tickets_dataset"
GROUP BY "Priority"
ORDER BY Avg_Satisfaction DESC;

## Key Findings
1. High-priority tickets take longest at 8.07 Hrs, vs Critical at only 7.15 Hrs
2. Social Media tickets take longest at 8.74 Hrs, Chat is fastest at 5.67 Hrs
3. Cancellation tickets take longest by Type at 7.79 Hrs, Technical lowest at 6.65 Hrs
4. Avg CSAT lowest for Critical tickets at 3.00, highest for Low at 3.07
5. Ticket volume stable at 2-4 tickets/day, forecast shows no major spike

## Recommendations
1. Add support for Social Media queue - highest resolution time 8.74 Hrs
2. Review High-priority workflow - why 8.07 Hrs vs Critical 7.15 Hrs
3. Review tickets that take > 24 hrs every Monday

## DAX Measures
- Total Tickets = COUNTROWS(Tickets_dataset)
- Avg Resolution = AVERAGE(Tickets_dataset[Resolution Hours])
- Avg CSAT = AVERAGE(Tickets_dataset[Customer Satisfaction Rating])

## AI Features
- Decomposition Tree - root cause of High Resolution Time by Priority > Type > Channel
- Forecast - predict next 30 days ticket volume
- Smart Narrative - auto summary

## Tools
Power BI, DAX, Excel / CSV, SQL
