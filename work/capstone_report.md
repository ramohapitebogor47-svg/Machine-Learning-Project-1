# Capstone Report — Content Refresh Opportunity Scoring

- **Author:** Tebogo Ramohapi
- **Lane:** Refresh / Content Opportunity Scoring
- **Repo:** `https://github.com/ramohapitebogor47-svg/Machine-Learning-Project-1`
- **Date:** 2026-12-13

## 0. Abstract
Which content pages should an SEO team review and rewrite first to maximize the impact of their limited editorial resources? We analyzed 78 million rows of daily performance data from the FlyRank internship warehouse, training a Random Forest model to predict traffic declines using historical clicks, impressions, CTR, and staleness. We evaluated this model against a simple heuristic baseline using two distinct validation designs: a Time-Aware split (predicting future drops for known clients) and a Grouped-by-Client split (testing on completely unseen clients). Under the Time-Aware split, the Random Forest observed a Precision@50 of 0.74, beating the baseline's 0.64; however, under the Grouped split, the model dropped to 0.64, underperforming the baseline's robust 0.86. This reveals that while complex models can predict short-term trends for known clients, a transparent rule-based heuristic generalizes significantly better to new clients, proving that honest grouped validation is mandatory before deploying predictive models.

## 1. Problem framing
- **The Decision:** Which specific pages should the content team review and rewrite first this week?
- **Unit of Analysis:** One row represents one content item (a webpage) on a specific day.
- **The Output:** A ranked action queue (CSV) with probability scores (0 to 100%) and reason codes.
- **The Action:** The content team assigns writers to refresh or rewrite the top 50 pages on the list. 
- **Cost of a Wrong Call:** If we recommend a healthy page, the company wastes money on writer salaries and risks altering a page that was already ranking well. If we miss a declining page, the company loses potential traffic and revenue.
- **Why ML helps:** A fixed rule treats a page with 5 views the same as a page with 50,000 views. ML can look at complex interactions (CTR, staleness, impressions) simultaneously to find patterns a human would miss.

## 2. Data safety
- **Data Used:** FlyRank internship warehouse on Hugging Face (`fact_content_daily_performance` and `dim_content`).
- **Time Windows:** Features are from Jan–Mar 2026. The target label is from April 2026. June 2026 was kept completely sealed.
- **Excluded Fields:** We explicitly excluded `trend_direction`, `trend_pct`, and `health_score`. These are label-derived fields (using them causes target leakage) or product decision flags.
- **Pseudonymous IDs:** We used `content_hash_id` and `client_hash_id` strictly for grouping and joining, never as features. No client names, URLs, or private queries appear anywhere.

## 3. Baseline
- **The Rule:** If a page has a CTR < 1%, it gets 100 points. If it is 31-90 days stale, it gets 50 points. 
- **Fair Comparison:** The baseline was evaluated on the exact same data splits, using the exact same metric (Precision@50) as the ML model.
- **Baseline Scores:** 0.64 on the Time-Aware split, and 0.86 on the Grouped-by-Client split.

## 4. Model / analysis
- **The Model:** Random Forest Classifier.
- **The Target (Label):** `is_declining` (1 if April traffic drops below the Jan-Mar average, 0 if healthy).
- **The Features (4 exact features):** `past_clicks`, `past_impr`, `past_ctr`, `days_stale`. (All calculated strictly from historical Jan-Mar data).
- **Leakage Harness:** We fed the model a calculated trend percentage derived directly from the label. It scored a fake 1.000. We removed it and kept the honest score (0.618) to prove our pipeline catches leaks.

## 5. Evaluation
- **The Split:** We used a **Grouped by Client split** (80% train, 20% test) to test on unseen clients. We also used a **Time-Aware split** (Train Jan-Mar, Test April) to test future prediction for known clients.
- **Metrics & Results:**
  - *Time-Aware:* Model (0.74) beat Baseline (0.64).
  - *Grouped:* Baseline (0.86) beat Model (0.64).
- **Error Analysis:** The model's main weakness (False Positives) is that it gets distracted by terrible CTR. It flags pages with high impressions but 0 clicks, which are often "zero-click searches" where the user gets the answer directly on Google. 

## 6. Interpretation
- **What the model found:** The Random Forest relied heavily on `clicks` (46.7%) and `impressions` (38.6%). It almost completely ignored `days_stale` (0.06%), proving the model found staleness to be a weak standalone signal.
- **Surprises/Negative Results:** The complex model overfit on unseen clients (dropping to 0.64), while the rigid baseline rule generalized better (0.86). A well-understood negative result (the ML model losing) is a valid and valuable scientific finding.

## 7. Recommendation
- **The Playbook:** We built a ranked action queue. **The Baseline Rule explains the "why"** (Reason Codes: `LOW_CTR`, `STALE_CONTENT`), and **the Model Score dictates the "what first"** (Ordering the queue by probability).
- **Human Limits:** The queue never authorizes an automated rewrite. A human must review "Quiet Risks" (high model score, but Rule says no flag) and massive traffic spikes (>20x).
- **Tomorrow's Action:** A FlyRank editor opens the CSV, looks at the top 50 rows, and assigns writers based on the explicit Reason Codes. 

## 8. Reproducibility
- **Environment:** Python, DuckDB, Scikit-Learn, Pandas. 
- **Random Seeds:** `random_state=42`, `np.random.seed(42)` used globally to ensure deterministic outputs.
- **Commands:** The notebooks (`w01` through `w07`) can be run top-to-bottom in Google Colab to regenerate the data pipeline and model from a fresh clone.
- **Sealed Evaluation:** The June 2026 month was isolated in a separate partitioned file and never accessed during feature engineering or training.

## 9. Acknowledgments & data credit
Built on the FlyRank ML Internship dataset. Credits to [FlyRank.ai](https://flyrank.ai) for providing the data and infrastructure for this research.
