# CIS-PDF-to-Excel
Python Script – PDF to Excel Converter for CIS Security Assessment

This Python script is designed to automate the conversion of CIS Benchmark PDF documents into structured Excel files for security assessment and compliance tracking. The script parses CIS Benchmark PDFs, extracts security controls, recommendations, descriptions, and assessment criteria, and organizes them into a well-formatted Excel spreadsheet.

The generated Excel file enables easier review, filtering, and tracking of compliance status (e.g., Pass/Fail/Not Applicable), comments, and evidence for each CIS control. This approach streamlines security audits, reduces manual effort, and improves accuracy when performing system hardening and configuration assessments aligned with CIS Benchmarks.

The script is particularly useful for security teams and auditors who need a reusable, scalable solution for transforming unstructured CIS documentation into actionable assessment checklists suitable for reporting and ongoing compliance management.

Convert CIS PDF benchmarks to Excel and Json formats. Useful for reviewing newer benchmarks when .audit files are not released by Nessus yet.
Description

Reads CIS pdf benchmark and captures the following info

    CIS item title
    Description
    Audit (commands used to check compliance)
    Recommendations (comply values)

Exports it into json formats for other use if desired and finally converts into excel file
Installation

    install java
    pip install tika
    pip install pandas
    pip install openpyxl
    get the 'cis_to_excel.py' file

Usage

Place CIS benchmark in same running directory, eg. CIS_Red_Hat_Enterprise_Linux_8_Benchmark_v2.0.0.pdf

python cis_to_excel.py CIS_Red_Hat_Enterprise_Linux_8_Benchmark_v2.0.0.pdf output

    'input' will be CIS benchmark pdf in same directory
    'output' will be used to generate 'output.xlsx' and 'output.json'. It is not necessary to provide the extension

The following files will be created

    output.json
    output.xlsx
