# REPORT — Module 3 · Assignment 2 · Unsupervised Learning

**Name:** Shai Sadeh  **ID:** 204894174  **Date:** 04/07/2026
**Chosen option:** B (A · Olist segmentation / B · Credit Card / C · Olist anomaly)

> Keep this report in English. There is no ground truth here, so "I argued it is good
> but the evidence is weak because ___" is a strong, honest answer.

---

## 1. Framing
What structure are you looking for, and what business decision does it serve?
The objective of this project was to identify groups of credit card customers with similar financial behavior. The resulting customer segments can help a financial institution design targeted marketing campaigns, loyalty programs, and personalized financial products instead of treating all customers the same.

Distance / similarity measure chosen, and why:
K-Means uses the Euclidean distance, which is appropriate for continuous numerical variables after standardization. Since the dataset consists mainly of numerical customer behavior measures, Euclidean distance provides a simple and effective similarity measure.

Feature choices (and what you did about frequency / missing values):
The analysis used numerical behavioral variables including BALANCE, PURCHASES, PAYMENTS, CREDIT_LIMIT, TENURE, and PRC_FULL_PAYMENT. Missing values were examined before training. Since several variables showed right-skewed distributions, missing values were imputed using the median rather than the mean, making the preprocessing more robust to outliers. Finally, all numerical variables were standardized using StandardScaler so that variables measured on different scales contributed equally to the clustering process.

---

## 2. Method & validation
| Item | Value |
|---|---|
| Approaches tried | K-Means and DBSCAN |
| Chosen k (Elbow vs Silhouette) | k = 3 (supported by both Elbow and Silhouette) |
| Silhouette score | 0.251 |
| Cluster sizes | Cluster 0: 1,235 (13.8%), Cluster 1: 6,118 (68.4%), Cluster 2: 1,596 (17.8%) |
| Stability across seeds / subsamples | Three different random seeds produced nearly identical inertia and silhouette scores, indicating a stable solution. |

---

## 3. Guiding questions (graded)
Answer each in 2-5 sentences.

1. **No ground truth.** How did you decide your clustering is "good" without labels, and why is that evidence weak?
Since there are no true labels, the clustering quality was evaluated using the Elbow method, the Silhouette score, PCA visualization, and stability across different random seeds. Together these methods suggest that the clustering captures meaningful structure. However, this evidence is indirect because none of these methods can confirm that the discovered segments correspond to real customer groups.

2. **Choosing k.** What did Elbow say vs Silhouette? Where did they disagree, and which did you trust?
The Elbow curve showed a noticeable bend around k = 3, while the Silhouette score also reached its highest value at k = 3. Since both methods agreed, choosing three clusters was straightforward. This agreement increased confidence in the selected solution.

3. **Scaling.** How did feature scaling change the clusters? Show a before/after for one decision.
Feature scaling was essential because variables such as BALANCE and CREDIT_LIMIT have much larger numeric ranges than variables like PRC_FULL_PAYMENT. Without scaling, these large-scale variables would dominate the Euclidean distance used by K-Means. Standardization allowed every feature to contribute more equally to the clustering process.

4. **Stability.** Re-run with different seeds / on a subsample. Do the clusters survive? Would you trust them on next month's data?
The clustering was repeated using three different random seeds (42, 123, and 999). The inertia and silhouette scores remained almost identical across all runs, suggesting that the solution is stable and not sensitive to random initialization. While future customer behavior may change over time, the current segmentation appears reproducible.

5. **What defines each cluster.** Name the 2-3 features that separate clusters. Do the personas make business sense?
Cluster 0 contains high-value customers with high purchases, high payments, and high credit limits. Cluster 1 represents everyday customers with relatively low balances and spending. Cluster 2 consists of customers who maintain high balances while making relatively few purchases and rarely paying their balance in full. These personas appear meaningful from a business perspective.

6. **Real or artifact.** Is any "cluster" just an artifact of the algorithm's assumptions (e.g. KMeans forcing spheres)? How did you check?
The clustering is supported by multiple validation methods, but some overlap between clusters remains, as reflected by the moderate silhouette score. DBSCAN was also tested and mainly identified one large cluster together with a very small group of exceptional customers, suggesting that K-Means provides a more useful segmentation for this dataset. Although K-Means assumes roughly spherical clusters, the resulting customer profiles are interpretable and practically useful.

