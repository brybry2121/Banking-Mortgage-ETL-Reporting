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
![SSIS Data Flow](images/ssis-flow.png)

## Author
Birhanu Bizuwork

- Email: biretes@gmail.com
- LinkedIn: https://www.linkedin.com/in/birhanubizuwork

## License
MIT License
