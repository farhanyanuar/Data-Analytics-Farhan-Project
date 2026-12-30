# Hr Analytics

Cuplikan 10 baris pertama (maksimal 8 kolom). Data lengkap ada di file CSV.

## [Attendance_RAW.csv](Attendance_RAW.csv)

4919 baris, 8 kolom

| S | Employee_ID | Month | Working_Days | Absent_Days | Late_Count | Overtime_Hours | Remote_Days |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A000001 | E0001 | 2025-01-01 | 22 | 1 | 4 | 4.2 | 5 |
| A000002 | E0001 | 2025-02-01 | 21 | 0 | 0 | 7.3 | 5 |
| A000003 | E0001 | 2025-03-01 | 23 | 0 | 1 | 5.1 | 6 |
| A000004 | E0001 | 2025-04-01 | 20 | 0 | 0 | 18.8 | 13 |
| A000005 | E0001 | 2025-05-01 | 22 | 0 | 0 | 2.8 | 3 |
| A000006 | E0001 | 2025-06-01 | 20 | 0 | 2 | 5.7 | 9 |
| A000007 | E0001 | 2025-07-01 | 23 | 0 | 2 | 0 | 7 |
| A000008 | E0001 | 2025-08-01 | 21 | 0 | 1 | 9.1 | 0 |
| A000009 | E0001 | 2025-09-01 | 21 | 0 | 3 | 10.9 | 13 |
| A000010 | E0001 | 2025-10-01 | 23 | 0 | 2 | 9.2 | 3 |

## [Employees_Clean.csv](Employees_Clean.csv)

420 baris, 13 kolom

| Employee_ID | Employee_Name | Gender | Age | Department | Job_Level | Location | Employment_Type |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E0001 | Employee 001 | Female | 34 | Sales | Manager | Bandung | Permanent |
| E0002 | Employee 002 | Female | 40 | Operations | Senior | Surabaya | Permanent |
| E0003 | Employee 003 | Male | 25 | Human Resources | Junior | Bandung | Permanent |
| E0004 | Employee 004 | Male | 22 | Technology | Mid | Bogor | Permanent |
| E0005 | Employee 005 | Male | 27 | Finance | Junior | Surabaya | Permanent |
| E0006 | Employee 006 | Male | 30 | Customer Support | Senior | Surabaya | Permanent |
| E0007 | Employee 007 | Female | 31 | Finance | Senior | Yogyakarta | Permanent |
| E0008 | Employee 008 | Female | 33 | Sales | Junior | Bandung | Permanent |
| E0009 | Employee 009 | Male | 29 | Human Resources | Mid | Bandung | Permanent |
| E0010 | Employee 010 | Female | 28 | Technology | Junior | Bogor | Permanent |

## [Employees_RAW.csv](Employees_RAW.csv)

423 baris, 13 kolom

| Employee_ID | Employee_Name | Gender | Age | Department | Job_Level | Location | Employment_Type |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E0001 | Employee 001 | Female | 34 | Sales | Manager | Bandung | Permanent |
| E0002 | Employee 002 | Female | 40 | Operations | Senior | Surabaya | Permanent |
| E0003 | Employee 003 | Male | 25 | Human Resources | Junior | Bandung | Permanent |
| E0004 | Employee 004 | Male | 22 | Technology | Mid | Bogor | Permanent |
| E0005 | Employee 005 | Male | 27 | Finance | Junior | Surabaya | Permanent |
| E0006 | Employee 006 | Male | 30 | Customer support | Senior | Surabaya | Permanent |
| E0007 | Employee 007 | Female | 31 | Finance | Senior | Yogyakarta | Permanent |
| E0008 | Employee 008 | Female | 33 | Sales | Junior | Bandung | Permanent |
| E0009 | Employee 009 | Male | 29 | Human Resources | Mid | Bandung | Permanent |
| E0010 | Employee 010 | Female | 28 | Technology | Junior | Bogor | Permanent |

## [Exits.csv](Exits.csv)

46 baris, 7 kolom

