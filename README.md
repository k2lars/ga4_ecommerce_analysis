# GA4 Ecommerce Analysis

*Analysis of Google's GA4 sample ecommerce data, November 2020 to January 2021. Status: complete.*

## Executive summary

I'm using Google's public GA4 sample ecommerce dataset from the Google Merchandise Store in BigQuery (obfuscated data, November 1, 2020 to January 31, 2021) to answer one question: where does ecommerce performance break down? I validated the data first, then looked for gaps by device, country, funnel step and acquisition channel.

**Short version:** conversion rate is about 1.2% (4,451 orders from 360,129 sessions) and doesn't differ meaningfully by device or country. The biggest controllable loss is in checkout: about 60% of sessions that begin checkout don't buy, and most of that loss happens before payment details are entered. That drop is store-wide, so I propose a test of the checkout step and estimate what it could be worth.

[View the Looker Studio dashboard](https://datastudio.google.com/reporting/9c4cbb84-5080-447c-8f83-53215310d3f7)

## What I found

**Duplicate purchase events inflate revenue.** 326 transaction IDs repeat in the raw export, which makes recorded revenue about 7% higher than revenue counting each ID once ($330,348 against $308,200). Most repeats fire less than a second apart, which suggests a purchase tag firing twice.

**Device and country don't explain performance.** Conversion rate is between 1.04% and 1.27% across devices, with no statistically significant difference by country.

**Checkout is where shoppers leave.** Of 11,106 sessions that began checkout, 6,660 (about 60%) did not purchase, and 4,291 of those never entered payment details. After that step, about 65% buy. The pattern is the same on desktop, mobile and tablet.

| Step | Sessions | % of previous step |
| --- | --- | --- |
| All sessions | 360,129 | |
| Viewed an item | 77,020 | 21.4% |
| Added to cart | 15,188 | 19.7% |
| Began checkout | 11,106 | 73.1% |
| Added payment info | 6,815 | 61.4% |
| Purchased | 4,446 | 65.2% |

**Channels differ at the same step.** About 55% to 67% of checkout starts reach payment, depending on first-touch channel, while payment-to-purchase is about 65% in every channel. Referral's lead is probably inflated, because about 26k users appear to come from the store's own domain (likely self-referral tracking issue). There is no ad cost data, so nothing here speaks to return on ad spend.

## Opportunity and recommendation

Raising the share of checkout starts that reach payment by 3 to 5 points would add roughly $10k to $25k in revenue over these 92 days (3% to 8%), assuming recovered shoppers buy at same 65% rate. Numbers are for illustrative purposes and are not a forecast.

I recommend an A/B test of a simplified checkout, such as guest checkout or a shorter form, randomized by user. At about 120 checkout starts a day, a 5 point lift could be confirmed in about 3.5 weeks and a 3 point lift would take about 10, so the test should target a change large enough to be worth detecting. Two data fixes should come first or run alongside it: deduplicate purchase events on transaction ID, and check cross-domain tracking and the unwanted-referrals list.

## Limitations

This is an obfuscated sample dataset covering 3 full months (92 days), and the findings describe the raw BigQuery export. Channel results are first-touch, and about a fifth of users can't be classified. The data shows where shoppers leave, not why. The queries, the full numbers, the statistical tests and the open questions are in [detailed findings](detailed_findings.md).

## How I worked

I ran every query in BigQuery, checked the results against earlier totals as I went, and chose the question and the direction of the analysis. I used Claude AI throughout as a reviewer, mainly to help debug SQL errors and check my reasoning. My SQL experience is still developing, and this project is part of how I'm building it. I also used Claude's assistance with the formatting of the README and detailed_findings text files, given this project was my introduction to GitHub. 

## Repository contents

- `sql/`: the ten queries, numbered in the order I ran them
- [`detailed_findings.md`](detailed_findings.md): full results, method notes and limitations
