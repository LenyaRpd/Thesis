Fitbit Wear-Time & Sedentary Behaviour Analysis Framework
Oncology Survivors (Age ≥60) – Research-Grade Computational Pipeline
Overview

This project implements a reproducible computational framework for analyzing sedentary behaviour and device wear-time compliance using Fitbit wearable data.

The system was developed within the context of a Master’s thesis focusing on oncology survivors aged 60 years and older. It provides a transparent, parameter-driven pipeline for transforming raw Fitbit exports into epidemiologically meaningful behavioural metrics.

Unlike descriptive dashboards, this framework embeds methodological validation, bias mitigation, and compliance-adjusted exposure modeling directly into the computational logic.

Research Motivation

Sedentary behaviour is an independent risk factor for adverse outcomes in oncology populations. However, wearable-derived sedentary metrics are only valid if:

Device wear-time is properly validated

Sleep is separated from waking sedentary exposure

Exposure is normalized to monitored awake time

Thresholds are applied transparently

Many wearable-based studies do not fully document their wear-time logic or exposure normalization strategy. This project addresses that gap.

Core Features
1. Hybrid Wear-Time Detection

Two alternative wear detection mechanisms are implemented:

Heart-Rate–Based Detection

W_HR(d) = number of unique minute-level HR timestamps

If heart rate is recorded at a given minute, the device is assumed to be worn.

Summary-Based Detection

W_SUM(d) = sedentary + light + fairly + very active minutes

Auto-Selection Logic

W(d) = W_HR(d) if HR exists
       otherwise W_SUM(d)

This hybrid logic improves robustness and reduces non-wear bias.

2. Sleep-Adjusted Sedentary Exposure

Sedentary behaviour is defined as waking inactivity.

To prevent sleep from inflating sedentary estimates:

Sed_awake(d) = max(Sedentary − Sleep, 0)
Wear_awake(d) = max(Wear − Sleep, 0)

This ensures alignment with epidemiological definitions of sedentary behaviour.

3. Normalized Sedentary Burden

Absolute sedentary hours alone can be misleading when wear-time varies.

The system introduces a compliance-adjusted exposure metric:

Sed_pct(d) = Sed_awake(d) / Wear_awake(d)

This represents the proportion of monitored waking time spent sedentary.

4. Wear-Time Validity Criteria

Daily validity threshold (default: 10 hours/day):

Valid(d) = 1 if WearHours(d) ≥ T
           0 otherwise

Weekly compliance requirement ensures sustained monitoring rather than isolated valid days.

5. Sedentary Classification Model

Daily sedentary exposure categories:

<6 hours → Low

6–8 hours → Moderate

8–10 hours → High

≥10 hours → Very High

These thresholds support clinical interpretability in older oncology populations.

Architecture

Client–Server Pipeline:

User Upload
   ↓
Flask Web Server
   ↓
Analysis Engine (Python)
   ↓
Structured JSON Output
   ↓
Frontend Visualization

All computations are deterministic and parameter-driven.

Reproducibility

This framework is:

Deterministic

Formula-based

Transparent in derivation

Threshold-parameterized

Suitable for large datasets

Given identical input and parameter values, the output will be identical.

Target Population

Designed for:

Oncology survivors

Age ≥60 years

Continuous passive Fitbit monitoring

However, the analytical logic can be adapted to other wearable datasets.

Bias Considerations

The system explicitly acknowledges:

Non-wear misclassification

Proprietary sedentary algorithm opacity

Sleep detection inaccuracies

Threshold sensitivity

Sensitivity analyses can be performed by modifying:

Wear-time threshold (e.g., 8h vs 10h)

HR-only vs summary-only detection

Inclusion criteria

Scientific Contribution

This project contributes:

A hybrid HR + activity-based wear detection algorithm

Sleep-adjusted sedentary operationalization

Normalized behavioural composition metric (Sed_pct)

Transparent wearable-data processing architecture

It bridges digital health analytics, oncology survivorship research, and computational reproducibility.

Running the Application
python app.py

Open in browser:

http://localhost:5000

Upload a Fitbit export file (.csv or .xlsx) to generate structured behavioural metrics.
