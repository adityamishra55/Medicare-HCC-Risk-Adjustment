# Medicare-HCC-Risk-Adjustment
CMS-HCC v28 risk adjustment analysis on behavioral health cohort; diabetes comorbidity impact. SQL + Tableau + synthetic data.


# Medicare HCC Risk Adjustment Analysis
## Behavioral Health Population: Diabetes Comorbidity Impact Study

---

## Project Overview

Comprehensive risk adjustment analytics system analyzing Medicare behavioral health patients to quantify the cost impact of diabetes comorbidity using the CMS-HCC Version 28 risk adjustment model.

**Key Finding:** Patients with both behavioral health conditions and diabetes have **26% higher RAF scores** and cost **$3,924 more annually** than behavioral health patients without diabetes, representing a **$24.97 million** total cost impact across 6,363 dual-diagnosis patients.

---

## Business Problem

Healthcare organizations serving behavioral health populations need to understand the financial impact of diabetes comorbidity to:
- Allocate care management resources effectively
- Design integrated care programs
- Forecast Medicare Advantage revenue
- Support value-based contracting strategies

---

## Key Findings

### Primary Insight: Dual Diagnosis Cost Impact
- **BH + Diabetes patients:** RAF Score 1.582, Annual Cost $18,986
- **BH Only patients:** RAF Score 1.255, Annual Cost $15,055
- **Difference:** 26% higher risk scores, $3,924 additional cost per patient
- **Population Impact:** 6,363 dual-diagnosis patients (63.6% of BH population)
- **Total Financial Impact:** $24.97 million annually

### Population Characteristics
- **Total Patients Analyzed:** 10,000 Medicare beneficiaries
- **Average RAF Score:** 1.463 (46% above national average of 1.0)
- **Total Projected Cost:** $175.6 million annually
- **Average Cost Per Patient:** $17,600
- **Average HCCs Per Patient:** 2.8 chronic conditions

### Top 5 Most Prevalent Conditions
1. Major Depressive/Bipolar/Paranoid Disorders - 2,686 patients (26.9%)
2. Psychotic Disorders and Bipolar Disorder - 2,676 patients (26.8%)
3. Diabetes with Chronic Complications - 2,464 patients (24.6%)
4. Reactive and Unspecified Psychosis - 2,395 patients (24.0%)
5. Substance Use Disorder Moderate/Severe - 2,149 patients (21.5%)

### Geographic Distribution
- **Maine:** 70% of population
- **New Hampshire:** 30% of population
- **Highest cost system:** Coastal Maine Health Network ($33.58M)
- **Urban/Suburban/Rural** mix with varying risk profiles

---

## 🔧 Technical Architecture

### Data Infrastructure
- **Database:** SQL Server 2022 (Docker container on Mac)
- **ETL Tool:** Python 3 (data generation)
- **Database Management:** Azure Data Studio
- **Visualization:** Tableau Public
- **Data Volume:** 61,057 total records across 4 tables

### Database Schema
```
Medicare_Risk_Adjustment Database
├── Patients (10,000 rows)
│   └── Demographics, enrollment, BH conditions, health system attribution
├── Claims (50,000 rows)
│   └── ICD-10 diagnoses, service dates, provider specialty, claim amounts
├── HCC_Crosswalk (1,000 rows)
│   └── ICD-10 to HCC mappings with CMS V28 coefficients
└── HCC_Hierarchy (57 rows)
    └── Parent-child relationships for hierarchy rules
```

### Risk Adjustment Calculation Process
1. **Map Claims to HCCs:** Join diagnosis codes to HCC crosswalk
2. **Calculate Demographics:** Age/gender-based baseline coefficients
3. **Apply Hierarchies:** Remove child HCCs when parent exists (CMS compliance)
4. **Calculate RAF Scores:** Demographic coefficient + Disease coefficients
5. **Estimate Costs:** RAF Score × $12,000 base rate

---

## 💻 Technical Implementation

### SQL Views Created
```sql
vw_Patient_HCCs_Raw                  -- Maps claims to HCCs
vw_Demographic_Factors               -- Age/gender coefficients
vw_Patient_HCCs_After_Hierarchy      -- Applies CMS hierarchy rules
vw_Patient_Risk_Scores               -- Final RAF calculations
```

### Key SQL Capabilities Demonstrated
- Complex multi-table JOINs (4 tables)
- Advanced CASE statements for demographic scoring
- NOT EXISTS subqueries for hierarchy logic
- Window functions and aggregations
- Data validation and quality checks
- Performance-optimized views

### Data Sources & Compliance
- **CMS-HCC Model:** Official V28 specifications (2024)
- **ICD-10 Mappings:** CMS published crosswalk
- **Coefficients:** Official 2024 rate announcement values
- **Hierarchy Rules:** CMS regulatory specifications
- **Patient Data:** Synthetic data generated for demonstration (no PHI)

