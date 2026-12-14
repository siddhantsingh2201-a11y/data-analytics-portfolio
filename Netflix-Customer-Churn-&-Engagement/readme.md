# Netflix Customer Churn & Engagement

An analysis of Netflix subscriber churn, engagement, and potential retention factors. The findings below summarize churn patterns across subscription tiers, regions, payment methods, and age cohorts, alongside engagement differences between churned and retained subscribers.

## Key findings

- **Overall churn:** 50.3% (2,515 of 5,000 subscribers).
- **Subscription tier:** Basic subscribers had the highest churn rate at 61.83%; Premium subscribers had the lowest at 43.71%.
- **Region:** Europe had the highest reported churn rate (51.67%), while Africa had the lowest (48.32%).
- **Payment method:** Crypto users had the highest reported churn (60%), followed by Gift Card users (58%).
- **Engagement:** Retained subscribers averaged 17.45 watch hours, compared with 5.92 hours for churned subscribers.
- **Age cohort:** Subscribers aged 46–55 had the highest churn rate (55%).

## Analysis results

### 1. How does churn vary by subscription tier?

| Subscription tier | Subscribers | Churned subscribers | Churn rate |
|:--|--:|--:|--:|
| Basic | 1,661 | 1,027 | 61.83% |
| Standard | 1,646 | 748 | 45.44% |
| Premium | 1,693 | 740 | 43.71% |

### 2. Which regions have the highest and lowest churn rates?

| Churn level | Region | Churn rate |
|:--|:--|--:|
| Highest | Europe | 51.67% |
| Lowest | Africa | 48.32% |

### 3. How does churn vary by payment method?

| Payment method | Subscribers | Churned subscribers | Churn rate | Risk category |
|:--|--:|--:|--:|:--|
| Crypto | 995 | 594 | 60% | High risk |
| Gift Card | 976 | 564 | 58% | Medium risk |
| PayPal | 1,026 | 483 | 47% | Lower risk |
| Debit Card | 1,030 | 450 | 44% | Lower risk |
| Credit Card | 973 | 424 | 44% | Lower risk |

### 4. How does engagement compare between churned and retained subscribers?

| Subscriber status | Subscribers | Avg. watch hours | Avg. water per day | Avg. login days |
|:--|--:|--:|--:|--:|
| Churned | 2,515 | 5.92 | 0.16 | 38.31 |
| Retained | 2,485 | 17.45 | 1.59 | 21.77 |

### 5. Which age cohorts have the highest churn?

| Age cohort | Subscribers | Churned subscribers | Churn rate | Avg. watch hours |
|:--|--:|--:|--:|--:|
| 18–25 | 801 | 406 | 51% | 10.97 |
| 26–35 | 949 | 478 | 50% | 11.48 |
| 36–45 | 880 | 423 | 48% | 12.02 |
| 46–55 | 919 | 501 | 55% | 11.10 |
| 56–65 | 983 | 472 | 48% | 11.98 |
| 66–80 | 468 | 235 | 50% | 12.82 |

## Retention takeaway

Churn is relatively consistent across age cohorts, with a notable increase among subscribers aged 46–55. The larger differences by subscription tier and payment method, together with the gap in average watch time, may help prioritize further investigation and targeted retention efforts.

## Tags

`Netflix` `Customer Churn` `Customer Retention` `Subscriber Engagement` `Data Analytics` `Python` `Tableau`
