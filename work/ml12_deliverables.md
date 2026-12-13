# ML-12 Deliverables

## 1. 5-Minute Demo Outline
- **The Problem (1 min):** SEO teams waste money rewriting healthy pages. We need a way to prioritize the top 50 pages that actually need fixing.
- **The Data & Method (1 min):** We used 78M rows of FlyRank data. We trained a Random Forest model to predict if a page's April traffic would drop, using Jan-Mar features (clicks, impressions, CTR, staleness).
- **The Generalization Gap (2 mins):** We used two tests. A Time-Aware split (predicting the future for known clients) where the Model won (0.74 vs 0.64). And a Grouped-by-Client split (testing on totally unseen clients) where the Model failed (0.64) and the Baseline Rule won (0.86).
- **The Recommendation (1 min):** We built an Action Playbook. The Rule explains the "why" (Reason codes), and the Model orders the "what first". We recommend the baseline rule for new clients.

## 2. Social-Post Cut
Does a complex ML model always beat a simple rule? I just finished my FlyRank ML Internship capstone to find out. I trained a Random Forest on 78 million rows of search data to predict content decline. Under a standard time-split, the model beat my baseline rule (0.74 vs 0.64). But when I tested it on completely unseen clients, the model dropped to 0.64, while the simple "Low CTR + Stale" rule held strong at 0.86. Lesson: Complex models memorize client quirks. Transparent rules generalize. Always use grouped validation! Read the full paper here: https://ramohapitebogor47-svg.github.io/Machine-Learning-Project-1/

## 3. 3-Sentence Employer-Facing Summary
1. I built a Content Action Playbook that combines a Random Forest model with a baseline heuristic rule to prioritize which SEO pages need rewriting first.
2. I trained the model on 78 million rows of daily performance data, using strict grouped-by-client validation to ensure it generalized to new clients without data leakage.
3. The project showed that while the ML model predicted future drops for known clients (0.74 Precision@50), the simple baseline rule was far more robust on unseen clients (0.86), proving that complex ML isn't always the answer.
