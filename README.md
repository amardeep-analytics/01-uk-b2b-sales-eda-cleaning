# UK B2B Telecom Sales — End-to-End EDA, Cleaning & Hypothesis Testing

### Executive Business Findings (`N = 120` Cleaned Accounts)
* **Data Hygiene & UK GDPR Governance (`LO7.6`):** Audited `123 × 11` raw CRM records, deduplicated 3 repeat `Account_ID`s (`123 → 120`), applied outlier-safe median imputation, and verified **£465,424.23** in clean Monthly Recurring Revenue (MRR).
* **Regional & Tier Segmentation (`LO7.1`):** **Midlands** (£131,161.84 MRR, 9% churn) and **London** (£101,965.45 MRR, 8% churn) generate 50.1% of company revenue. Segmenting by `Client_Tier` reduces revenue skewness from `+0.67` to near-zero (`-0.26` to `+0.22`), validating three non-overlapping pricing bands (`Tier_vs_Revenue.png`).
* **Statistical Proof of Churn Drivers (`Welch's t-Test & Chi-Square`):**
  * **Support Tickets vs. Churn:** **Statistically significant** (`t = 2.4091, p = 0.0312 < 0.05`) — churned accounts log double the median tickets (`4.0` vs. `2.0`).
  * **Monthly Revenue vs. Churn:** Not significant (`t = 1.0641, p = 0.3048 > 0.05`) — price alone does not drive attrition.
  * **UK Region vs. Churn:** Not significant at `N = 120` (`χ² = 3.7039, p = 0.7167 > 0.05`) due to small regional sample sizes (`Yorkshire n = 11`).
* **Commercial Recommendation (`LO7.3`):** Implement a nationwide **≥3 quarterly support-ticket escalation rule** to protect **£51,568.27/month (~£618,819/year)** in at-risk revenue.
