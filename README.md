# Credit Risk & Association Rule Mining
 
**Tools:** Microsoft Excel, COUNTIFS, Association Rule Mining, Data Analysis  
**Course:** Data Analytics — Metropolitan State University of Denver
 
---
 
## Overview
 
Applied association rule mining to a dataset of 425 bank clients to identify patterns that predict credit risk. The goal was to move beyond single-variable screening and discover which combinations of client attributes — liquidity, employment history, and credit standing — most reliably indicate strong or weak loan candidates. Findings were delivered as a professional business memo addressed to a Senior Loan Officer.
 
---
 
## What I Did
 
- **Dataset Preparation:** Worked with 425 client records across variables including checking account balance, credit history, savings account level, employment duration, marital status, housing, job type, and credit standing
- **Association Rule Mining:** Used COUNTIFS in Excel to calculate two core metrics across multiple variable combinations:
  - **Support** — how frequently a pattern appears in the overall dataset
  - **Confidence** — how reliably that pattern predicts a specific credit outcome
- **Rule Categories Analyzed:**
  - Checking account balance and credit standing
  - Savings account level and credit history
  - Employment duration and credit history
  - Combined multi-variable rules (e.g., low savings + bank paid credit history)
- **Business Memo:** Translated statistical findings into a formal written recommendation for a Senior Loan Officer, outlining actionable screening criteria for future loan approvals
---
 
## Key Findings
 
**High-Risk Indicators:**
- Clients with low liquidity and a bank-paid credit history showed a **94% probability of bad credit** — the strongest high-risk signal in the dataset
- Even clients with zero balance and a current credit history still carried a **70.6% chance of bad credit**, indicating that liquidity is a critical risk factor regardless of repayment behavior
**Strong Candidate Indicators:**
- Clients with long-term employment and critical credit history had a **70% probability of good credit**, showing that employment stability can offset negative credit signals
- Clients with high savings and a current credit history showed a **71.4% probability of good credit**
**Overall Dataset Profile:**
- The client base was nearly evenly split: 214 clients (50.4%) with good credit, 211 (49.6%) with bad credit
- A significant portion of clients had low liquidity, indicating a high-risk lending environment overall
---
 
## Business Recommendations
 
Based on the association rule analysis, the memo recommended:
 
1. **Multi-variable screening** using support and confidence metrics at the start of every loan application review
2. **Prioritizing liquidity and employment stability** as the two strongest predictors of repayment reliability
3. **Continuous monitoring** of existing clients for changes in employment, checking balance, and credit standing
4. **Building a decision support system** combining liquidity, employment stability, and repayment history for consistent, data-driven loan approval decisions
---
 
## Files
 
| File | Description |
|---|---|
| `credit_risk_analysis_workbook_Ehrhardt.xlsx` | Excel workbook with full dataset and association rule calculations |
| `association_rules_memo_Ehrhardt.pdf` | Business memo with findings and lending recommendations |
| `Credit_Risk_Analysis_Presentation_India_Ehrhardt.pptx` | Presentation summarizing the analysis and key results |
 
---
 
## Skills Demonstrated
 
`Association Rule Mining` `Support and Confidence Metrics` `Excel COUNTIFS` `Multi-Variable Risk Analysis` `Credit Risk Assessment` `Data-Driven Business Communication` `Financial Data Interpretation` `Stakeholder R
