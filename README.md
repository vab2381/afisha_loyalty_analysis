# Ticketing Customer Loyalty Analysis

[Русская версия](README_RU.md) · [**Full analysis in Russian**](afisha_loyalty_analysis.ipynb)

## Business objective

The study measures repeat purchasing and identifies first-order attributes associated with a second order. It compares device, region, event category, and ticket operator. A separate analysis compares customers with one, two to four, and five or more orders by basket composition, revenue, and time between purchases.

## Findings

The final segmentation covers **more than 21,700 customer profiles** for June–October 2024. Approximately **48%** placed one order, **41%** placed two to four, and **11%** placed five or more.

| Comparison | Observed result |
| --- | ---: |
| Repeat purchase after a desktop / mobile first order | 63.9% / 60.9% |
| Repeat purchase after an exhibition / sports first order | 63.7% / 55.8% |
| Mean interval for 2–4 / 5+ orders | 21.33 / 9.96 days |

## Data and evaluation design

The PostgreSQL extract contains **290,611 rows and 14 fields**, including order dates, device, operator, region, event category, ticket count, currency, and revenue. Revenue in tenge was converted to rubles using date-specific rates. Negative revenue was retained as refund activity. First-order attributes and purchase aggregates were joined into customer-level profiles. Order counts above the 99th percentile were excluded from the final comparison. Device and event percentages refer to their specific slices and use their own denominators.

## Analyses performed

1. **First-order characteristics.** Repeat purchasing was compared across event categories, devices, regions, and operators. Charts emphasize large groups because individual orders can move rates materially in smaller groups.
2. **Basket and timing.** Purchase-frequency groups were compared by revenue, ticket count, and intervals between purchases. The interval becomes available once customers have returned, so it describes established behavior.
3. **Feature associations.** PhiK was used to compare categorical and numeric variables. In the full sample, order count had associations of about 0.25 with mean tickets per order and 0.28 with mean purchase interval. Most first-order attributes showed weaker relationships.

## Interpretation

A retention decision immediately after the first order can use only information available on that date. Purchase intervals remain useful for profiling established customers. A follow-up evaluation would need a common observation window after the initial purchase, a more recent cohort, and an experiment to estimate effects of product interventions. Original transaction data are excluded.

**Tools.** PostgreSQL, SQLAlchemy, pandas, PhiK, Matplotlib, and seaborn.

## Project materials

- [Analysis notebook in Russian](afisha_loyalty_analysis.ipynb)

The notebook retains the author’s analysis, charts and aggregate results. Previews of individual customer and order records are omitted from this version.