---

## 📊 Dashboards & Visualizations

### Dashboard 1: Dual Diagnosis Impact ⭐
- RAF score comparison (BH+Diabetes vs BH Only)
- Cost comparison with key finding callout
- Population impact metrics

### Dashboard 2: Executive Summary
- 6 Key Performance Indicators
- Total patients, average RAF, total cost
- Dual diagnosis prevalence
- Clean executive-friendly layout

### Dashboard 3: Health System Performance
- 10 regional health systems compared
- Total cost by system (bar chart)
- Detailed scorecard with all metrics
- Identifies highest-cost systems

### Dashboard 4: Top Chronic Conditions
- Top 5 HCCs by patient prevalence
- Shows disease burden distribution
- Validates dual diagnosis focus (3 BH + diabetes in top 5)

### Dashboard 5: Health System Scorecard
- Detailed table with all system metrics
- RAF scores, dual diagnosis rates, patient demographics
- Operational performance benchmarking

### Dashboard 6: Demographics Analysis
- Risk score heat map by age/gender
- Shows risk increases with age
- Males have slightly higher RAF in most age groups

---

## Business Recommendations

Based on the analysis, I recommend:

1. **Integrated Care Programs:** Design specialized programs for dual-diagnosis patients to address both BH and diabetes simultaneously, potentially reducing complications and costs

2. **Risk Stratification:** Implement tiered care management based on RAF scores, with intensive case management for patients with RAF > 2.0

3. **Provider Education:** Focus on proper HCC coding for BH-diabetes comorbidities to ensure accurate risk capture and appropriate reimbursement

4. **Network Optimization:** Analyze variation across health systems (67.4% dual dx rate at Capital Region vs 62% at Midcoast) to identify and share best practices

5. **Predictive Modeling:** Use this baseline to develop predictive models for identifying patients at risk of developing diabetes comorbidity

---

## 🛠️ Tools & Technologies

- **SQL Server 2022** - Database management
- **Azure Data Studio** - Query development and testing
- **Python 3** - Data generation and ETL
- **Tableau Public** - Interactive dashboards
- **Docker** - SQL Server containerization on Mac
- **CMS-HCC V28 Model** - Official risk adjustment methodology

---

## 📁 Project Structure

```
Medicare_HCC_Risk_Adjustment/
├── Data/
│   ├── Patients.csv (10,000 rows)
│   ├── Claims.csv (50,000 rows)
│   ├── HCC_Crosswalk.csv (1,000 ICD-10 codes)
│   └── HCC_Hierarchy.csv (57 hierarchy rules)
├── SQL/
│   ├── 01_Create_Database.sql
│   ├── 02_Create_Tables.sql
│   ├── 03_Create_Views.sql
│   └── 04_Analytical_Queries.sql
├── Dashboards/
│   ├── Medicare_HCC_Analysis.twbx (Tableau workbook)
│   └── Screenshots/ (6 dashboard images)
└── README.md
```

---

## 🎓 Skills Demonstrated

### Healthcare Domain
- Medicare risk adjustment methodology
- CMS-HCC V28 model implementation
- Hierarchical Condition Categories (HCC) knowledge
- CD-10 coding understanding
- Healthcare analytics and KPI development

### Technical Skills
- Advanced SQL (joins, subqueries, window functions, CTEs)
- Database design and normalization
- Data modeling (star schema approach)
- ETL process development
- Data visualization (Tableau)
- Python scripting
- Data quality validation

### Analytical Skills
- Business intelligence and KPI development
- Comparative analysis
- Cost impact quantification
- Population health analytics
- Performance benchmarking

---

## 📞 Disclaimer

This is a portfolio project using synthetic data to demonstrate healthcare analytics capabilities. All patient data is fictitious and generated for educational purposes. No actual Protected Health Information (PHI) was used. The methodology follows official CMS-HCC V28 specifications, but findings are illustrative only.

---

## 📚 References

- CMS-HCC Model Version 28 (2024): https://www.cms.gov/medicare/health-plans/medicareadvtgspecratestats
- 2024 Rate Announcement: CMS.gov
- Medicare Advantage Payment Methodology: CMS Official Documentation

---

## 👤 Author

*Portfolio project demonstrating risk adjustment analytics expertise for healthcare data analyst positions*

**Technical Skills:** SQL Server, Python, Tableau, Healthcare Analytics, Risk Adjustment
**Domain Knowledge:** Medicare, HCC Coding, Value-Based Care, Population Health Management

---

## 🚀 Future Enhancements

- Connect to live CMS data feeds for real-time updates
- Add predictive modeling for diabetes risk in BH patients
- Implement provider-level scorecards
- Build automated monthly reporting
- Add geographic heat mapping with county-level detail
- Develop member-level intervention prioritization algorithm
