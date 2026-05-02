🏥 Healthcare Operations Intelligence Dashboard
📊 Project Overview
This project analyzes hospital operations, patient demand patterns, clinical trends, provider performance, and financial outcomes using a multi-year healthcare dataset (2019–2024). The objective is to transform encounter-level healthcare data into actionable operational insights through interactive dashboards built in Power BI.
The analysis supports decision-making in:


capacity planning


seasonal staffing readiness


medication inventory optimization


blood bank preparedness


provider performance recognition


hospital-level revenue prioritization


admissions and billing forecasting



📁 Dataset Information
The dataset used in this project is a synthetic healthcare dataset created by the dataset author using Python’s Faker library to simulate realistic hospital encounter records for analytics and educational purposes.
Because real healthcare data is privacy-sensitive and restricted, this dataset provides a safe environment for practicing:


healthcare analytics


dashboard development


forecasting


operational trend analysis


Each row represents a hospitalization episode, including patient demographics, admission details, diagnosis, provider assignment, medication usage, insurance provider, billing amount, and discharge information.

⚠️ Dataset Assumptions
The dataset does not include a unique patient identifier.
Therefore:

Distinct patient names were used as a proxy to estimate the number of unique patients.

Since the dataset is synthetically generated, this represents an analytical approximation rather than an exact patient count.
Metrics used in this project:


Total hospitalizations → total number of rows


Estimated unique patients → distinct patient names



📊 Project Scope
This project answers key operational and strategic questions such as:


When do patient admissions peak?


Which diagnoses drive the highest demand?


Which medications require priority stocking?


Which blood groups require seasonal inventory planning?


Which providers generate the highest billing?


Which hospitals contribute the most revenue?


Which insurance providers drive payer mix?


What admission and billing trends are expected over the next five years?



📈 Dashboard Pages
1️⃣ Operations & Patient Flow Dashboard
Analyzes:


patient admissions by month and year


medical condition distribution


medication usage trends


admission type distribution


gender-based utilization


seasonal capacity planning


blood group demand patterns


length-of-stay indicators


Supports:


staffing allocation planning


bed utilization readiness


pharmacy inventory optimization


blood bank preparation strategies



2️⃣ Revenue Analysis & Forecasting Dashboard
Analyzes:


billing performance (2019–2024)


provider-level revenue contribution


hospital-level revenue ranking


insurance provider contribution


diagnosis-based billing distribution


admission forecasting (2025–2029)


revenue forecasting (2025–2029)


Supports:


strategic investment decisions


payer relationship prioritization


operational scaling strategies



🩺 Key Clinical Insights
Across the six-year analysis period:


Arthritis was the most common medical condition


Diabetes and hypertension followed closely


Lipitor was the most frequently prescribed medication


Ibuprofen and Aspirin ranked next in usage


These patterns highlight strong chronic disease management demand.

🩸 Blood Inventory Planning Insights
The highest patient volumes were associated with:


B+


A+


O+


O−


AB+


Peak admission months across these groups included:
May, June, July, August, and December
These seasonal trends support proactive blood bank stock planning.

👨‍⚕️ Star Provider Identification
Top-performing providers were identified based on billing contribution exceeding institutional averages, including:
Michael Johnson
James Smith
Matthew Smith
David Smith
Christopher Brown
Daniel Smith
Elizabeth Smith
John Johnson
Robert Johnson
John Smith
Robert Smith
Michael Smith
Anthony Smith
David Johnson
Lisa Smith
William Johnson
William Miller
Mary Smith
Tammy Smith
Michael Martin
Among them, the highest contributors included:


Michael Smith


Robert Smith


John Smith


Robert Johnson



🏥 Top Revenue-Contributing Hospitals
Top-performing hospitals by revenue included:


Johnson PLC


Smith PLC


Smith Ltd


Smith Group


Johnson Inc


Brown LLC


Johnson–Smith Group


These facilities represent priority candidates for infrastructure investment alignment.

🧾 Insurance Provider Insights
Cigna emerged as the top revenue-contributing insurance provider, indicating strong payer influence within the billing mix.

📉 Forecasting Insights (2025–2029)
Forecast models indicate:


stable projected patient admissions


consistent baseline billing expectations


widening forecast uncertainty over longer horizons


These projections support proactive workforce and infrastructure planning.

🛠️ Tools Used


Power BI


DAX


Power Query


Excel

