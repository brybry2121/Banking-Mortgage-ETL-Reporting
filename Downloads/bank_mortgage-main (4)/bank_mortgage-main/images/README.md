## Screenshots

### Step 13 - Source Tables with Sample Data

Verification of the normalized OLTP source tables (`Borrower_Details`, `Financial_Details`, `Loan_Details`, and `Property_Details`) populated with sample mortgage records in SQL Server.
![Source Tables with Sample Data](images/banking-step013.png)

### Step 35 - Complete OLTP SSIS Data Flow

End-to-end OLTP data flow showing source extraction, sorting, Merge Join consolidation across the four OLTP tables, and loading into staging.
![Complete OLTP SSIS Data Flow](images/banking-step035.png)

### Step 43 - Excel Load Completed

Execution of the Excel source pipeline (`Excel Source → Data Conversion → OLE DB Destination`) loading the 37 Excel mortgage application records into staging.
![Excel Load Completed](images/banking-step043.png)

### Step 50 - XML Load Completed

Processing of the Zillow XML source (`SAMPLEXML.xml`) into staging (`1` record).
![XML Load Completed](images/banking-step050.png)

### Step 51 - All Three Staging Loads (OLTP + Excel + XML)

Confirmation that all three staging inputs—OLTP (`7` rows), Excel (`37` rows), and XML (`1` row)—have completed staging loads.
![All Three Staging Loads](images/banking-step051.png)

### Step 016 - Successful Staging Execution

Successful staging task execution in SSIS with green completion indicators across the staging flow.
![Successful Staging Execution](images/banking-step016.png)

### Step 110 - UNION ALL (7 + 37 + 1 = 45 rows)

Consolidation of all three sources (`7` OLTP + `37` Excel + `1` XML = `45` total rows) into a unified stream via `UNION ALL`.
![UNION ALL Consolidation](images/banking-step110.png)

### Step 113 - Deduplication Sort Transformation

`Sort` transformation configured on `Loan_ID` and `Borrower_SSN` with duplicate removal enabled to keep unique business key records.
![Deduplication Sort Transformation](images/banking-step113.png)

### Step 114 - Derived Column Data Cleansing

`Derived Column` transformation standardizing strings, trimming whitespace, and cleaning phone numbers, ZIP codes, and identifiers.
![Derived Column Data Cleansing](images/banking-step114.png)

### Step 061 - Conditional Split & Validation Flow

`Conditional Split` transformation evaluating the six data quality rules (`Required` fields, `Home_Phone`, `Cell_Phone`, `AgentPhone`, `Zip`, and `Borrower_SSN`) and routing valid vs. invalid rows.
![Conditional Split & Validation Flow](images/banking-step061.png)

### Step 056 - Invalid Data Output Folders

Rejected records routed out to dedicated error CSV files under `/output/errors/` (`Bad_data.csv`, `Invalid_ZIP.csv`, `Invalid_SSN.csv`, `Invalid_cellPhone.csv`, `Invalid_HomePhone.csv`, and `Invalid_AgentPhone.csv`).
![Invalid Data Output Folders](images/banking-step056.png)

### Step 066 - Final ETL Execution (44 Clean, 1 Error)

Final ETL run summary showing `44` clean records (`97.8%`) loaded for warehouse processing and `1` invalid record routed to error handling.
![Final ETL Execution](images/banking-step066.png)

### Step 119 - Full Production Control Flow (Script Task + Email + ETL)

Full Control Flow orchestration combining pre-run/script tasks, staging/consolidation/validation/warehouse execution, and email notification handling.
![Full Production Control Flow](images/banking-step119.png)

### Step 125 - Complete Star Schema

Dimensional warehouse layout in `Mortgage_OLAP` showing `Fact_Mortgage_Applications` (plus `Fact_Error_Log`) connected to `Dim_Date`, `Dim_Borrower`, `Dim_Loan`, `Dim_Property`, `Dim_Source`, and `Dim_Status`.
![Complete Star Schema](images/banking-step125.png)

### Step 151 - Final Interactive SSRS Report

Interactive SSRS report displaying mortgage analytics with filters and risk indicators.
![Final Interactive SSRS Report](images/banking-step151.png)

### Nice-to-Have Additions

#### Step 003 - Database Creation

Creation of the `Mortgage` database in SQL Server via SSMS.
![Database Creation](images/banking-step003.png)

#### Step 36 - Stage_OLTP_Data_Load Results

SQL query result set verifying the rows stored in `[dbo].[Stage-OLTP_Data_Load]`.
![Stage_OLTP_Data_Load Results](images/banking-step036.png)

#### Step 065 - Loading Clean Data to OLAP

Loading the `44` validated records into the warehouse/OLAP target (`Final_OLAP_Master` / `Mortgage_OLAP`).
![Loading Clean Data to OLAP](images/banking-step065.png)

#### Step 120 - Dim_Borrower

Preview or schema/data view of the `Dim_Borrower` dimension table.
![Dim_Borrower](images/banking-step120.png)

#### Step 124 - Fact_Mortgage_Applications

Preview or structure view of `Fact_Mortgage_Applications` holding measures and dimension foreign keys.
![Fact_Mortgage_Applications](images/banking-step124.png)

#### Step 141 - Loans by Age Group SSRS Chart

SSRS chart breaking down mortgage loan distribution by borrower age group.
![Loans by Age Group SSRS Chart](images/banking-step141.png)
