# Marketing Campaign Performance Analysis: Facebook Ads vs. Google AdWords

A statistical deep-dive into which ad platform actually drives better results — using hypothesis testing, regression, and time-series analysis on a year of daily campaign data.

## 📌 Business Problem

A client (FutureForge AI Pvt. Ltd.) ran two parallel advertising campaigns — one on **Facebook Ads** and one on **Google AdWords** — and needed a data-backed answer to a simple but high-stakes question: *which platform delivers better results, and where should future ad spend go?*

## 🎯 Objective

To move beyond gut-feel campaign comparisons by applying rigorous statistical methods:
- **A/B Testing (Hypothesis Testing)** to determine whether the difference in conversions between platforms is statistically significant, not just noise.
- **Linear Regression** to model and predict conversions from ad clicks, enabling forward-looking campaign planning.
- **Time-Series & Cointegration Analysis** to understand how spend and conversions move together over the long run.

The end goal: actionable recommendations for budget allocation and campaign strategy.

## 🗂️ Dataset

Daily performance records for both campaigns across a full year, including:
- Ad Views, Ad Clicks, Ad Conversions
- Cost per Ad, Cost per Click (CPC)
- Click-Through Rate (CTR) and Conversion Rate

## 🛠️ Tools & Techniques

| Category | Tools |
|---|---|
| Data Wrangling & EDA | Python, Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Statistical Testing | SciPy (two-sample t-test) |
| Predictive Modeling | scikit-learn (Linear Regression) |
| Time-Series Analysis | statsmodels (seasonal decomposition, cointegration test) |

## 🔍 Key Analysis & Findings

**1. Correlation between clicks and sales**
- Facebook ad clicks showed a **strong positive correlation (r = 0.87)** with sales, indicating clicks are a reliable driver of revenue on this platform.
- AdWords clicks showed only a **moderate correlation (r = 0.45)** with sales, suggesting other factors influence its conversion performance.

**2. Hypothesis Testing — Is Facebook really better at converting?**
- **H₀:** No difference in conversions between Facebook and AdWords.
- **H₁:** Facebook generates significantly more conversions than AdWords.
- Result: Facebook averaged **11.74 conversions/day** vs. AdWords' **5.98**, with a t-statistic of ~32.88 and an extremely small p-value — strongly rejecting the null hypothesis. Facebook is the statistically superior channel for conversions.

**3. Regression — Predicting Facebook conversions from clicks**
- Built a linear regression model with an **R² of 76.35%** and MSE of 2.02, enabling concrete forecasts (e.g., 50 clicks → ~13 expected conversions; 80 clicks → ~19 expected conversions) for campaign planning.

**4. Time patterns**
- Conversions peak on **Mondays and Tuesdays**, pointing to stronger early-week engagement.
- Conversions trended upward over the year, with seasonal dips in select months.
- CPC stayed relatively stable, with **May and November** offering the most cost-efficient advertising windows.

**5. Cointegration — Is the spend-to-conversion relationship stable long-term?**
- A cointegration test confirmed a **statistically significant long-term equilibrium relationship** between ad spend and conversions — meaning budget changes have a predictable, sustained impact on conversions over time.

## 💡 Business Recommendations

- Reallocate a greater share of ad budget toward **Facebook Ads**, given its consistently higher and more predictable conversion performance.
- Time campaign pushes around **Mondays/Tuesdays** to capitalize on naturally higher engagement.
- Shift incremental spend toward **lower-CPC months** (e.g., May, November) to improve ROI.
- Use the regression model to set realistic, data-backed conversion targets when planning future click-driven campaigns.

## 📁 Repository Contents

- `AB_Testing_Marketing_Campaigns.ipynb` — Full analysis notebook (EDA, hypothesis testing, regression, time-series, cointegration)
- `Marketing_Performance_Analysis.docx` — Formatted write-up of findings and business recommendations

---
*This project demonstrates an end-to-end analytics workflow — from raw campaign data to statistically validated business recommendations — combining inferential statistics, predictive modeling, and time-series methods.*
