# Media Mix Modeling (MMM) & Zero-Cost Ad Budget Optimization

## 📌 Executive Summary
An econometric attribution and budget optimization project analyzing 200 market data points across TV, Radio, and Newspaper advertising channels. Using Multiple Linear Regression, this analysis identifies channel efficiencies, isolates organic baseline sales, and simulates budget reallocation scenarios that achieve a **+31.78% sales lift** and **24.1% ad cost reduction** under a zero-cost budget constraint.

---

## 📊 Executive Dashboard Preview
![Executive Dashboard](assets/executive_dashboard.png)

---

## 🔍 Key Business & Econometric Findings
* **Baseline Demand (Intercept):** 3,004 units represent organic sales generated without paid advertising.
* **Model Fit & Multicollinearity:** $R^2 = 89.42\%$ ($p < 0.001$), with VIF values between $1.00 - 1.15$ confirming zero feature redundancy.
* **Print Inefficiency:** Newspaper advertising exhibits zero statistically significant impact on sales ($\beta = -0.0013, p = 0.822$).
* **Audio ROI Driver:** Radio advertising delivers the highest marginal lift ($\beta = 0.1871$), outperforming TV by $\sim 4.1\times$ per dollar spent.

---

## 🎯 Strategic Optimization Pillars
1. **Pillar 1 (Eliminate Print):** Divest 100% of the \$30.55k Newspaper budget to eliminate media waste.
2. **Pillar 2 (Scale Audio):** Reallocate 70% of liberated funds (\$21.39k) into Radio to maximize marginal sales conversion.
3. **Pillar 3 (Maintain TV Anchor):** Reallocate 30% (\$9.16k) to TV to maintain brand equity and prevent audience fatigue.

---

## 📁 Repository Contents
* `Executive Dashboard.pdf`: One-page executive visual report.
* `Advertising And Sales Data analyzed by Rafly.xlsx`: Complete workbook containing exploratory analysis, regression diagnostics, and scenario modeling.
