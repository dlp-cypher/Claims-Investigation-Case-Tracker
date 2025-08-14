# Claims-Investigation-Case-Tracker

The Fraud Detection Dashboard is an interactive Power BI solution designed to help analysts quickly identify and investigate high-risk insurance claims.
It combines dynamic filtering, tooltips, conditional formatting, and automated calculations to prioritize cases that require attention, such as unresolved high-risk claims and cases needing SAR (Suspicious Activity Report) review.



## 📈 Dashboard Preview
<img width="821" height="471" alt="Screenshot 2025-08-13 232407" src="https://github.com/user-attachments/assets/611c166c-6fb2-4a40-ad19-85f2bdc051f5" />



🎯 Key Features

**Dynamic Titles** – Page and visual titles update automatically based on filters (e.g., date range, assigned agent, claim type).

**Risk Segmentation** – Automatically flags and counts high-risk claims that remain unresolved.

**SAR Tracking** – Monitors the number of cases that require further escalation.

**Custom Tooltips** – Gives context for each KPI card and filter (e.g., definitions for “HighRiskUnresolved” and “SARNeededCount”).

**Interactive Filters** – Drill-down by status, assigned agent, and claim type.

**User-Friendly Interface** – Clear layouts and visual hierarchy for fast decision-making.


⚙️ Technologies Used

Power BI Desktop – Data visualization and dashboard creation

DAX (Data Analysis Expressions) – Calculated columns, measures, and dynamic titles

Power Query – Data transformation and cleaning

Excel / CSV – Sample dataset preparation

📥 How to Use

Download the .pbix file from this repository.

Open it in Power BI Desktop (free to download from Microsoft).

If using your own dataset, connect and adjust field mappings as needed.


📌 Notes

All data included here is dummy/anonymized for demonstration purposes.

The design and DAX measures can be adapted for fraud detection in other industries such as banking, e-commerce, or compliance monitoring.

📈 Value

This dashboard enables fraud analysts to quickly identify suspicious claims, prioritize investigations, and monitor case resolution progress — improving fraud detection efficiency.
