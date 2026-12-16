# Marketing Campaign Attribution & Funnel Drop-Off Analysis

End-to-end data analytics portfolio project analyzing **120,000 sessions** and **\$17,016,599.15** in revenue across a Direct-to-Consumer (D2C) e-commerce funnel using **Python**, **SQL**, and **Tableau**.

---

## Executive Summary

Across **120,000 tracked sessions**, **8,181 purchases** were completed (**6.82% end-to-end conversion rate**), generating **\$17,016,599.15** in revenue (**\$141.80 revenue per session** and **\$2,080.01 average order revenue**) with **0.00% tracking issue rate** across all channel-campaign combinations.

### Key Findings

* **Largest Funnel Bottleneck Is Product-to-Cart (`65.13%` drop-off):** While **64.89%** of website visitors (`77,870 / 120,000`) view a product, only **34.87%** (`27,156`) add an item to cart. Checkout-to-purchase also sees **49.61% drop-off** (`8,181 / 16,234` completed).
* **Paid Ads Drives Volume, Email Leads Efficiency:** `Paid Ads` generates the most sessions (**53,891**), purchases (**3,619**), and revenue (**\$7,536,147.07**, or **44.29%** of total revenue), while `Email` delivers the highest overall conversion (**7.31%**, **884 / 12,092**) and highest revenue per session (**\$149.79**).
* **Top Channel-Campaign Combos:** `Paid Ads | Discount` leads total revenue (**\$3,676,680.63** across **26,983** sessions and **1,753** purchases), whereas `Email | New Launch` (**\$150.39**) and `Email | Discount` (**\$150.38**) post the highest revenue per session.
* **New Users Out-Convert Returning Users:** `New` sessions (`77,969` total: **6.87%** CVR on Mobile, **7.04%** on Desktop) convert higher and earn more per session (**\$142.93** Mobile, **\$146.46** Desktop) than `Returning` sessions (`42,031` total: **6.59%** CVR on Mobile, **6.68%** on Desktop; **\$137.35** and **\$138.74** RPS).

---

## Funnel Conversion & Drop-Off Breakdown

| Stage Order | Funnel Stage | Sessions | Previous Stage | Step Conversion (%) | Step Drop-Off (%) | % of Total Sessions |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| 1 | 1. Visited Website | 120,000 | — | — | — | 100.00% |
| 2 | 2. Viewed Product | 77,870 | 120,000 | 64.89% | 35.11% | 64.89% |
| 3 | 3. Added to Cart | 27,156 | 77,870 | 34.87% | 65.13% | 22.63% |
| 4 | 4. Checkout Started | 16,234 | 27,156 | 59.78% | 40.22% | 13.53% |
| 5 | 5. Purchase Completed | 8,181 | 16,234 | 50.39% | 49.61% | 6.82% |

---

## Channel & Campaign Efficiency