7. **Action.** For each segment, one concrete action a marketing / ops team could take. If you can't name one, is the segment useful?
High-value customers should receive premium rewards and retention programs. Everyday customers could be encouraged to increase spending through promotions or cashback campaigns. Customers with revolving balances could benefit from installment plans, financial guidance, or repayment incentives.

8. **Cost of a false alarm.** (Anomaly option, or one line for clustering.) Why "candidates for investigation" and not "fraud"? What does a false alarm cost?
Customer segments should be viewed as decision-support tools rather than absolute classifications. Assigning a customer to the wrong segment could lead to ineffective marketing campaigns or unnecessary promotional costs, but it is unlikely to cause serious operational harm.

---

## 4. Structure Card
Paste the completed Structure Card from the notebook here.

```
# Structure Card

## 1. Overview
- **Option and data:**
  Customer segmentation using the Credit Card Customers dataset. The objective was to identify groups of customers with similar credit card usage patterns using unsupervised learning.

- **Features used and why (and what you did about frequency / missing values):**
  The analysis used numerical behavioral variables, including BALANCE, PURCHASES, PAYMENTS, CREDIT_LIMIT, TENURE, and PRC_FULL_PAYMENT. Missing values were inspected before training. Because several numerical variables were right-skewed, missing values in these variables were imputed using the median rather than the mean, which is more robust to extreme values. After handling missing values, all numerical variables were standardized using StandardScaler so that variables measured on different scales contributed equally to the clustering process.
---

## 2. Method & validation
- **Approaches tried, and chosen k (Elbow vs Silhouette):**
  K-Means clustering was evaluated for values of k between 2 and 10. Both the Elbow method and the Silhouette score indicated that **k = 3** provides the best trade-off between compactness and separation, and therefore three clusters were selected. DBSCAN was also evaluated, but it mainly produced one large cluster together with a few exceptional customers, making it less suitable for customer segmentation.

- **Silhouette score, cluster sizes:**
  - Silhouette score: **0.251**
  - Cluster 0: **1,235 customers (13.8%)**
  - Cluster 1: **6,118 customers (68.4%)**
  - Cluster 2: **1,596 customers (17.8%)**

- **Stability across seeds / subsamples:**
  K-Means was re-run using three different random seeds (42, 123, and 999). The inertia and silhouette scores remained almost identical across all runs, indicating that the clustering solution is stable and reproducible.

---

## 3. The segments

### Cluster 0 – High-value active customers
- High balances
- Highest purchase volume
- Highest payment amounts
- Highest credit limits

**Persona:** Customers who actively use their credit cards, spend heavily, and maintain relatively healthy repayment behavior.

### Cluster 1 – Everyday customers
- Low balances
- Low purchase activity
- Lower payment amounts
- Lower credit limits

**Persona:** Typical customers who use their credit cards mainly for routine day-to-day spending.

### Cluster 2 – Revolving balance customers
- Highest account balances
- Relatively low purchase activity
- Low full-payment rate

**Persona:** Customers who tend to carry outstanding balances from month to month while making regular repayments.

---

## 4. Real or artifact?
- **Evidence your structure is real, and the weakness of that evidence:**
  The Elbow method, Silhouette analysis, PCA visualization, and stability analysis all support the three-cluster solution. However, the silhouette score (0.251) indicates only moderate separation, suggesting that the customer groups overlap to some extent.

- **Any cluster that is likely an algorithm artifact?**
  None of the K-Means clusters appear to be artifacts, as each cluster contains a substantial number of customers with distinct financial characteristics. In comparison, DBSCAN mainly identified one dominant cluster together with a very small cluster of exceptional customers, indicating that it was less suitable for this dataset.

---

## 5. Business action

- **High-value active customers:**
  Offer premium rewards, exclusive benefits, and loyalty programs to improve retention.

- **Everyday customers:**
  Increase card usage through cashback campaigns, promotions, and personalized marketing offers.

- **Revolving balance customers:**
  Offer installment plans, financial management tools, and repayment incentives to reduce long-term debt while maintaining customer satisfaction.
```

---

## 5. Reflection
What surprised you? Would these segments hold on new data? How would this feed your mid-term project?
One surprising result was that DBSCAN did not produce a meaningful customer segmentation, despite testing several values of the epsilon parameter. Instead, it mainly identified one large customer group and a few exceptional customers, highlighting that not every clustering algorithm is suitable for every dataset.

The stability analysis suggests that the K-Means solution is reproducible on similar data, although customer behavior may evolve over time and require periodic re-clustering. In a larger business project, this segmentation could serve as the basis for personalized marketing, customer retention strategies, or customer lifetime value analysis.

