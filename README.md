# Equipment Failure Prediction

**When should a machine be stopped for service, and how much does that save compared with waiting for it to break?**

Using 10,000 machine readings, this project predicts failures from temperature, speed, torque and tool wear, then chooses the alert level that costs the least.

## Results

On 2,500 readings the model had not seen:

- **85% of failures caught** (72 of 85), with 16 false alarms among 88 alerts
- **74% lower cost** than waiting for breakdowns, assuming a breakdown costs 10 times as much as a planned service
- **Cheapest strategy at every cost ratio tested**, from 2 to 50 times

![Cost of three maintenance strategies](images/strategies.png)

## What causes failures

Combining sensor readings into physical quantities (power, temperature difference and strain) made the danger zones clear. It also raised the model's average precision in cross-validation from 0.79 to 0.91.

![Operating conditions that lead to power, heat and overstrain failures](images/danger_zones.png)

## Recommendation

- **Heat, power and overstrain failures:** use the model's alerts. It caught all of them in the test set.
- **Tool wear failures:** replace tools on a fixed schedule. The model missed 11 of 13, because they happen at a random point between 200 and 240 minutes of wear.

## Limitations

- **The data is synthetic.** Three failure types follow published rules that the engineered features match, so scores on real machines would be lower.
- **The costs are assumptions**, not measured figures.
- **Alerts are assumed to arrive in time.** The data cannot show how far ahead a failure could be predicted.
- Trained on earlier rows and tested on later ones, average precision was 0.84, compared with 0.89 on the random test set.

## Notebooks

1. [`01_explore_data.ipynb`](01_explore_data.ipynb): data quality checks and failure rates
2. [`02_failure_patterns.ipynb`](02_failure_patterns.ipynb): causes of failure and engineered features
3. [`03_model_and_cost.ipynb`](03_model_and_cost.ipynb): models, alert level, costs and results

To run one, open it and click the Colab badge at the top, then choose **Runtime > Run all**.

## Data

AI4I 2020 Predictive Maintenance Dataset (2020), UCI Machine Learning Repository, [doi.org/10.24432/C5HS5C](https://doi.org/10.24432/C5HS5C), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The copy in `data/` is unmodified.

**Tools:** Python, pandas, NumPy, scikit-learn, Matplotlib