| Channel | Campaign Type | Sessions | Product Views | Cart Adds | Checkouts | Purchases | End-to-End CVR (%) | Cart-to-Purchase (%) | Total Revenue (\$) | Total Discount (\$) | Revenue / Session (\$) | Avg Order Revenue (\$) | Tracking Issue Rate (%) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Paid Ads | Discount | 26,983 | 17,527 | 5,960 | 3,516 | 1,753 | 6.50% | 29.41% | 3,676,680.63 | 953.00 | 136.26 | 2,097.36 | 0.00% |
| Organic | Discount | 17,916 | 11,536 | 4,066 | 2,463 | 1,265 | 7.06% | 31.11% | 2,618,127.93 | 699.00 | 146.13 | 2,069.67 | 0.00% |
| Paid Ads | New Launch | 16,255 | 10,541 | 3,591 | 2,165 | 1,122 | 6.90% | 31.24% | 2,326,222.28 | 595.00 | 143.11 | 2,073.28 | 0.00% |
| Paid Ads | Influencer | 10,653 | 6,943 | 2,507 | 1,480 | 744 | 6.98% | 29.68% | 1,533,244.16 | 408.00 | 143.93 | 2,060.81 | 0.00% |
| Organic | New Launch | 10,742 | 7,094 | 2,455 | 1,475 | 699 | 6.51% | 28.47% | 1,461,946.62 | 393.00 | 136.10 | 2,091.48 | 0.00% |
| Social | Discount | 9,168 | 5,939 | 2,084 | 1,236 | 639 | 6.97% | 30.66% | 1,321,358.62 | 341.00 | 144.13 | 2,067.85 | 0.00% |
| Organic | Influencer | 7,288 | 4,697 | 1,637 | 971 | 484 | 6.64% | 29.57% | 1,010,633.89 | 250.00 | 138.67 | 2,088.09 | 0.00% |
| Email | Discount | 6,054 | 3,948 | 1,431 | 872 | 450 | 7.43% | 31.45% | 910,415.85 | 251.00 | 150.38 | 2,023.15 | 0.00% |
| Social | New Launch | 5,399 | 3,449 | 1,245 | 748 | 364 | 6.74% | 29.24% | 782,902.23 | 182.00 | 145.01 | 2,150.83 | 0.00% |
| Email | New Launch | 3,668 | 2,413 | 859 | 519 | 263 | 7.17% | 30.62% | 551,634.19 | 145.00 | 150.39 | 2,097.47 | 0.00% |
| Social | Influencer | 3,504 | 2,252 | 773 | 458 | 227 | 6.48% | 29.37% | 474,182.47 | 144.00 | 135.33 | 2,088.91 | 0.00% |
| Email | Influencer | 2,370 | 1,531 | 548 | 331 | 171 | 7.22% | 31.20% | 349,250.28 | 101.00 | 147.36 | 2,042.40 | 0.00% |

---

## User Type & Device Cohort Analysis

| User Type | Device | Total Sessions | View-to-Cart (%) | Cart-to-Checkout (%) | Checkout-to-Purchase (%) | Overall CVR (%) | Revenue / Session (\$) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| New | Desktop | 23,219 | 34.62% | 60.52% | 51.55% | 7.04% | 146.46 |
| New | Mobile | 54,750 | 35.20% | 59.94% | 50.27% | 6.87% | 142.93 |
| Returning | Desktop | 12,775 | 35.21% | 59.37% | 49.56% | 6.68% | 138.74 |
| Returning | Mobile | 29,256 | 34.31% | 59.06% | 50.06% | 6.59% | 137.35 |

---

## Actionable Recommendations

1. **Reduce Product-to-Cart Friction (`65.13%` drop-off):** Audit product detail pages (pricing clarity, delivery estimates, stock/variant availability, and add-to-cart CTA placement) across high-traffic entry points like `Paid Ads | Discount` (`26,983` sessions, `6.50%` CVR).
2. **Scale High-Efficiency Email & Organic Playbooks:** Expand `Email` lifecycle/promotional sequences (highest channel CVR at **7.31%** and RPS at **\$149.79**) and `Organic` content/SEO (`$5,090,708.44` revenue, **29.92%** revenue share) while trimming lower-return ad sets such as `Social | Influencer` (**6.48%** CVR, **\$135.33** RPS).
3. **Improve Checkout Completion (`49.61%` drop-off):** Simplify checkout steps, payment options, and guest/returning checkout flows—especially for `Returning` users (`6.59%` Mobile CVR, `6.68%` Desktop CVR) who make up **42,031** sessions (`35.03%` of traffic).
4. **Re-Engage Returning Users:** Build targeted win-back and replenishment flows for `Returning` visitors so their conversion and revenue per session match `New` cohorts (`7.04%` Desktop CVR / `$146.46` RPS).

---

## Repository Structure
```text
Marketing Campaign Attribution & Funnel Drop-Off/
├── data/
├── notebooks/
├── outputs/
└── readme.md
```