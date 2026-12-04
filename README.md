# Lead Conversion Prediction

> Case study from the MIT IDSS Data Science & Machine Learning program.

Predicting which sales leads will become paying customers for ExtraaLearn, an EdTech company, so the sales team can focus on the most promising leads.

## Results

- A **tuned random forest** found **85% of converting leads** (recall) on held-out data, with 84% accuracy.
- **Most important factors:** time spent on the website, first contact through the website rather than the mobile app, profile completion, and page views per visit.
- **Recommendations:** target engaged leads (those who spend more time on the website) with extra offers, track page views per visit, and personalize outreach by age and occupation. Referrals convert well but bring in only 2% of leads.

## Approach

1. **EDA** on 4,612 leads with 15 attributes (occupation, first interaction channel, website activity, media exposure).
2. **Decision tree:** the default tree overfit (100% training accuracy), so I pruned it with a grid search over depth, leaf nodes, and minimum split size.
3. **Random forest:** tuned with a grid search, prioritizing recall, because missing a likely customer costs more than contacting an unlikely one.

## Run it

Download `ExtraaLearn.csv` from [Kaggle](https://www.kaggle.com/datasets/ajinkyachouthai/extraalearn) into `data/`, then:

```bash
pip install -r requirements.txt
jupyter notebook lead_conversion_prediction.ipynb
```

Python · pandas · scikit-learn · matplotlib · seaborn
