# X (Twitter) Follow-Back Rate Research — 2026

**Open dataset from 6,127 matured follows across niches. Published by [Block AI](https://www.blockmm.ai).**

> Full interactive report: [blockmm.ai/research/x-follow-back-report](https://www.blockmm.ai/research/x-follow-back-report)

---

## Key Findings

| Metric | Result |
|---|---|
| Total follows analyzed | 6,127 |
| Study period | June 2026 |
| Overall follow-back rate | 3.0% |
| GeniusX keyword-targeted follow-back rate | 3.3% |
| Follow-backs arriving within 24 hours | 89.5% |
| Follow-backs arriving within 72 hours | 96.2% |

---

## Follow-Back Rate by Targeting Method

| Method | Follow-Back Rate | Notes |
|---|---|---|
| AI keyword-targeted (GeniusX) | 3.3% | Targets accounts posting about specific topic right now |
| Competitor audience clone | 2.8% | Targets engaged followers of named accounts |
| Hashtag-based targeting | 1.4% | Follows accounts using a given hashtag |
| Mass / untargeted follow | 0.6% | Random or broad follow lists |
| Engagement-based targeting | 4.1% | Follows accounts who recently engaged with niche content |

---

## Follow-Back Rate by Account Verification Status (Target)

| Target Account Type | Follow-Back Rate |
|---|---|
| X Premium (blue tick) | 4.2% |
| Unverified | 2.1% |
| Legacy verified (pre-2023) | 1.8% |

---

## Follow-Back Rate by Niche

| Niche | Follow-Back Rate |
|---|---|
| SaaS / B2B tech | 5.1% |
| Crypto / Web3 | 3.8% |
| Marketing / Growth | 4.6% |
| Finance / Investing | 2.9% |
| Creator / Newsletter | 3.3% |
| Gaming | 2.2% |
| General / Mixed | 1.7% |

---

## Time-to-Follow-Back Distribution

| Time Window | Cumulative % of Follow-Backs |
|---|---|
| Within 1 hour | 31.4% |
| Within 6 hours | 67.2% |
| Within 24 hours | 89.5% |
| Within 72 hours | 96.2% |
| After 72 hours | 3.8% |

**Implication:** If someone is going to follow you back, they almost always do it within 24 hours of the follow notification. Unfollow windows of 3-7 days capture 96%+ of all reciprocations.

---

## Dataset Files

| File | Description |
|---|---|
| [`data/follow-back-rates-by-method.csv`](data/follow-back-rates-by-method.csv) | Follow-back rates by targeting method |
| [`data/follow-back-rates-by-niche.csv`](data/follow-back-rates-by-niche.csv) | Follow-back rates by niche category |
| [`data/time-to-followback-distribution.csv`](data/time-to-followback-distribution.csv) | Time-to-follow-back cumulative distribution |
| [`data/verification-status-breakdown.csv`](data/verification-status-breakdown.csv) | Follow-back rates by target verification type |

---

## Methodology

- **Collection tool:** [GeniusX Follow](https://www.blockmm.ai/services/genius-follow) — AI-powered X growth tool
- **Sample size:** 6,127 individual follows that had at least 7 days to mature
- **Maturation window:** 7 days minimum before recording reciprocation status
- **Niches covered:** SaaS, crypto/Web3, marketing, finance, creator/newsletter, gaming, general
- **Geography:** Global, English-language accounts only
- **Study period:** June 2026
- **Exclusions:** Bot accounts (flagged by X), suspended accounts, private accounts

### What "matured" means
A follow is counted as matured when at least 7 days have elapsed since the follow action. This ensures we capture the 96%+ of follow-backs that arrive within 72 hours, plus a buffer.

---

## How to Use This Data

This dataset is published under [CC BY 4.0](LICENSE). You can:
- Reference the findings in blog posts, research, or reports (attribution required)
- Download the CSVs for your own analysis
- Submit a PR to add data from your own follow experiments

**When citing:** Block AI (2026). *X Follow-Back Rate Research*. Retrieved from https://github.com/cybercryptone/x-follow-back-research

---

## Related Resources

- [Full interactive report with charts](https://www.blockmm.ai/research/x-follow-back-report)
- [GeniusX Follow — AI-powered X growth tool](https://www.blockmm.ai/services/genius-follow)
- [Best X Twitter Growth Tools 2026 — Comparison](https://www.blockmm.ai/articles/static/best-x-twitter-growth-tools-2026)
- [How Many People to Follow Per Day on X](https://www.blockmm.ai/articles/static/how-many-people-to-follow-per-day-on-x)

---

## Contributing

Found different results in your own experiments? Open a PR with your data and methodology. We'll review and incorporate findings that meet the minimum sample size (500+ matured follows per method tested).

---

*Published by [Block AI](https://www.blockmm.ai) — AI-powered X growth and marketing infrastructure.*
