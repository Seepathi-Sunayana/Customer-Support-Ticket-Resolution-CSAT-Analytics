# Customer Support - Ticket Resolution & CSAT Analytics

Analysed 1,404 closed tickets to track resolution time and customer satisfaction using SQL and Power BI.

## What I Built
2-page Power BI dashboard. Page 1: Overview - 3 KPI Cards, Trend, By Category, By Priority. Page 2: Deep Dive - Decomposition Tree, Forecast, AI Insight

## KPIs
- Total Closed Tickets: 1.404K
- Avg Resolution: 7.58 Hrs
- Avg CSAT: 3.03 / 5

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
- Total Tickets = COUNT(Tickets)
- Avg Resolution = AVERAGE(Resolution Hours)
- Avg CSAT = AVERAGE(Satisfaction)
- MTTR = AVERAGE(Resolution Hours)
- Repeat Ticket Rate = Tickets from same customer > 1

## AI Features
- Decomposition Tree - root cause of SLA breach
- Forecast - predict next 30 days ticket volume
- Smart Narrative - auto summary

## Tools
Power BI, DAX, Excel / CSV
