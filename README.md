# Smoking and Health Analysis Dashboard

**Student:** Mokshil Shah  |  **Tool used:** Power BI

## 1. Project overview
A healthcare analytics dashboard for management to monitor patient KPIs, smoking patterns, health conditions by organ, and trends across age group, gender and region. It is for educational and exploratory analysis and does not diagnose or prove that smoking causes any condition.

## 2. Dataset
10,000 patients x 15 columns (Patient_ID, Age, Gender, Region, Diagnosis_Date, Smoking_Status, Cigarettes_Per_Day, Years_Smoking, Diagnosed_Organ, Health_Condition, Total_Cholesterol_mg_dL, Systolic_BP_mmHg, Diastolic_BP_mmHg, BMI, Resting_Heart_Rate_bpm). Ages 18 to 85; diagnosis dates 01 Jan 2021 to 30 Sep 2026.

## 3. Data preparation
- Checks done: missing values (none), data types.
- Fields I created (DAX): Age Group (18-29, 30-44, 45-59, 60+) and BP Risk Category (Lower Range, Elevated, High). TODO - write the exact thresholds you used.

## 4. KPI definitions
- Total Patients = COUNTROWS / DISTINCTCOUNT(Patient_ID)
- Current Smokers = COUNTROWS filtered on Smoking_Status = "Current Smoker"
- Patients with a recorded organ category = TODO - state how you treated "No Recorded Organ Condition"
- Patients with a recorded health condition = TODO - state how you treated "No Diagnosed Condition"

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

## 6. Key findings
(Full-dataset figures; check and rewrite in your own words.)
1. 3,015 of 10,000 patients (30.2%) are current smokers; 2,722 are former smokers and 4,263 never smoked.
2. Lungs (2,792) and Heart (2,197) are the most common diagnosed organs; 2,773 patients have no recorded organ condition.
3. 5,772 patients have a diagnosed condition; COPD (717) and Reduced Lung Function (689) lead.
4. North has the most patients (2,400), East the fewest (1,746).

## 7. Recommendations
1. TODO
2. TODO

## 8. How to use the dashboard
TODO - list slicers and what they filter.

## 9. Limitations
TODO - observational data, no causal claims.
