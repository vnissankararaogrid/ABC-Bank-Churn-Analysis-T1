# Feature Engineering Documentation (Phase 5)

**Project:** ABC Bank Retention Strategy — Q1 2026  
**Phase:** 5 — Feature Engineering

This document explains the engineered features used for segmentation and downstream campaign targeting. The emphasis is on **business interpretability** and **operational usability** (features that marketing/CRM teams can act on).

---

## 1) `tenure_group`

**Definition:** Categorical grouping of account tenure.

**Values**
- `New (0-2yr)`: customers with 0–2 years tenure
- `Mid (3-5yr)`: customers with 3–5 years tenure
- `Loyal (5+yr)`: customers with 5+ years tenure

**Business justification**
- Easier to target “new customers” than “tenure < 2.5” in campaigns.
- Life-stage language is clearer for stakeholders.

**Transformation logic**
```text
if tenure <= 2: 'New (0-2yr)'
elif tenure <= 5: 'Mid (3-5yr)'
else: 'Loyal (5+yr)'
```

---

## 2) `age_group`

**Definition:** Life-stage segmentation by age.

**Values**
- `Young (<35)`: under 35 years old
- `Mid-Career (35-50)`: 35–50 years old
- `Pre-Retirement (50-60)`: 50–60 years old
- `Senior (60+)`: 60+ years old

**Business justification**
- Enables life-stage messaging (e.g., retirement planning offers for 50–60).
- Aligns with common marketing segmentation patterns.

**Transformation logic**
```text
if age < 35: 'Young (<35)'
elif age < 50: 'Mid-Career (35-50)'
elif age < 60: 'Pre-Retirement (50-60)'
else: 'Senior (60+)'
```

---

## 3) `balance_tier`

**Definition:** Wealth-based segmentation using quartiles.

**Values**
- `Zero`: balance = €0
- `Low`: balance < 25th percentile
- `Medium`: 25th percentile ≤ balance < 75th percentile
- `High`: balance ≥ 75th percentile

**Business justification**
- Supports differentiated retention offers by wealth tier.
- High-balance customers may merit VIP/premium service.

**Transformation logic**
- Data-driven (quartile-based), not arbitrary cutoffs.

---

## 4) `risk_tier1`, `risk_tier2`, `high_risk`

**Definition:** Binary flags used for retention targeting.

### `risk_tier1` (Highest Priority)
- Segment: **Inactive + Single-Product**
- Observed churn: **36.65%** (~**1.80×** baseline)
- Operational note: primary target for Q1

### `risk_tier2` (Secondary Priority)
- Segment: **Active + Single-Product**
- Observed churn: **18.92%** (~**0.93×** baseline)
- Operational note: post‑Q1 target / cross‑sell follow-up

### `high_risk`
- Union of Tier 1 and Tier 2
- Interpreted as: all single‑product customers (regardless of activity status)

**Business justification**
- Automates customer list generation for CRM campaigns.
- Reduces manual filtering for sales/CSM teams.

**Transformation logic**
```text
risk_tier1 = (active_member==0) & (products_number==1)
risk_tier2 = (active_member==1) & (products_number==1)
high_risk  = risk_tier1 | risk_tier2
```

---

## 5) `engagement_score`

**Definition:** Composite engagement metric from 1–4.

**Values**
- `1` (Worst): inactive + 1 product
- `2`: inactive + 2+ products
- `3`: active + 1 product
- `4` (Best): active + 2+ products

**Business justification**
- Provides a single prioritization number (lower = more urgent).
- Easier to communicate than two separate binary flags.

**Transformation logic**
- Combines `active_member` (0/1) and `products_number` (1 vs 2+).

---

## 6) `segment_name`

**Definition:** Human-readable segment label.

**Values**
- `Inactive + 1-Product`
- `Inactive + Multi-Product`
- `Active + 1-Product`
- `Active + Multi-Product`

**Business justification**
- Stakeholder-friendly labels for dashboards and reports.
- No SQL/Python knowledge needed to interpret segment outputs.

---

## Features excluded (and why)

- Gender binning: excluded per Phase 2 (fairness constraint)
- Credit score tiers: not actionable (the bank can’t change customer credit)
- Polynomial features: no business justification
- PCA / dimensionality reduction: reduces interpretability

