# Which Marketing Channels Bring Sellers Who Actually Sell?

**A seller-acquisition analysis of the Olist marketplace (Brazil, 2017–2018)**

Kuladeep · M.S. Data Science & Analytics, Grand Valley State University · Fall 2026

---

## Project at a glance

| | |
|---|---|
| **Question** | Which acquisition channels bring sellers who actually make sales after signing, and what is a lead from each channel worth? |
| **Data** | 8,000 marketing leads, 842 signed sellers, and their orders (Olist public datasets, Kaggle) |
| **Methods** | Funnel analysis, Wilson confidence intervals, logistic regression, Gamma GLM, bootstrap |
| **Tools** | Python (pandas, statsmodels, SciPy, Matplotlib), Google Colab, Power BI |
| **Main result** | Paid search sellers have **2x the odds** of selling within 90 days, and a paid search lead is worth about **1.8x** an organic search lead |

---

## Contents

1. [The question](#the-question)
2. [Key findings](#key-findings)
3. [Data](#data)
4. [Approach](#approach)
5. [Results](#results)
6. [Limitations](#limitations)
7. [Dashboard](#dashboard)
8. [Repository structure](#repository-structure)
9. [How to run it](#how-to-run-it)

---

## The question

Olist is a Brazilian marketplace that signs up small businesses as sellers. Its marketing team brings in leads through paid search, organic search, social, email and other channels. Most companies judge a channel by how many leads it brings in, or how many of those leads sign a contract.

That misses the part that matters. A seller who signs and never sells anything costs the same to acquire as one who sells every week. So this project follows each lead past the signature and asks:

> **Which acquisition channels bring sellers who actually make sales after they sign, and how much is a lead from each channel worth?**

---

## Key findings

| # | Finding | Evidence |
|---|---|---|
| 1 | **Most signed sellers never sell** | Of 667 sellers followed for 90 days, only 293 (43.9%) made a sale |
| 2 | **Paid search signs at the same rate as organic search** | Odds ratio 1.05 (95% CI 0.86 to 1.27) |
| 3 | **But paid search sellers are twice as likely to start selling** | Odds ratio 2.04 (95% CI 1.30 to 3.20), p = 0.002, stable from 1.99 to 2.28 across controls |
| 4 | **Once a seller is active, channel no longer matters** | No difference in 90-day sales by channel (F test p = 0.47) |
| 5 | **A paid search lead is worth about 1.8x an organic search lead** | R$ 8,348 vs R$ 4,646 of 90-day GMV per 100 leads |
| 6 | **Social, email and "other" leads rarely sign** | Social odds ratio 0.44, email 0.23, other 0.30 |
| 7 | **14% of leads have no channel recorded** | 57% of those came through one landing page with broken tracking |

> **What I would tell the marketing team:** judge channels by revenue per lead, not by sign-up rate. On that measure, paid search is the strongest channel you can buy. And fix the tracking on that one landing page, because right now about 1 in 7 leads can't be credited to any channel.

![Seller funnel](images/01_funnel.png)

---

## Data

Two public datasets released by Olist on Kaggle, joined on `seller_id`:

| Dataset | What I used from it |
|---|---|
| [Marketing Funnel by Olist](https://www.kaggle.com/datasets/olistbr/marketing-funnel-olist) | 8,000 marketing-qualified leads (first contact, landing page, origin channel) and 842 closed deals (business type, lead type, segment, sales rep, won date) |
| [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) | Orders and order items, used to see whether and how much each signed seller sold |

The raw data is not stored in this repo. See [`data/README.md`](data/README.md) for how to download it.

### Key definitions

| Term | Meaning |
|---|---|
| Lead | A marketing-qualified lead (MQL) that filled in a form on an Olist landing page |
| Signed | The lead became a closed deal |
| Eligible | A signed seller with at least 90 days of order data after signing (data ends 2018-08-31) |
| Active | An eligible seller with at least one sale within 90 days of signing |
| GMV | Gross merchandise value, the total value of items a seller sold in their first 90 days |
| Small channels | Email, referral and other, merged after the lead stage because together they have only 44 eligible sellers |

### The funnel

| Stage | Count | Rate |
|---|---:|---:|
| Leads | 8,000 | |
| Signed a contract | 842 | 10.5% of leads |
| Eligible (90+ days of data) | 667 | |
| Made a sale within 90 days | 293 | 43.9% of eligible |

---

## Approach

The project runs as three notebooks. Each one ends with a decision log that records what I chose and why.

| Notebook | What it does |
|---|---|
| [`01_data_audit.ipynb`](notebooks/BMA_01_Data_Audit.ipynb) | Checks that the tables join cleanly, finds the missing and "unknown" channel values, traces most untracked leads to one landing page, and sets the 90-day window so late signers aren't unfairly counted as inactive |
| [`02_seller_outcomes.ipynb`](notebooks/BMA_02_Seller_Outcomes.ipynb) | Builds one row per seller with channel, activation and 90-day GMV, and describes the funnel by channel with Wilson confidence intervals |
| [`03_modelling.ipynb`](notebooks/BMA_03_Modelling.ipynb) | Fits one model for each step of the funnel and combines them into expected GMV per lead |

### One model for each step of the funnel

Organic search is the reference channel throughout.

| Step | Sample | Model | Output |
|---|---|---|---|
| Lead → signed | 8,000 leads | Logistic regression | Odds ratio vs organic search |
| Signed → active in 90 days | 667 eligible sellers | Logistic regression, controls for lead type and business type | Adjusted odds ratio |
| GMV of active sellers | 293 active sellers | Gamma GLM with log link, same controls | Ratio of mean GMV |

I used a Gamma model for GMV because it is positive and heavily right-skewed. The median active seller sold R$ 330 in 90 days, but the top 10% of sellers made 65% of all GMV, so a normal linear model would be pulled around by a few large sellers.

Then I multiplied the three steps together to get **expected 90-day GMV per lead** for each channel:

```
E[GMV per lead | channel] = P(sign | channel) × P(active | signed, channel) × E[GMV | active, channel]
```

The confidence intervals for this come from 500 bootstrap resamples.

---

## Results

### Where each channel wins or loses

![Model results](images/03_model_results.png)

| Step | Paid search vs organic search | 95% CI | p-value | What it means |
|---|---:|---:|---:|---|
| Lead → signed | OR 1.05 | 0.86 to 1.27 | 0.64 | Same sign-up rate |
| Signed → active | **OR 2.04** | **1.30 to 3.20** | **0.002** | About twice the odds of making a sale |
| GMV of active sellers | Ratio 1.22 | 0.62 to 2.40 | 0.56 | No clear difference in how much they sell |

On the same mix of businesses, **56.2% of paid search sellers would activate within 90 days, against 39.8% for organic search.**

### Robustness of the paid search result

| Model version | Paid search odds ratio |
|---|---:|
| Main model (lead type + business type) | 2.04 |
| Adding product segment, sales rep, or signing month | 1.99 to 2.28 |
| Without the broken landing page (520 sellers) | 2.28 |

Every version has p < 0.005. Adjusting for business type made the effect slightly larger, not smaller, so paid search is not just bringing in bigger businesses.

### What a lead is worth

![GMV per 100 leads](images/02_gmv_per_100_leads.png)

| Channel | Leads | Sign rate | Activation rate | Active sellers per 100 leads | 90-day GMV per 100 leads | 95% CI |
|---|---:|---:|---:|---:|---:|---:|
| **Paid search** | 1,586 | 12.3% | 56.2% | 6.9 | **R$ 8,348** | 4,536 to 13,643 |
| Organic search | 2,296 | 11.8% | 39.8% | 4.7 | R$ 4,646 | 2,975 to 6,628 |
| Direct traffic | 499 | 11.2% | 46.7% | 5.2 | R$ 3,153 | 1,317 to 5,973 |
| Small channels | 1,110 | 4.7% | 34.1% | 1.6 | R$ 2,179 | 542 to 4,793 |
| Social | 1,350 | 5.6% | 42.6% | 2.4 | R$ 1,597 | 698 to 3,251 |
| Untracked* | 1,159 | 16.7% | 40.5% | 6.7 | R$ 10,133 | 3,837 to 19,778 |

\*Untracked is a gap in the data, not a channel you can buy, so I don't rank it.

The paid search and organic search intervals overlap between R$ 4,536 and R$ 6,628, so the exact size of the gap is uncertain. The direction matches the activation model, which is the result I trust most.

---

## Limitations

| Limitation | Why it matters |
|---|---|
| Observational data | Paid search sellers might differ in ways the data doesn't record, like motivation. I controlled for everything available, but this is not an experiment |
| No cost data | I can compare revenue per lead but not return on ad spend. A paid search lead worth 1.8x more is only a better deal if it costs less than 1.8x as much |
| Small samples after signing | Only 293 sellers were active, so the GMV estimates have wide intervals |
| 90-day window | Some sellers who didn't sell in their first 90 days may have started later |
| One year, one company | The data covers 2017–2018 at Olist in Brazil only |

---

## Dashboard

I also built a Power BI dashboard on the same results. It has two pages: the funnel and channel scorecard, and the model results.

![Dashboard: funnel and channel scorecard](dashboard/Dashboard_Page1.png)

![Dashboard: model results](dashboard/Dashboard_page2.png)

| File | What it is |
|---|---|
| [`Olist_Channel_Dashboard.pdf`](dashboard/Olist_Channel_Dashboard.pdf) | PDF export of the dashboard |
| [`olist_dashboard_data.xlsx`](dashboard/olist_dashboard_data.xlsx) | The data tables the dashboard is built on |

---

## Repository structure

```
olist-seller-acquisition/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md                 # how to download the Kaggle data
├── notebooks/
│   ├── BMA_01_data_audit.ipynb
│   ├── BMA_02_seller_outcomes.ipynb
│   └── BMA_03_modelling.ipynb
├── figures/                      # charts used in this README
└── dashboard/
    ├── Olist_Channel_Dashboard.pdf
    ├── dashboard_page1.png
    ├── dashboard_page2.png
    └── olist_dashboard_data.xlsx
```

---

## How to run it

| Step | Action |
|---|---|
| 1 | Download both datasets (see [`data/README.md`](data/README.md)) and put the CSV files in `data/raw/` |
| 2 | Install the packages: `pip install -r requirements.txt` |
| 3 | Run the notebooks in order: 01, 02, 03. Each one saves the files the next one needs |

I built everything in Google Colab. To run it there, upload the CSVs to your Google Drive and update the file path in the setup cell at the top of each notebook.

---

## Contact

Kuladeep · [LinkedIn]([https://www.linkedin.com/in/YOUR-PROFILE](https://www.linkedin.com/in/kuladeep-roy-813854210/)) · [GitHub](https://github.com/kdeepr)
