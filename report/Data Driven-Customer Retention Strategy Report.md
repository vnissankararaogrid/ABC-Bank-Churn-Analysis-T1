# **The €23M Leak: How ABC Bank Can Stop Its Most Critical Churn Problem in Q1 2026**

## 

## **The "Silent Revenue Leak"**

If you look at ABC Bank’s top-line numbers, you see a stable institution. But look closer at the customer behavior data and you see a hole in the bucket.

The bank currently faces a **20.37% baseline churn rate**. In this sample dataset of 10,000 customers, 2,037 have left. While churn is a natural part of banking, this specific churn is not random. It is concentrated, predictable and—most importantly—**preventable**. 

Using a standard lifetime value proxy, this represents **\~€23.4 million** **in annual revenue at risk**.

Rather than proposing a broad, generic retention strategy, this report focuses on identifying the specific customer segment driving this churn and evaluating whether a targeted intervention could generate a meaningful return on investment or not \!


## **The Lens: What the Data Tells Us (and What It Doesn't)**

Before diving into the "who," we must understand the "how." This analysis is based on a snapshot of 10,000 retail banking customers.

* **Scope**: The data tracks 12 variables including balance, product count and activity status.

* **The Constraint** : This is a cross-sectional analysis. While we can find strong correlations (patterns), we cannot assume causality (A caused B) until we test it.

* **The Benchmarks** : According to industry research from Bain & Company, increasing customer retention rates by just 5% can increase profits by 25% to 95%. At 20.37%, ABC Bank is on the high end of the industry average ( typically 10–15% for stable retail banks ), making this analysis an urgent priority.

## **Part 1: Identifying the Drivers of Churn (Finding the "Smoking Gun")**

When I started this analysis initially, I had several theories about who was leaving. Was it young customers? Was it people with low credit scores? Was it a specific country? And others 

I tested these hypotheses rigorously. Here is what the data actually said.

### **Suspect \#1: Geography (The "Red Herring")**

Initial views suggested a massive problem in Germany, where the churn rate is **32.44%**—double that of France or Spain.

![][image1]

*Figure 1: Germany shows significantly higher churn, but geography is likely a symptom, not the root cause.*

**The Verdict:** While Germany is a high-risk region, geography is a symptom. We shouldn't just target Germans; we need to target the behavior occurring within those branches.

### 

### **Suspect \#2: Disengagement (The Clue)**

Engagement seemed like the obvious answer. Inactive members churn at **26.85%** vs. **14.27%** for active members.

![][image2]

*Figure 2: Inactivity is a strong signal, but arguably not precise enough on its own.*

**The Verdict:** This is a strong signal (Hypothesis H3: Partial Support), but it still captures too many "safe" customers who just happen to be quiet.

### 

### **The "Smoking Gun": The Product-Activity Interaction**

The breakthrough occurred when I combined **Activity Status** with **Product Count**.

There is a specific behavioral profile—customers who are **Inactive** **AND hold only** **One Product**—that creates a "compounding risk" effect. We call this the **RED Tier**.

* **RED Tier Churn Rate:** 36.65% (1.8x the bank average).  
* **Share of Problem:** This group creates **45.4%** of our total churn despite being only **25.2%** of our customer base.

![][image3]

*Figure 3: The Interaction Heatmap reveals the "Red Zone." Customers with 1 product and no recent activity are 4x more likely to churn than active, multi-product users.*

This interaction is the key. A customer with 2+ products is "sticky", even if they are inactive, their churn drops to 16%. But a single-product customer has no anchor. If they go inactive, they are almost gone.


##  **Part 2: The Data-Driven Strategy**

Based on this "Smoking Gun," I have segmented the entire customer base into four distinct risk tiers. This moves us from a generic "retention strategy" to a surgical strike.

![][image4]

*Figure 4: The RED Tier is the clear priority for Q1 intervention.*

### **The Segmentation Rules**

| Tier Name | Definition | Size | Churn Risk | Strategy |
| :---: | :---: | :---: | :---: | :---: |
| **RED (Priority)** | **Inactive \+ 1 Product** | **2,521** | **36.7%** | **Immediate Intervention (Pilot)** |
| **YELLOW** | Active \+ 1 Product | 2,563 | 18.92% | Watchlist / Cross-sell in Q2 |
| **ORANGE** | Inactive \+ 2+ Products | 2,328 | 16.24% | Light Re-engagement Nudge |
| **GREEN** | Active \+ 2+ Products | 2,588 | 9.66% | No Action (Safe) |

**Statistical Rigor Note:**

I did not pick these tiers randomly. I utilized hypothesis testing to validate them.

