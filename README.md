# 📞 Call Center Performance Dashboard | PwC Data Analytics Job Simulation

An interactive Excel dashboard that analyzes call center performance data — built as part of the **PwC Switzerland Power BI / Data Analytics** virtual job simulation on Forage.

## 📊 Overview

This dashboard tracks and visualizes key call center KPIs to help management monitor agent performance, call volume trends, and customer satisfaction. It was built entirely in **Microsoft Excel** using pivot tables, slicers, and dynamic charts.

## 🎯 Key Features

- **KPI Summary Cards**: Total Calls, Average Handling Time (AHT), Number of Agents, and Average Satisfaction Rating
- **Agent Filter Panel**: Interactive slicer to filter all visuals by agent name
- **Topic Filter Panel**: Filter by call topic (Admin Support, Contract Related, Payment Related, Streaming, Technical Support)
- **Total Calls per Agent** — bar chart
- **Average Handling Time per Agent** — horizontal bar chart
- **Answered vs Not Answered Calls** — pie chart
- **Resolved vs Not Resolved Calls** — stacked bar chart
- **Calls per Topic** — radar chart
- **Calls per Day** — trend line and area chart (by day of month and day of week)
- **Calls per Month** — donut chart
- Two-page dashboard with page navigation and a **Refresh** button

## 🗂️ Dataset

The dataset (`PWC_Dataset.xlsx`) contains 5,000 call center records with the following fields:

| Column | Description |
|---|---|
| Call Id | Unique identifier for each call |
| Agent | Name of the agent who handled the call |
| Date | Date of the call |
| Time | Time the call was received |
| Topic | Call category (e.g., Contract related, Technical Support) |
| Answered (Y/N) | Whether the call was answered |
| Resolved | Whether the issue was resolved |
| Speed of answer in seconds | Time taken to answer the call |
| AvgTalkDuration | Average duration of the call |
| Satisfaction rating | Customer satisfaction score (1–5) |

## 🛠️ Tools Used

- Microsoft Excel (PivotTables, PivotCharts, Slicers, Form Controls)

## 📸 Dashboard Preview

**Page 1 — Agent & Topic Performance**

![Dashboard Page 1](./dashboard-page1.png)

**Page 2 — Call Trends Over Time**

![Dashboard Page 2](./dashboard-page2.png)

## 🚀 How to Use

1. Download `PWC_Dashboard.xlsx`
2. Open in Microsoft Excel (enable macros/content if prompted)
3. Use the Agent and Topic filters on the left to slice the data
4. Navigate between the two dashboard pages using the arrow buttons
5. Click **Refresh** to update the pivot tables after any data changes

## 📁 Repository Contents

```
├── PWC_Dashboard.xlsx      # Final interactive dashboard
├── PWC_Dataset.xlsx        # Source dataset
├── dashboard-page1.png     # Screenshot of page 1
├── dashboard-page2.png     # Screenshot of page 2
└── README.md
```

## 🙋 About

This project was completed as part of the **PwC Switzerland Power BI Job Simulation** on [Forage](https://www.theforage.com/), focused on transforming raw call center data into actionable business insights through dashboard design.


