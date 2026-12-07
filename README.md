# Banking Mortgage ETL

An end-to-end ETL and data warehouse project for RMG Loan Management that consolidates mortgage loan applications sourced from Uniform Residential Loan Application (Form 1003 / URLA) data across SQL Server OLTP, Excel, and XML sources into a star schema data warehouse (`Mortgage_OLAP`) using SSIS, SSRS, and Power BI.

> **Result:** 44 of 45 records (97.8%) passed validation; 1 was routed to the error log.

> **Sample Data & Privacy Note:** All borrower records—including SSNs, names, addresses, and contact details—in this repository are synthetic/sample test data created for ETL development and validation. No real borrower information is included.

## Overview
Mortgage loan applications (Uniform Residential Loan Application, Form 1003) arrive across multiple intake channels and file formats. This project processes a 45-row sample dataset drawn from SQL Server OLTP, Excel, and XML sources, cleansing and validating records before loading `Mortgage_OLAP` to streamline loan officer workflows, isolate validation errors, and support operational and compliance reporting.

## Architecture
SQL Server OLTP + Excel + XML -> SSIS Pipelines -> Staging (45 rows) -> Validation & Routing (44 clean / 1 error) -> Mortgage_OLAP Star Schema -> SSRS & Power BI

![Architecture](images/architecture.png)

## Tech Stack
- SQL Server & T-SQL
- SSIS (SQL Server Integration Services)
- Visual Studio (SSDT)
- SSRS & Power BI
- Excel, XML (`SAMPLEXML.xml`), and CSV error outputs

## Data Model (`Mortgage_OLAP`)
- **Fact table:** `Fact_Mortgage_Applications` (plus `Fact_Error_Log` for validation error tracking)
- **Dimensions:** `Dim_Date`, `Dim_Borrower`, `Dim_Loan`, `Dim_Property`, `Dim_Source`, `Dim_Status`

![Star Schema](images/star-schema.png)

## ETL Steps & Validation Rules
1. Truncate staging tables (`TRUNCATE_THE_STAGING`) and extract data from SQL Server OLTP (`Stage-OLTP_Data_Load`, 7 rows), Excel (`mortgage-staging`, 37 rows), and XML (`Stage_XML_Data_Load`, 1 row).
2. Consolidate all 45 rows via `UNION ALL` and deduplicate on `Loan_ID` and `Borrower_SSN` using a `Sort` transformation.
3. Clean and standardize fields (trims, phone/SSN/ZIP formatting, SQL data types) and apply 6 validation rules via `Conditional Split`—routing 44 clean rows (97.8%) to `Final_OLAP_Master` and writing invalid rows to `/output/errors/` CSV files.
4. Load dimensions and `Fact_Mortgage_Applications` via lookups/upserts, record errors in `Fact_Error_Log`, and surface insights in SSRS and Power BI.

### Validation Rules & Error Routing (`/output/errors/`)

| Rule | Column(s) | Validation Condition | Error Output |
| :--- | :--- | :--- | :--- |
| 1. Required fields | `FirstName`, `LastName`, `Email`, `Cell_Phone`, `Zip`, `Borrower_SSN` | Must not be `NULL` | `/output/errors/Bad_data.csv` |
| 2. Home phone | `Home_Phone` | Exactly 10 digits (when provided) | `/output/errors/Invalid_HomePhone.csv` |
| 3. Cell phone | `Cell_Phone` | Exactly 10 digits | `/output/errors/Invalid_cellPhone.csv` |
| 4. Agent phone | `AgentPhone` | Exactly 10 digits (when provided) | `/output/errors/Invalid_AgentPhone.csv` |
| 5. ZIP code | `Zip` | Exactly 5 digits | `/output/errors/Invalid_ZIP.csv` |
| 6. SSN | `Borrower_SSN` | Exactly 9 digits (after stripping dashes) | `/output/errors/Invalid_SSN.csv` |

## Repository Contents
- `/sql` — Database creation scripts, staging tables, and `Mortgage_OLAP` star schema / error log DDL scripts.
- `*.dtsx` — SSIS packages (`Load_Stage_OLTP_Data.dtsx` and downstream staging/validation/warehouse packages).
- `SAMPLEXML.xml` and Excel source file — Sample Zillow XML and loan officer spreadsheet inputs.
- `/output/errors/` — Destination folder for rejected validation CSV files (`Bad_data.csv`, `Invalid_ZIP.csv`, `Invalid_SSN.csv`, `Invalid_cellPhone.csv`, `Invalid_HomePhone.csv`, `Invalid_AgentPhone.csv`).
- `/images` — Screenshots and diagrams (`images/architecture.png`, `images/star-schema.png`, `images/ssis-flow.png`).

