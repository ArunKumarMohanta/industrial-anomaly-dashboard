# Industrial Anomaly Dashboard — Predictive Maintenance

A Streamlit dashboard that flags industrial equipment likely to fail using a One-Class SVM trained on the AI4I 2020 dataset.

## Contents

- [What it is](#what-it-is)
- [Who it's for](#who-its-for)
- [Why it matters](#why-it-matters)
- [How it works](#how-it-works)
- [Run it locally](#run-it-locally)
- [Project structure](#project-structure)
- [Notes](#notes)

## What it is

The dashboard monitors five sensor readings: air temperature, process temperature, rotational speed, torque, and tool wear. It flags records that deviate from normal operating behaviour, shows how close the current reading is to the failure boundary, and points to the sensor most likely causing the issue.

It is built with Streamlit, Plotly, and scikit-learn, and runs on the AI4I 2020 dataset from the UCI Machine Learning Repository. The trained model is bundled with the app, so it loads locally with minimal setup.

## Who it's for

* **Plant & Facility Managers** run manufacturing units, textile/automotive lines, or large commercial buildings with critical motors, pumps, and HVAC equipment. They need to know which assets are at risk of failing in the coming weeks rather than just reviewing last month's inspection logs. The dashboard provides a live view of equipment health and a prioritised list of what to inspect first.
* **Maintenance Technicians** handle on-floor repairs. Instead of a vague "anomaly detected" alert, they need actionable guidance before walking up to a machine—such as "high torque, low RPM, check bearings." The dashboard's feature attribution panel highlights the primary sensor to inspect.

## Why it matters

Unplanned downtime hits Indian manufacturing units and MSMEs hard—especially during tight dispatch cycles or peak production shifts. A single critical motor or CNC breakdown can lead to hours of lost output, overtime labour, emergency spare-part procurement, and cascading wear on connected machinery.

Preventive maintenance schedules help, but they often result in inspecting healthy machines unnecessarily while still missing sudden faults between scheduled shutdowns. Predictive maintenance bridges that gap using sensor data already available on modern equipment.

An illustrative annual estimate for a mid-sized Indian manufacturing plant with 500 critical assets:

| Metric | Before | After |
| :--- | :--- | :--- |
| Unplanned downtime per year | 8–12 incidents | 2–4 incidents |
| Emergency repair costs | ~₹12–15 lakhs | ~₹3–4 lakhs |
| Net annual benefit | — | ~₹15–20 lakhs |

*Note: These figures are illustrative estimates. Actual savings depend on plant capacity, machine class, spare-part lead times, and how effectively alerts are integrated into maintenance workflows.*

## How it works

**Dataset**  
The AI4I 2020 Predictive Maintenance Dataset (UCI Machine Learning Repository, Matzka, 2020) contains 10,000 records, five physical sensor features, and a ground-truth failure label used strictly for evaluation. Failures account for roughly 3.4% of the data, meaning a standard supervised classifier trained on raw labels tends to overfit to "no failure" most of the time.

**Approach**  
The model uses unsupervised anomaly detection. It trains exclusively on healthy records to learn the boundary of normal operation and flags any new reading falling outside that boundary. This eliminates the class-imbalance issue and works well for machines with limited historical failure logs.

Three algorithms were evaluated using a contamination parameter of 3.4% to match the expected outlier rate, and predictions were scored against the held-out ground-truth labels:

| Model | Recall | Precision | F1 | Train time |
| :--- | :--- | :--- | :--- | :--- |
| Isolation Forest | 0.635 | 0.115 | 0.195 | ~0.3s |
| Local Outlier Factor | 0.561 | 0.132 | 0.214 | ~0.5s |
| **One-Class SVM** | **0.694** | **0.139** | **0.232** | ~1.2s |

**Why One-Class SVM**  
It caught the highest share of actual failures without overwhelming maintenance teams with false alarms. The RBF kernel captures non-linear failure combinations—such as high torque paired with low RPM—that tree-based methods often miss, while still training in about 1.2 seconds on a 10,000-row dataset.

## Run it locally

1. **Clone the repository**
   ```bash
   git clone [https://github.com/](https://github.com/)ArunKumarMohanta/industrial-anomaly-dashboard.git
   cd industrial-anomaly-dashboard