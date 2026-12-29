# Westminister Intelligence Suite

A Streamlit application for reviewing financial ledgers. It cleans an Excel or CSV export, tests it, reconciles it to a bank statement, checks VAT and withholding tax for Kenya, and produces a PDF report for partner sign-off.

## What it does

- **Dashboard:** cash-flow trends, concentration, timing and risk views, monthly variance and a three-month projection.
- **Pivot & explore:** pivot tables, an editable working grid and a column profile.
- **AI findings:** a decision brief, executive summary, integrity checks and recommendations, all generated from the ledger by rules written in the code.
- **Forensics:** Benford's Law first-digit test and near-duplicate payments.
- **Reconciliation:** matches ledger entries to bank movements, including timing differences, value differences, bundled settlements, instalments and duplicates.
- **Tax health check:** recomputes VAT and withholding tax line by line, checks KRA PIN format and document numbering, and estimates penalties and interest.
- **Quarantine:** lists unusual rows for review.
- **Sign-off & PDF:** captures a signature and issues the report with the SHA-256 fingerprint of the source file.

## Installation

You need Python 3.10 or newer.

```bash
git clone https://github.com/Abdull223/westminister_app.git
cd westminister_app
python -m venv .venv
```

Activate the environment:

```bash
# Windows
.venv\Scripts\activate

# macOS or Linux
source .venv/bin/activate
```

Install the requirements and start the app:

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

The app opens at http://localhost:8501.

## Using the app

1. Upload a ledger in the sidebar. For a workbook with several sheets, choose the one to audit.
2. Set the cleaning options and select **Apply cleaning** if you want to change the defaults.
3. Upload a bank statement if you want a reconciliation.
4. Work through the pages. Open Reconciliation and Tax health check before signing off so that their results are included in the report.
5. On Sign-off & PDF, enter the client and signatory details, sign, and generate the report.

To try it without your own files, use the sample buttons in the sidebar. The Kenya ledger pairs with the sample bank statement, and the VAT & WHT ledger is for the tax health check.

## Input files

CSV and XLSX files are accepted, up to 500 MB. Columns are detected from their names, so clear headings give the best results.

| File | Useful columns |
|---|---|
| Ledger | Date, invoice or reference number, customer or supplier, amount |
| Tax testing | Also net, VAT, gross, withholding, tax code and KRA PIN |
| Bank statement | Date, description, reference, and either one signed amount or separate deposit and withdrawal columns |

The tax and reconciliation pages let you correct the column choices.

## Data cleaning

By default the app fills missing values, removes exact duplicates, trims spaces and splits merged columns. It also converts formatted numbers and drops repeated columns. Capping of extreme values is off by default. Changes are listed in a register so they can be traced to the original rows.

The tax health check runs on the file as uploaded, not on the cleaned copy.

## When a report is qualified

The report is issued as qualified if any of these apply:

- data quality is below 90%
- an integrity check fails
- the bank reconciliation does not balance
- estimated tax exposure is 1% or more of the value tested

## Project layout

```text
streamlit_app.py    Entry point, sidebar and navigation
app_pages/          One file for each page
core/               Cleaning, analysis, reconciliation, tax and PDF code
assets/             Logo files
tests/              Page and report checks
legacy/             Earlier versions, not used by the app
.streamlit/         Theme and server settings
```

## Tests

```bash
python tests/test_pages.py
```

## Limitations

- This tool supports professional judgement and does not replace it. It is not legal or tax advice.
- Tax rates are editable defaults. Confirm them against the law in force for the period under review.
- KRA PINs are checked for format only, not against the KRA register.
- The signature in the PDF is a drawn image, not a certified digital signature.
- There is no user login. Add access control before hosting the app with client data.

## Author

Abdullahi Abdi Hassan ([@Abdull223](https://github.com/Abdull223))
