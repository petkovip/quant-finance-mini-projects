# Global HML Factor Recreation from Scratch

Recreating the **Fama-French HML (Value) factor** from raw WRDS data for three countries: **United States, Japan, and Denmark**.

## 📌 Project Overview

This project constructs the HML factor entirely from scratch using CRSP and Compustat data, following the methodology outlined by **Fama & French (1993)** and **Jensen, Kelly & Pedersen (JKP)**. The constructed factors are validated against published JKP factor returns.

Key components:
* Book Equity calculation following FF/JKP hierarchy
* Book-to-Market ratio construction with proper timing (June portfolio formation)
* Double-sorted portfolios (Size × B/M) with capped value-weighting
* HML factor as the average return of high B/M portfolios minus low B/M portfolios

## 🛠️ Tech Stack

* **Language:** Python (and some SQL)
* **Data:** WRDS (CRSP, Compustat North America, Compustat Global)
* **Analysis:** pandas, NumPy, SQLAlchemy
* **Visualization:** Matplotlib

## 📂 Repository Structure

* `HML-Code.ipynb` - Main notebook with data acquisition, processing, and factor construction
* `Data Processing and Results Report.pdf` - Detailed methodology and validation results
* `data/` - Data folder
    * `[usa/jpn/dnk]_[be_me]_[monthly]_[vw_cap].csv` - JKP benchmark factors for validation
    * `processed/` - folder for the generated intermediate and final factor data
    * `raw/` - folder for the raw accounting data from WRDS
* `readings/` - Reference documentation (JKP methodology, Compustat docs, FF 1993)

## 🚀 How to Run

1. **Requirements:**
   * WRDS credentials (for CRSP and Compustat data)

2. Install dependencies:
   ```bash
   pip install pandas numpy wrds sqlalchemy keyring matplotlib
   ```

3. Update WRDS credentials in the notebook and run all cells.

> **Note:** JKP benchmark factors are included for validation. All other data is fetched from WRDS and requires a valid subscription.

## 📊 Key Findings

* Successfully recreated HML factors for all three countries
* Strong correlation with published JKP factors, validating the implementation
* Minor differences attributable to outlier handling and sample period variations

See the PDF report for full methodology, breakpoint statistics, and correlation analysis.
