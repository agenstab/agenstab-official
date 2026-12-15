# Reproduce the inventory comparison

The two input files use fictional property listings. Prices are whole US dollars (USD). Record numbers start at 1 for the header.

| File | Purpose |
| --- | --- |
| [approved.csv](approved.csv) | Four records from the approved inventory |
| [current.csv](current.csv) | Five records from the current export |
| [expected-findings.csv](expected-findings.csv) | The four differences you should see |

## Run the check

1. Open each input file on GitHub and use **Download raw file**. Keep the files in CSV format.
2. Open the [comparison tool](https://agenstab.com/compare). Choose **approved.csv** for **Approved inventory** and **current.csv** for **Current listings**.
3. Select **Compare files**. Expect one matching ID and four IDs to review.
4. Download the findings. Compare the records with [expected-findings.csv](expected-findings.csv).

| ID | What to check |
| --- | --- |
| A101 | Price changed from USD 320,000 to USD 335,000. |
| B207 | Missing from the current file. Check the export scope before assuming the listing was removed. |
| C304 | Current records 4 and 5 disagree on status. The tool flags the duplicate without choosing a winner. |
| D408 | The record moved but its values stayed the same. It is absent from the findings. |
| E509 | Appears only in the current file. |

## Test a correction

In a copy of **current.csv**, replace **335000** with **320000** for A101. Compare this copy with the original **approved.csv**. A101 should disappear from the report, leaving two matching IDs and three IDs to review.

The tool matches exact text, including number formatting and case. It does not convert currencies. Use the same currency and headers in both files. Only compare records you have permission to use.

[Return to the guide](../README.md)
