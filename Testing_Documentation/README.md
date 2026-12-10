# AutoCura – Software Testing Documentation

This folder contains my manual software testing assignment for **AutoCura – An Autonomous Recovery Engine for Cloud Infrastructure**.

> **Status:** All 44 test cases were executed on 10/12/2026. Result: 41 passed, 3 failed (93.2% pass). 3 bugs were logged and 21 screenshots were saved in the `Screenshots/` folder.

## Folder structure

```
Testing_Documentation/
│
├── Test_Cases/
│   └── AutoCura_Test_Cases.xlsx
├── Test_Scenarios/
│   └── AutoCura_Test_Scenarios.xlsx
├── Bug_Reports/
│   └── AutoCura_Bug_Report.xlsx
├── Test_Execution/
│   └── AutoCura_Test_Execution_Report.xlsx
├── Final_Report/
│   └── AutoCura_Software_Testing_Report.docx
├── Screenshots/
│   └── AutoCura_Screenshot_Checklist.xlsx
└── README.md
```

## What each file is for

| File | Purpose |
|------|---------|
| `AutoCura_Test_Cases.xlsx` | 44 manual test cases, one sheet per module (Login, Monitoring, Alert, Prediction, Decision and Recovery, Simulation, Dashboard). Has steps, test data, expected result, actual result and status (Pass/Fail). |
| `AutoCura_Test_Scenarios.xlsx` | 19 short test scenarios (what to test), with a note explaining scenario vs test case. |
| `AutoCura_Bug_Report.xlsx` | The 3 bugs found during testing. The *Sample Bugs* sheet only shows example bugs – those are **not** real bugs. |
| `AutoCura_Test_Execution_Report.xlsx` | Counts pass/fail/not executed using formulas, with a module-wise table and a pie chart. If you re-test, change the status in the *Test Case Status* sheet and the numbers update. |
| `AutoCura_Software_Testing_Report.docx` | The final Word report (14 sections) with results, bugs and screenshots. |
| `Screenshots/` | The 21 real screenshots (SS01 … SS21) and `AutoCura_Screenshot_Checklist.xlsx`. |

## Test environment

Executed on a Linux test machine with a Chromium browser, SQLite database and the ML model trained from the project's synthetic dataset. Docker was not available, so recovery actions ran in simulated mode. Swagger screenshots use a local copy of Swagger UI because the normal `/docs` page could not load its files on the test machine.

