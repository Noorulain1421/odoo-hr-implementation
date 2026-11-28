# Odoo HR Implementation Project

> End-to-end Odoo HR setup for a fictional B2B IT & software services company: employee management, time off, attendance, recruitment and expenses, built in an Odoo 19 sandbox database.

![Platform](https://img.shields.io/badge/Platform-Odoo%2019-714B67)
![Module](https://img.shields.io/badge/Modules-Employees%20%7C%20Time%20Off%20%7C%20Attendances%20%7C%20Recruitment-017E84)
![Type](https://img.shields.io/badge/Type-Portfolio%20Project-blue)
![Duration](https://img.shields.io/badge/Duration-2%20weeks-lightgrey)

**📄 [Read the full project report (PDF)](docs/Odoo_HR_Implementation_Project.pdf)** · [Editable Word version](docs/Odoo_HR_Implementation_Project.docx)

---

## Overview

This project demonstrates the complete functional-consultant workflow for implementing **Odoo HR** at **AL-NOOR Pvt. Ltd.**, a fictional mid-sized IT services company with 25 employees. Employee files, leave requests, paper attendance and email-based hiring were replaced by one HR database with clear roles, approvals and live reports.

| Item | Details |
|---|---|
| **Project type** | Portfolio / practice project (demo data, sandbox database) |
| **Client (fictional)** | AL-NOOR Pvt. Ltd. – B2B IT & Software Services (same client as my Odoo CRM and Accounting projects) |
| **Platform** | Odoo 19 (online trial database) |
| **Modules used** | Employees, Time Off, Attendances, Recruitment, Expenses |
| **Implemented by** | Noor Ul Ain – Odoo Functional Consultant |
| **Duration** | 2 weeks, December 2026 |

> **Disclaimer:** AL-NOOR Pvt. Ltd. is a fictional client. All employees, salaries, leave balances and applicants are invented demo data in a sandbox (trial) Odoo database. They do not describe any real person, employee or HR record.

---

## Project at a Glance

| 25 | 7 | 5 | 12 |
|:---:|:---:|:---:|:---:|
| Employee records | Departments | Time off types | Applicants tracked |

## The Problem

- Employee details in Excel files and paper folders with no single source of truth
- Leave requests arriving by WhatsApp and email, with nobody seeing the current balance
- Attendance marked in a paper register that is hard to total at month-end
- CVs collected in email inboxes and hiring status not tracked
- No standard onboarding checklist for new joiners
- No quick view of headcount, leave or hiring progress for management

## What Was Implemented

- **Company structure:** departments with managers, job positions, organization chart and a 40-hour standard working schedule
- **Employee management:** 25 employee records loaded from a CSV template, skills and resume data, onboarding activity plan
- **Time off:** 5 leave types with allocations and accrual plan, public holidays, manager approval and refusal workflow, team overview calendar
- **Attendance:** digital check in and check out with a PIN-based kiosk
- **Recruitment:** job positions, applicant pipeline with stages, job email alias, one-click applicant-to-employee conversion
- **Expenses:** expense categories with policies, approval by the manager
- **Users & access rights:** HR Manager, HR Officer, Department Manager and Employee roles
- **Reporting:** employee, time off, attendance, recruitment and expense analysis
- **Quality:** 9 UAT test cases, training plan and go-live checklist

### Access roles

| Role | Odoo access level | Permissions |
|---|---|---|
| HR Manager | Administrator in Employees, Time Off, Attendances and Recruitment | Full access including configuration and reports |
| HR Officer | Officer in Employees, Time Off and Recruitment | Manage employees, leave and applicants, no configuration |
| Department Manager | Normal employee access, set as manager on team members | Approve and refuse the leave of their team |
| Employee | Normal employee access | View own profile, request leave, check in and out |

### Recruitment pipeline

| Stage | Meaning |
|---|---|
| New | Application received, for example from the job email alias or website |
| Initial Qualification | HR reviews the CV and calls the applicant |
| First Interview | Interview with the department manager |
| Second Interview | Technical or final interview |
| Contract Proposal | Offer sent to the applicant |
| Contract Signed | Applicant accepted and is ready to become an employee |

---

## Screenshots

<table>
  <tr>
    <td align="center"><img src="screenshots/03-department-structure.png" alt="Department structure"><br><sub><b>Department structure</b></sub></td>
    <td align="center"><img src="screenshots/12-organization-chart.png" alt="Organization chart"><br><sub><b>Organization chart</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/15-time-off-allocations.png" alt="Time off allocations"><br><sub><b>Time off allocations</b></sub></td>
    <td align="center"><img src="screenshots/17-manager-approval.png" alt="Manager approval"><br><sub><b>Manager approval</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/21-applicant-pipeline.png" alt="Applicant pipeline"><br><sub><b>Applicant pipeline</b></sub></td>
    <td align="center"><img src="screenshots/22-applicant-to-employee.png" alt="Applicant converted to employee"><br><sub><b>Applicant converted to employee</b></sub></td>
  </tr>
</table>

All 29 screenshots are in the [`screenshots/`](screenshots) folder and are explained in the [full report](docs/Odoo_HR_Implementation_Project.pdf).

---

## Methodology

| Phase | Activities | Deliverable |
|---|---|---|
| 1. Discovery | Stakeholder interviews, HR process mapping, pain-point analysis | Requirements document |
| 2. Analysis | Fit-gap analysis, leave policy review, module selection | Fit-gap matrix |
| 3. Configuration | Departments, jobs, users, allocations and attendance settings | Configured HR database |
| 4. Data load | Prepare and import demo employees, allocations and applicants | Import templates (CSV) |
| 5. Testing | Unit tests and user acceptance testing (UAT) | Test case report |
| 6. Training & go-live | User guide, training sessions, go-live checklist | User manual, go-live plan |

## Demo Data

| Data type | Quantity | Method |
|---|---|---|
| Departments | 7 | Created manually |
| Job positions | 8 | Created manually |
| Employees | 25 | CSV import |
| Time off types | 5 | Created manually |
| Time off requests | 4 | Created by test users |
| Applicants | 12 | Created manually or by email alias |
| Expense reports | 3 | Created by test users |

## Testing (UAT)

Nine test scenarios were executed, covering employee CSV import, employee records, leave requests above the balance, manager approval and refusal, public holidays, attendance check in and out, applicant stage changes and applicant-to-employee conversion. All passed.

## Challenges & Solutions

| Challenge | Solution |
|---|---|
| Employee could not request leave | Validated an allocation for that time off type. No balance means no request |
| CSV import failed on department or manager | Created departments first and used exact names; imported managers in a second pass |
| Manager could not approve a request | Set the manager and time off approver on the employee record |
| Public holiday counted as a leave day | Added the holiday to the company calendar and checked the working schedule |

## Skills Demonstrated

| Category | Skills |
|---|---|
| **Odoo** | HR configuration, employee management, time off policies, attendance, recruitment, access rights, HR reporting |
| **HR** | Leave policy design, allocations and accruals, onboarding, recruitment pipeline, HR data privacy basics |
| **Consulting** | Requirement gathering, fit-gap analysis, process mapping, UAT, training, documentation |
| **Data** | CSV preparation, import validation, data cleansing |
| **Soft skills** | Stakeholder communication, problem solving, structured documentation |

## Roadmap / Possible Enhancements

- [ ] Payroll with salary structure and payslips once a payroll localization is available
- [ ] Appraisals for yearly performance reviews
- [ ] Contracts and employee documents for contract tracking
- [ ] Jobs page on the Website app and interview surveys
- [ ] Expenses connected with Accounting for reimbursement postings
- [ ] Planning and Timesheets to link attendance with project work

---

## Repository Structure

```
odoo-hr-implementation/
├── README.md
├── docs/
│   ├── Odoo_HR_Implementation_Project.pdf    # Full project report
│   └── Odoo_HR_Implementation_Project.docx   # Editable version
└── screenshots/                              # 29 screenshots from the Odoo database
```

## Related Projects

Part of my Odoo 19 functional-consultant portfolio, all built on Odoo 19 for fictional clients named AL-NOOR Pvt. Ltd.:

- **[Odoo CRM Implementation](https://github.com/YOUR-GITHUB-USERNAME/odoo-crm-implementation)** – leads, sales pipeline, forecasting and quotations
- **[Odoo Sales & Inventory Implementation](https://github.com/YOUR-GITHUB-USERNAME/odoo-sales-inventory-implementation)** – multi-warehouse stock, routes, reordering rules and invoicing
- **[Odoo Accounting Fundamentals Implementation](https://github.com/YOUR-GITHUB-USERNAME/odoo-accounting-fundamentals-implementation)** – invoicing, vendor bills, bank reconciliation and financial reports
- **[Portfolio overview](https://github.com/YOUR-GITHUB-USERNAME/odoo-functional-consultant-portfolio)** – certifications, CV and all projects in one place

## Author

**Noor Ul Ain** – Odoo Functional Consultant

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/noorulainlhr1)

If you found this project useful, consider giving it a ⭐ on GitHub.