* **H2 (Product Count):** Confirmed (2.17x multiplier).  
* **H4 (Geography):** Confirmed (2.0x multiplier).  
* **H1 ( Combined Risk):** Rejected (1.94x multiplier ).  
* **H5 (Balance-Paradox ):** Rejected. High balance does not equate to higher churn risk in this dataset.  
* **H3 ( Engagement Gap ):** Partial Support (1.88x multiplier) 


## **Part 3: The Financial Stakes (So What?)**

Why focus on the RED tier now? Because that is where the money is bleeding out.

As visualized below, the RED tier accounts for the vast majority of the **Revenue at Risk**. If nothing is done in Q1, then statistically it may lose **\~924 of its customers**.

![][image5]

*Figure 5 : Revenue at risk, is more heavily concentrated in RED tier.*

### 

### 

### **The Pilot Proposal ( Q1 2026 )**

Proposed a **"Reconnect and Reward"** pilot campaign :

* **Target:** Top 500 highest risk customers in the RED Tier ( sorted by balance ).  
* **The Offer:** A bundled incentive together. "Add a 2nd product (Savings or Credit) and get 3 months of fees waived"  
* **The Logic:** We know Product Count is a retention anchor (Finding \#2). We know they are inactive. This offer solves both problems : it forces re-engagement and creates the "stickiness" of a second product.

### **The Business Case (ROI)**

I have modeled the ROI based on a standard campaign cost of **€150 per customer** (marketing \+ incentive cost).

![][image6]

*Figure 6: Even with a conservative 30% success rate, the pilot generates significant value.*

* **Pilot Cost :-** €75,000 ( 500 customers x €150 ).  
* **Recovery :-**    
  * Expected scenario: 55 customers retained (30% success rate assumed).   
  * Conservative scenario: 40 customers (20% rate).   
  * Optimistic scenario: 150 customers (80% rate with scaled campaign).  
* **Value Protected :-** \~€630K  
* **Projected ROI :-** **8.4 : 1**

## 

## **Part 4: Implementation Timeline**

To ensure execution discipline, mapped out the rollout schedule for Q1-Q2. This timeline allows to validate the data before spending the full budget entirely.

| Phase | Key Actions |
| :---- | :---- |
| **1\. Approval & Prep** | • Approve €75k budget. • **Leakage Audit:** Validate active\_member timing implies pre-churn behavior. • Generate tier1\_customers\_for\_campaign.csv. |
| **2\. Pilot Launch** | • Deploy email & app notifications to 500 RED customers • **A/B Test :** Test "Fee Waiver" vs "Cash Bonus" messaging |
| **3\. Monitoring** | • Track "Take Rate" ( 2nd product opens ) • Track Login activity ( Re \- engagement) |
| **4\. Decision Gate** | • **Go or No-Go Decision :** If retention lift \> 15%, scale to remaining 2,000 RED customers in Q2. |

## **Part 5: Limitations & External Grounding**

To maintain high analytical standards, need to acknowledge the limitations of this analysis:

1. **Leakage Timing Risk :** The variable active\_member is powerful, but dangerous. If this flag is calculated *after* a customer churns (i.e, they are inactive *because* they left), our model is circular. **The Phase 1 Pilot includes a mandatory data audit to verify this timestamp.**  
2. **Data Quality ( Salary. ) :** Observed estimated\_salary values as low as €11.58. So that is why intentionally excluded salary from this segmentation logic, to avoid using unreliable data.  
3. **Visual Integrity :** In accordance with Claus Wilke’s Fundamentals of Data Visualization, this report avoids misleading 3D effects or truncated Y–axes to ensure the scale of the crisis is represented honestly/correctly.

![][image7]

*Figure 7: A direct comparison showing the RED tier (Inactive, 1 Prod) vs the GREEN tier (Active, 2 Prods). The risk gap is undeniable.*



# **Conclusion & Recommendation**

The data tells a very clear story: **Churn at ABC Bank is a structural issue, not a random one**. But still have a window of opportunity in **Q1 2026** to move from reactive "firefighting" to proactive "leak plugging."

By focusing on the **RED Tier**, can treat the most critical patients first. This pilot represents a low-risk, high-signal investment that aligns with industry best practices for high-value customer retention.

**Recommendation:** Approve the €75,000 Pilot Budget to secure the Q1 rollout.



[image1]: ../visuals/08_churn_by_country.png
[image2]: ../visuals/03_churn_by_activity.png
[image3]: ../visuals/06_interaction_heatmap.png
[image4]: ../visuals/01_churn_by_tier.png
[image5]: ../visuals/04_revenue_at_risk.png
[image6]: ../visuals/05_roi_comparison.png
[image7]: ../visuals/07_segment_comparison.png
