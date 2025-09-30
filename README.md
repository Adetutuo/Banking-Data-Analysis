# 🏦 Banking Data Analysis Dashboard  

## 📌 Project Overview  
This project analyzes a relational banking dataset (Customers, Accounts, Loans, Transactions, and Transaction Time) to uncover insights into **customer behavior, loan exposure, and transaction trends**.  

The workflow combines **Excel for initial cleaning** and **Power BI for visualization**, resulting in an **interactive drill-through dashboard** designed for financial analysis.  

---

## 🗂 Dataset  
The dataset contains five tables:  
- **Customers** → demographic & regional details  
- **Accounts** → customer-linked accounts and balances  
- **Loans** → loan amounts and exposure  
- **Transactions** → deposits, withdrawals, transfers  
- **Transaction Time** → timestamps for each transaction  

---

## 🔧 Data Preparation  
Steps taken before dashboarding:  
- Removed duplicate customers and accounts  
- Fixed missing values in customer profiles & transaction timestamps  
- Validated relationships (ensuring accounts are tied to existing customers)  
- Standardized transaction and loan metrics for consistency  

---

## 📊 Power BI Dashboard  
The dashboard was built with **drill-through functionality** to explore customer, loan, and transaction data.  

**Key Features:**  
- 👥 **Customer Insights** → segmentation by generation, gender balance, and top cities with the highest customer base  
- 💰 **Loan Exposure** → account types driving loan concentration, plus city-level loan distribution  
- 💳 **Transaction Trends** → most frequent transaction types, preferred channels (Bank, Mobile, ATM), and peak transaction hours  

📸 *https://github.com/Adetutuo/Banking-Data-Analysis/blob/main/Customer%20Analysis%20dashboard.jpg
https://github.com/Adetutuo/Banking-Data-Analysis/blob/main/Account%20Loan%20Insights.jpg
https://github.com/Adetutuo/Banking-Data-Analysis/blob/main/Transaction%20report.jpg*  

---

## 💡 Insights Derived  
- Boomers represent the largest customer segment, holding the majority of deposits (linked to the bank’s early establishment in 1956).  
- Domiciliary accounts carry the highest loan exposure (₦309bn).  
- Bank & Mobile dominate transactions, while ATM usage lags significantly.  
- Peak activity occurs around **12 AM and 6 PM** — unusual but critical for monitoring.  
- Growth vs Risk: current loan exposure may outweigh deposits, raising **sustainability concerns**.  

---

## 🚀 Tech Stack  
- **Excel** → initial data cleaning  
- **Power BI** → interactive visualization & drill-through reporting  

---

## ✨ Future Improvements  
- Add a **Loan Repayment Status dataset** (Performing vs. Non-performing loans).  
- Monitor **Loan-to-Deposit Ratio (LDR)** to assess liquidity risk.  
- Explore predictive modeling (loan default risk) in Python/SQL for future iterations.  
- Assess ATM infrastructure costs given underutilization.  