## How to Run
1. Create the `Mortgage` and `Mortgage_OLAP` databases and tables with the scripts in the `/sql` folder.
2. Place `SAMPLEXML.xml` and the Excel source file in your configured source paths, and ensure `/output/errors/` exists.
3. Open the solution in Visual Studio (SSDT) and update the OLE DB, Excel, and XML connection strings/paths to match your server and local folders.
4. Run the SSIS packages in this order:
  - Package 1: `Load_Stage_OLTP_Data.dtsx` (OLTP staging load)
  - Package 2: Excel & XML staging loads (`Stage_Load_Excel_Source` and `Stage_Load_XML_Data`)
  - Package 3: Consolidation, de-duplication, 6-rule validation (`Final_OLAP_Master`), error CSV output to `/output/errors/`, and `Mortgage_OLAP` warehouse load

## Screenshots

> **Note for Recruiters and Hiring Managers:** This README includes a curated selection of screenshots highlighting the most important stages of the project. The complete implementation was documented across 156 screenshots and 113+ development steps, covering SQL Server database design, SSIS ETL development, multi-source data integration, business-rule validation, error handling, data warehouse modeling, SSRS reporting, and production automation. The screenshots below provide a concise end-to-end view of the solution while showcasing the key technical deliverables and business outcomes achieved throughout the project. For the full project walkthrough and live demo, see my project post on [LinkedIn](https://www.linkedin.com/in/birhanubizuwork) and my live project link on Vercel (`https://your-vercel-project-link.vercel.app`).

✅ Integrated mortgage applications from 3 independent source systems

✅ Consolidated 45 records into a unified mortgage data model

✅ Achieved 97.8% data quality through automated validation

✅ Implemented duplicate prevention using business keys

✅ Built a dimensional data warehouse using Star Schema design

✅ Delivered SSRS reports and analytics dashboards

✅ Automated ETL orchestration and error notification workflow

### Step 13 - Source Tables with Sample Data
Verification of the normalized OLTP source tables (`Borrower_Details`, `Financial_Details`, `Loan_Details`, and `Property_Details`) populated with sample mortgage records in SQL Server.
![Source Tables with Sample Data](Downloads/bank_mortgage-main%20(4)/bank_mortgage-main/images/banking-step013.png)

### Step 35 - Complete OLTP SSIS Data Flow
End-to-end OLTP data flow showing source extraction, sorting, Merge Join consolidation across the four OLTP tables, and loading into staging.
![Complete OLTP SSIS Data Flow](Downloads/bank_mortgage-main%20(4)/bank_mortgage-main/images/banking-step035.png)

### Step 43 - Excel Load Completed
Execution of the Excel source pipeline (`Excel Source -> Data Conversion -> OLE DB Destination`) loading the 37 Excel mortgage application records into staging.
![Excel Load Completed](Downloads/bank_mortgage-main%20(4)/bank_mortgage-main/images/banking-step043.png)

### Step 50 - XML Load Completed
Processing of the Zillow XML source (`SAMPLEXML.xml`) into staging (`1` record).
![XML Load Completed](Downloads/bank_mortgage-main%20(4)/bank_mortgage-main/images/banking-step050.png)

### Step 51 - All Three Staging Loads (OLTP + Excel + XML)
Confirmation that all three staging inputs—OLTP (`7` rows), Excel (`37` rows), and XML (`1` row)—have completed staging loads.
![All Three Staging Loads](Downloads/bank_mortgage-main%20(4)/bank_mortgage-main/images/banking-step051.png)

### Step 016 - Successful Staging Execution
Successful staging task execution in SSIS with green completion indicators across the staging flow.
![Successful Staging Execution](Downloads/bank_mortgage-main%20(4)/bank_mortgage-main/images/banking-step016.png)

### Step 110 - UNION ALL (7 + 37 + 1 = 45 rows)
Consolidation of all three sources (`7` OLTP + `37` Excel + `1` XML = `45` total rows) into a unified stream via `UNION ALL`.
![UNION ALL Consolidation](Downloads/bank_mortgage-main%20(4)/bank_mortgage-main/images/banking-step110.png)

### Step 113 - Deduplication Sort Transformation
`Sort` transformation configured on `Loan_ID` and `Borrower_SSN` with duplicate removal enabled to keep unique business key records.
![Deduplication Sort Transformation](Downloads/bank_mortgage-main%20(4)/bank_mortgage-main/images/banking-step113.png)

### Step 114 - Derived Column Data Cleansing
`Derived Column` transformation standardizing strings, trimming whitespace, and cleaning phone numbers, ZIP codes, and identifiers.
![Derived Column Data Cleansing](Downloads/bank_mortgage-main%20(4)/bank_mortgage-main/images/banking-step114.png)

### Step 061 - Conditional Split & Validation Flow
`Conditional Split` transformation evaluating the six data quality rules (`Required` fields, `Home_Phone`, `Cell_Phone`, `AgentPhone`, `Zip`, and `Borrower_SSN`) and routing valid vs. invalid rows.
![Conditional Split & Validation Flow](Downloads/bank_mortgage-main%20(4)/bank_mortgage-main/images/banking-step061.png)

### Step 056 - Invalid Data Output Folders
Rejected records routed out to dedicated error CSV files under `/output/errors/` (`Bad_data.csv`, `Invalid_ZIP.csv`, `Invalid_SSN.csv`, `Invalid_cellPhone.csv`, `Invalid_HomePhone.csv`, and `Invalid_AgentPhone.csv`).
![Invalid Data Output Folders](Downloads/bank_mortgage-main%20(4)/bank_mortgage-main/images/banking-step056.png)

### Step 066 - Final ETL Execution (44 Clean, 1 Error)
Final ETL run summary showing `44` clean records (`97.8%`) loaded for warehouse processing and `1` invalid record routed to error handling.
![Final ETL Execution](Downloads/bank_mortgage-main%20(4)/bank_mortgage-main/images/banking-step066.png)

### Step 119 - Full Production Control Flow (Script Task + Email + ETL)
Full Control Flow orchestration combining pre-run/script tasks, staging/consolidation/validation/warehouse execution, and email notification handling.
![Full Production Control Flow](Downloads/bank_mortgage-main%20(4)/bank_mortgage-main/images/banking-step119.png)

### Step 125 - Complete Star Schema
Dimensional warehouse layout in `Mortgage_OLAP` showing `Fact_Mortgage_Applications` (plus `Fact_Error_Log`) connected to `Dim_Date`, `Dim_Borrower`, `Dim_Loan`, `Dim_Property`, `Dim_Source`, and `Dim_Status`.
![Complete Star Schema](Downloads/bank_mortgage-main%20(4)/bank_mortgage-main/images/banking-step125.png)

### Step 151 - Final Interactive SSRS Report
Interactive SSRS report displaying mortgage analytics with filters and risk indicators.
![Final Interactive SSRS Report](Downloads/bank_mortgage-main%20(4)/bank_mortgage-main/images/banking-step151.png)

## Additional Data Warehouse & Reporting Screenshots

#### Step 003 - Database Creation
Creation of the `Mortgage` database in SQL Server via SSMS.
![Database Creation](Downloads/bank_mortgage-main%20(4)/bank_mortgage-main/images/banking-step003.png)

#### Step 36 - Stage_OLTP_Data_Load Results
SQL query result set verifying the rows stored in `[dbo].[Stage-OLTP_Data_Load]`.
![Stage_OLTP_Data_Load Results](Downloads/bank_mortgage-main%20(4)/bank_mortgage-main/images/banking-step036.png)

#### Step 065 - Loading Clean Data to OLAP
Loading the `44` validated records into the warehouse/OLAP target (`Final_OLAP_Master` / `Mortgage_OLAP`).
![Loading Clean Data to OLAP](Downloads/bank_mortgage-main%20(4)/bank_mortgage-main/images/banking-step065.png)

#### Step 120 - Dim_Borrower
Preview or schema/data view of the `Dim_Borrower` dimension table.
![Dim_Borrower](Downloads/bank_mortgage-main%20(4)/bank_mortgage-main/images/banking-step120.png)

#### Step 124 - Fact_Mortgage_Applications
Preview or structure view of `Fact_Mortgage_Applications` holding measures and dimension foreign keys.
![Fact_Mortgage_Applications](Downloads/bank_mortgage-main%20(4)/bank_mortgage-main/images/banking-step124.png)

#### Step 141 - Loans by Age Group SSRS Chart
SSRS chart breaking down mortgage loan distribution by borrower age group.
![Loans by Age Group SSRS Chart](Downloads/bank_mortgage-main%20(4)/bank_mortgage-main/images/banking-step141.png)

## Author
Birhanu Bizuwork

- Email: biretes@gmail.com
- LinkedIn: https://www.linkedin.com/in/birhanubizuwork

## License
MIT License
