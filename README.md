# Equipment Failure Prediction

**Which machines should be serviced now, and how much would that save compared with waiting for them to break?**

This project uses machine sensor readings (temperature, speed, torque and tool wear) to predict failures and choose the most cost-effective time to act.

> **Status:** in progress. Step 1 is under way.

## Plan

1. Load and check the data: [`01_explore_data.ipynb`](01_explore_data.ipynb)
2. Explore what happens before failures
3. Create engineering features, such as mechanical power from torque and speed
4. Train and compare models
5. Choose the alert level with the lowest cost
6. Summarize the results

## Data

[AI4I 2020 Predictive Maintenance Dataset](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset) (S. Matzka, 2020), UCI Machine Learning Repository. The data is synthetic, so the results show the method rather than the performance of real machines.

## Run it

Open the notebook in Google Colab with the badge at the top, then choose **Runtime > Run all**.
