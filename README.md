# Hospital Operations RCA Project

## Executive Overview
The Hospital Operations Root Cause Analysis (RCA) Project is a healthcare analytics solution designed to investigate operational inefficiencies, patient satisfaction decline, and revenue leakage across hospital branches. Unlike dashboards that only show what happened, this RCA framework explains why performance issues occurred and provides actionable recommendations for hospital administrators, operations managers, and financial teams.

This project leverages Python, Pandas, and Matplotlib to validate business problems, drill down into KPIs, and uncover root causes behind operational challenges.

## 📊 Project Objectives
- Validate whether the decline in patient satisfaction and revenue in March was genuine.
- Create KPIs for root cause analysis (waiting time, satisfaction, collection rate, pending payments).
- Compare performance month by month (Jan–Apr).
- Drill down from month → department → admission type → doctor workload.
- Convert Python outputs into business recommendations for hospital management.

## 📂 Dataset Overview
- Time Period: Jan – Apr
- Patients: 8,000+
- Cities: 6 hospital branches
- Departments: 5 major departments
- Columns: Patient demographics, admission type, doctor, waiting time, treatment cost, billing, satisfaction score
- Engineered KPIs: Collection rate, pending amount, high wait flag, low satisfaction flag

## 🛠️ Data Cleaning Approach
- Date Conversion: Safe parsing with invalid date flagging.
- Missing Values: Imputed using department-level medians.
- Billing: Derived billed amount from treatment cost × discount.
- Standardization: Cleaned text fields (city, department, doctor, insurance type).
- KPI Engineering: Added collection_rate, pending_amount, flags for high wait & low satisfaction.

## 📅 Monthly KPI Validation
✅ Finding: March was genuinely worse — waiting time jumped 46%, satisfaction dropped below 3.0, collection rate fell 13 points, pending payments spiked.

## 🏥 Department-Level RCA
- Emergency: Highest waiting time (68 min) + highest pending payments.
- Cardiology: Second highest waiting time (61 min) + high pending payments.
- Other Departments: Dermatology, Pediatrics, General Medicine remained stable.

## 🎯 Problem concentrated in Emergency & Cardiology — not spread across all departments.
⚡ Root Cause: Emergency admissions surged in March → doctor overload → longer queues → patient dissatisfaction → delayed payments.

## 💡 Business Recommendations
- Add Temporary Staffing in Emergency & Cardiology during peak demand.
- Improve Queue Management with triage-based systems & wait-time displays.
- Daily Pending Payment Monitoring by department.
- Weekly Doctor Workload Review to rebalance patient distribution.
- Real-Time Alerts when waiting time exceeds 60 minutes.

## 📊 Tools & Implementation
- Languages: Python
- Libraries: Pandas, Matplotlib
- Visualization: Power BI dashboard with 6 visuals, 5 KPI cards, 4 slicers
- Theme: Dark navy executive dashboard

## 🎯 Key Takeaways
- March performance decline validated across all KPIs.
- Root cause: Emergency admission surge → doctor overload → waiting time spike → satisfaction drop → billing delays.
- Problem concentrated in Emergency & Cardiology.
- RCA framework: Problem → KPI Validation → Drill Down → Root Cause → Recommendation.

## 🚀 Future Scope
- Predictive modeling for patient admission surges.
- AI-based workload balancing for doctors.
- Real-time patient satisfaction monitoring.
- Automated billing alerts & collections optimization.

## ✨ “I did not just analyze data — I investigated a business problem.”
