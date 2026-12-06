# Olist End-to-End Analytics Project

**Student:** Hafiz Muhammad Abdullah Ajaz  
**Enrollment:** 03-134241-014  
**Course:** Introduction to Data Science — Assignments 3 & 4  
**Specialization:** Track 4 — Data Science (Math and Statistics)

## Business question
How are late deliveries associated with customer review scores?

## Architecture
Nine Olist CSVs → Fabric pipeline and seller notebook → Bronze → Silver quality checks → Gold star schema → Direct Lake semantic model → three-page Power BI dashboard. EDA and specialization run in Fabric PySpark notebooks.

## Reproduce
1. Obtain the nine source CSVs from https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce and upload to the Lakehouse Files area.
2. Run Olist_Bronze_Ingestion (including Bronze_Sellers_Ingestion), then Olist_Silver_Data_Cleaning and Olist_Gold_Star_Schema.
3. Open the semantic model and verify relationships and measures. Run Olist_EDA_Statistical_Analysis and Olist_Data_Science_Specialization.
4. Open the report in Fabric or the live-connected PBIX with appropriate permissions.
5. Run the memory and best practice analyzer notebooks; review the exported performance JSON.

## Results
- 95,824 delivered reviewed orders; mean reviews 2.2718 late, 4.2906 on-time.
- Cohen's d −1.7096; p < 0.001; Bayesian satisfaction difference 55.89 pp.
- Kaplan–Meier median 10.36 days; matched ATT −1.9954 (6,381 pairs).
- BPA warnings 60 → 53; memory 74.13 MB → 74.13 MB.

## Repository layout
- `01_Fabric_Project/`: workspace link and available project export
- `02_Python_Notebooks/`: notebook exports and requirements
- `03_Power_BI/`: PBIX live connection and analyzer JSON
- `04_Screenshots/`: original evidence and handwritten derivation
- `05_Documentation/`: report, memo, appendix, AI log
- `06_Presentation/`: executive deck
- `07_GitHub/`: repository link and README

## Limitations
RLS role configured; SSO prevented runtime role test. Fabric-native BPA and memory analyzer used; external tool evidence not supplied. No model size reduction. The matching result is observational and depends on measured covariates and overlap. The package list is unpinned until actual environment versions are captured. Confirm late data drop, external-tool requirements, and instructor access. Do not publish credentials or private workspace links publicly.

## AI disclosure
ChatGPT provided implementation guidance and documentation drafts; student ran Fabric and captured evidence.
