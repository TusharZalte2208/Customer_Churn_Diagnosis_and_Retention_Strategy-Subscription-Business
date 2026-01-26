Customer Churn Diagnosis & Retention Strategy

SaaS Subscription | Consulting-Style Analytics Project

🚀 What this project does (TL;DR)

Diagnoses why, when, and who customers churn

Quantifies revenue at risk (ARR)

Identifies high-risk, high-value customers

Designs ROI-backed retention strategies

📌 Built to mirror MBB-style churn and growth engagements

🎯 Business Problem

Rising customer churn is threatening long-term ARR growth.
Leadership wants to understand the drivers and fix churn profitably.

Key questions answered:

Why do customers churn?

When do they churn in the lifecycle?

Which customers put the most revenue at risk?

What actions will reduce churn with positive ROI?

📊 Key Outcomes

Identified early-lifecycle churn as the biggest leakage point

Isolated top churn drivers (engagement, pricing, CX)

Quantified ARR at risk by segment

Designed targeted interventions with 3–5% retention uplift potential

🧾 Dataset (SaaS Subscription Model)

Customer base: ~120k users
Plans: Basic / Pro / Enterprise
Billing: Monthly & Annual

Data used:

Customer profile & plan data

Product usage & engagement metrics

Billing issues & support interactions

📌 Cost & churn logic modeled using real SaaS assumptions

🗂️ Repository Structure (Simple View)
Customer_Churn_Project/
├── data/           # Customer, usage, billing data
├── notebooks/      # Python analysis & churn modeling
├── sql/            # Segment-level aggregations
├── dashboards/     # Power BI executive dashboard
├── presentation/   # Retention strategy (PPT)
└── README.md

🧠 How the analysis works (High level)
1️⃣ When do customers churn?

Cohort retention analysis

Early vs mid vs late lifecycle churn

2️⃣ Who is most at risk?

Segmentation by:

Plan type

Engagement

Tenure

Revenue value

3️⃣ Why do they churn?

Churn drivers grouped into MECE buckets:

Product & engagement

Pricing & value

Experience & operations

4️⃣ How much revenue is at risk?

MRR & ARR loss calculation

Revenue-at-risk by segment

📈 Example Insights

~45% of churn occurs within first 90 days → onboarding failure

Low-engagement users are 3× more likely to churn

A small high-value cohort contributes 60%+ of ARR at risk

Payment failures and support delays drive involuntary churn

🎯 Retention Strategy (Consulting Lens)
Area	Target	Example Actions
Onboarding	Early churn	Guided setup, activation milestones
Engagement	Mid-life churn	Usage nudges, feature prompts
Pricing	Price-sensitive churn	Plan right-sizing, save-offers
Operations	Involuntary churn	Payment retries, SLA improvements

📌 Each lever is linked to expected retention & ARR impact

🛠️ Tools Used

Python (Pandas, NumPy, modeling)

SQL

Power BI

Excel

PowerPoint (consulting-style deck)