| Exit_ID | Employee_ID | Exit_Date | Exit_Type | Exit_Reason | Eligible_For_Rehire | Exit_Interview_Completed |
| --- | --- | --- | --- | --- | --- | --- |
| X0001 | E0001 | 2024-04-14 | Involuntary | Personal | No | Yes |
| X0002 | E0005 | 2025-08-21 | Involuntary | Career Growth | Yes | No |
| X0003 | E0007 | 2024-04-22 | Voluntary | Manager Relationship | No | No |
| X0004 | E0017 | 2025-10-19 | Involuntary | Workload | Yes | Yes |
| X0005 | E0033 | 2025-12-08 | End of Contract | Compensation | No | No |
| X0006 | E0066 | 2026-04-03 | Involuntary | Career Growth | No | Yes |
| X0007 | E0074 | 2025-04-18 | Voluntary | Workload | Yes | No |
| X0008 | E0084 | 2025-11-26 | Involuntary | Personal | No | Yes |
| X0009 | E0086 | 2024-03-05 | End of Contract | Career Growth | Yes | Yes |
| X0010 | E0101 | 2024-03-23 | Voluntary | Career Growth | Yes | Yes |

## [Performance.csv](Performance.csv)

1260 baris, 8 kolom

| Review_ID | Employee_ID | Review_Period | Performance_Score | Goal_Achievement_Pct | Potential_Rating | Promotion_Recommended | Reviewer_Confidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| P00001 | E0001 | 2024-H2 | 3.05 | 85.5 | Low | Yes | Medium |
| P00002 | E0001 | 2025-H1 | 3.27 | 85.8 | Medium | No | Medium |
| P00003 | E0001 | 2025-H2 | 3.35 | 68.8 | Medium | No | High |
| P00004 | E0002 | 2024-H2 | 3.27 | 75.9 | Medium | No | High |
| P00005 | E0002 | 2025-H1 | 3.23 | 84.4 | Medium | Yes | Low |
| P00006 | E0002 | 2025-H2 | 2.47 | 76.1 | Medium | No | Low |
| P00007 | E0003 | 2024-H2 | 3.12 | 86.4 | High | No | High |
| P00008 | E0003 | 2025-H1 | 3.01 | 95.1 | High | No | Medium |
| P00009 | E0003 | 2025-H2 | 3.84 | 83.3 | Medium | No | High |
| P00010 | E0004 | 2024-H2 | 3.38 | 94.8 | High | No | Medium |

## [Recruitment.csv](Recruitment.csv)

500 baris, 9 kolom

| Application_ID | Candidate_ID | Applied_Date | Department | Position_Level | Source | Current_Stage | Time_to_Hire_Days |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R00001 | C00001 | 2025-10-27 | Customer Support | Junior | Job Portal | Rejected |  |
| R00002 | C00002 | 2025-05-19 | Sales | Lead | Referral | Interview |  |
| R00003 | C00003 | 2025-11-26 | Sales | Lead | LinkedIn | Rejected |  |
| R00004 | C00004 | 2025-02-05 | Sales | Mid | LinkedIn | Offer |  |
| R00005 | C00005 | 2025-10-13 | Human Resources | Junior | LinkedIn | Hired | 45 |
| R00006 | C00006 | 2025-08-18 | Sales | Senior | Career Site | Hired | 53 |
| R00007 | C00007 | 2025-02-15 | Technology | Mid | Career Site | Applied |  |
| R00008 | C00008 | 2025-08-29 | Operations | Mid | LinkedIn | Assessment |  |
| R00009 | C00009 | 2025-09-09 | Finance | Mid | Career Site | Rejected |  |
| R00010 | C00010 | 2025-06-01 | Operations | Senior | LinkedIn | Hired | 23 |

## [Training_RAW.csv](Training_RAW.csv)

1043 baris, 9 kolom

| Training_Record_ID | Employee_ID | Course_ID | Course_Name | Training_Category | Training_Hours | Training_Date | Completion_Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T00001 | E0001 | TR006 | Risk & Compliance | Compliance | 5 | 2024-04-25 | Completed |
| T00002 | E0002 | TR001 | Advanced Excel | Technical | 8 | 2024-05-27 | Completed |
| T00003 | E0003 | TR001 | Advanced Excel | Technical | 8 | 2024-02-21 | Completed |
| T00004 | E0003 | TR006 | Risk & Compliance | Compliance | 5 | 2024-09-04 | Completed |
| T00005 | E0004 | TR003 | Leadership Essentials | Leadership | 10 | 2025-12-09 | Completed |
| T00006 | E0004 | TR002 | Power BI Fundamentals | Technical | 12 | 2024-08-19 | Completed |
| T00007 | E0004 | TR002 | Power BI Fundamentals | Technical | 12 | 2025-06-16 | Completed |
| T00008 | E0004 | TR002 | Power BI Fundamentals | Technical | 12 | 2025-09-10 | Completed |
| T00009 | E0005 | TR006 | Risk & Compliance | Compliance | 5 | 2025-03-01 | Failed |
| T00010 | E0005 | TR001 | Advanced Excel | Technical | 8 | 2024-03-21 | Completed |
