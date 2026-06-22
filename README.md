# 🗓️ Employee Leave Management System

> **Platform:** IBM i (AS/400) | **Language:** ILE RPG (Free-Format) | **Database:** DB2 for i (Embedded SQL) | **Author:** Nexapro Technologies

A full-featured, role-based Employee Leave Management System built in ILE RPG Free-Format for the IBM i platform. The system provides three distinct user portals — Admin, Manager, and Employee — accessible through interactive 5250 display file screens, with all business logic backed by DB2 for i Embedded SQL.

---

## 📌 System Overview

The application is driven by a single RPG program (`CASEDSPF`) that handles authentication, role detection, and routing to the appropriate portal. All data operations are performed via `EXEC SQL` statements with `*NONE` commitment control.

### User Roles

| Role Code | Portal | Capabilities |
|-----------|--------|--------------|
| `A` | Admin | Manage employees, holidays, approve Manager leaves & comp-off |
| `M` | Manager | Approve team leaves & comp-off, apply own leaves, view team, change password |
| `E` | Employee | Apply CL/EL/Comp-off, view leave status, view holidays, change password |

---

## 🔐 Authentication Module

**Subroutine:** `$check_login_sr`

- Validates Employee ID (`UID`) and password against the `LOGIN` table joined with `EMP_MASTER`
- Detects role (`A`, `M`, `E`) and routes accordingly
- Blank field validation with user-friendly messages
- Password mismatch detection with indicator-driven screen feedback
- **Refresh** (`*in05`) resets all login fields cleanly

---

## 🛡️ Admin Portal

**Subroutine:** `$admin_sr`

### Employee Management

**Add Employee (`$add_employee`)**
- Auto-increments Employee ID from `EMP_MASTER`
- Full input validation including:
  - Alphabetic-only name and designation checks (`%check`)
  - Minimum length enforcement (name ≥ 3 chars, designation ≥ 5 chars)
  - Leap year-aware date-of-birth and date-of-joining validation (all 12 months)
  - Age gate: DOJ year − DOB year must be ≥ 18
  - 6-digit PIN code validation
  - Duplicate/matching mobile number check
  - Regex-based email validation (`regexp_count`) for both office and personal email
  - Manager uniqueness check per team (prevents duplicate managers)
- On success: inserts into `EMP_MASTER`, creates `LOGIN` record (default password `12345678`), and initialises `LEAVEBAL`
- **City selection** via popup subfile (`CITYWR`) loaded from `CITYNAME` table
- **Team selection** auto-fills Manager ID by querying existing team manager
- **Gender**, **Status**, and **Role** selected via popup screens

**Update Employee (`$updateemp`)**
- Loads all existing fields for in-place editing
- Change detection: compares all fields before executing UPDATE — shows 'No change found' if unchanged
- Manager role cannot be downgraded to Employee
- Full re-validation identical to Add Employee

**View Employee (`$viewemp`)**
- Read-only display of all employee fields with all indicators set to protect fields

**Delete Employee (`$delete`)**
- Multi-select via subfile — supports batch deletion using an 8-element array (`arr`)
- Cascades deletes across: `EMP_MASTER`, `LEAVEBAL`, `LEAVES`, `COMPOFF`, `LOGIN`
- Confirmation screen before deletion

### Holiday Management

**Add Holiday (`$addhld` / `$adhld`)**
- Day-of-week auto-calculation using `DAYOFWEEK()` SQL function (`SYSIBM.SYSDUMMY1`)
- Duplicate date check against `HOLIDAYS` table
- Inserts date, day name, and remarks

**View / Update / Delete Holidays (`$vwhld`, `$updhld`, `$dlthld`)**
- Subfile display of all holidays
- In-place update with date re-validation and auto day recalculation
- Single-row delete by day

### Manager Leave & Comp-Off Approval

**Approve Manager Leaves (`$aplevmanager`)**
- Cursor-driven subfile of pending Manager leaves from `LEAVES` table (status = `P`, role = `M`)
- Option 1: Approve → UPDATE `LEAVES` status to `A`
- Option 2: Deny → UPDATE status to `D`, restore balance in `LEAVEBAL` via `CASE` expression (CL/EL/CO)
- Option 5: Drill-down to leave detail screen with full leave info + total leave balance

**Approve Manager Comp-Off (`$apcolmanager`)**
- Cursor-driven subfile of pending Manager comp-off from `COMPOFF` (status = `P`, role = `M`)
- Option 1: Approve → UPDATE status to `A`, deduct `COMP_LEAVE` from balance
- Option 2: Deny → UPDATE status to `D`, restore `COMP_LEAVE + 1`
- Option 5: Drill-down to comp-off detail screen

---

## 👔 Manager Portal

**Subroutine:** `$manager`

Auto-triggers leave balance accrual (`$autoleavesupdt`) on every login.

### Menu Options

| Option | Feature | Subroutine |
|--------|---------|------------|
| 1 | View Team Employees | `$vwemp` |
| 2 | Approve Team Leave Requests | `$aplev` |
| 3 | Approve Team Comp-Off | `$apcol` |
| 4 | Apply Own Comp-Off | `$applyco` (balance-gated) |
| 5 | Apply Own Leaves (CL/EL) | `$applyleaves` |
| 6 | View Own Applied Leaves | `$leavests` |
| 7 | View Own Comp-Off Status | `$coleavests` |
| 8 | View Holiday Calendar | `$manvwhld` |
| 9 | Change Password | `$chngpass` |
| 10 | Logout | Reset UID/UPASS |

### Leave Application (`$applycl`)

Comprehensive validation chain:
- Blank and invalid date checks (leap year aware)
- Holiday and weekend blocking (DAYOFWEEK = 1 or 7, cross-checked against `HOLIDAYS`)
- Prevents future overlap with existing Active/Pending leave records (3 separate SQL COUNT checks)
- From date must be ≥ current date
- To date must be ≥ from date
- Day type selection (FH = First Half, SH = Second Half, FD = Full Day) via popup
- Half-day boundary logic: automatically adjusts `TTLCNT` based on from/to day type combinations
- Weekend auto-exclusion: loops day by day between dates to subtract Sat/Sun
- Balance sufficiency check against CL or EL balance
- On success: deducts from `LEAVEBAL` and inserts into `LEAVES` with status `P`
- **Cancel Leave (`$cancellev`):** sets status `C`, restores full balance

### Comp-Off Application (`$applyco` / `$insertcompof`)
- Date must be within last 3 months and not future-dated
- Must be a holiday or weekend (opposite rule from leaves)
- Duplicate date check per employee
- Day type and reason required
- Deducts `COMP_LEAVE - 1` from `LEAVEBAL`, inserts into `COMPOFF`

### Team Leave Approval (`$aplev`)
- Filters pending team leaves (role = `E`, same team as manager)
- Approve/Deny with balance restoration using `CASE` expression
- Drill-down to full leave detail with total leave balance

### Password Change (`$chngpass`)
- Current password verification
- New password minimum 8 characters
- New ≠ current password
- Verify password confirmation match

---

## 👤 Employee Portal

**Subroutine:** `$employee`

Auto-triggers leave balance accrual on login. Menu mirrors Manager portal with employee-scoped operations only.

| Option | Feature |
|--------|---------|
| 1 | Apply Comp-Off (balance-gated) |
| 2 | Apply CL / EL Leaves |
| 3 | View Applied Leave Status |
| 4 | View Applied Comp-Off Status |
| 5 | View Holiday Calendar |
| 6 | Change Password |
| 7 | Logout |

All leave/comp-off subroutines are employee-scoped equivalents of Manager operations with identical validation logic (`$checkvalidleavesemp`, `$checkforempcomp`, etc.)

---

## ⚙️ Auto Leave Accrual Engine

**Subroutine:** `$autoleavesupdt`

Runs automatically on every Manager and Employee login.

- Reads `LST_UPDT` date from `LEAVEBAL` and compares to current date
- Calculates month difference (`MNTHDIFF`) between last update and today
- Accrues monthly:
  - CL += `MNTHDIFF × 0.5` per month
  - EL += `MNTHDIFF × 1` per month
- Updates `LST_UPDT` to current date
- Skips Admin role (`prole <> 'A'`)

---

## 🗄️ Database Schema

| Table | Key Columns | Purpose |
|-------|-------------|---------|
| `EMP_MASTER` | `EMP_ID`, `EMP_NAME`, `ROLE`, `TEAM`, `MANAGER_ID`, `STATUS`, `DOB`, `DOJ` | Employee master data |
| `LOGIN` | `EMP_LID`, `PASSWORD` | Authentication credentials |
| `LEAVEBAL` | `EMP_BID`, `CL`, `EL`, `COMP_LEAVE`, `LST_UPDT` | Leave balance per employee |
| `LEAVES` | `EMP_LID`, `FROM_DATE`, `TO_DATE`, `LEAVE_TYPE`, `TOTAL_DAY`, `STATUS` | Leave applications |
| `COMPOFF` | `EMP_CID`, `WORK_DATE`, `DAY_TYPE`, `REASON`, `STATUS`, `PROJECT_ID` | Comp-off applications |
| `HOLIDAYS` | `DATE`, `DAY`, `REMARKS` | Company holiday calendar |
| `CITYNAME` | `CITY` | City lookup for employee addresses |

### Leave Status Codes

| Code | Meaning |
|------|---------|
| `P` | Pending |
| `A` | Approved |
| `D` | Denied |
| `C` | Cancelled |

### Leave Type Codes

| Code | Type |
|------|------|
| `CL` | Casual Leave |
| `EL` | Earned Leave |
| `CO` | Comp-Off Leave |

### Day Type Codes

| Code | Type |
|------|------|
| `FD` | Full Day |
| `FH` | First Half |
| `SH` | Second Half |

---

## 📺 Display File Formats (5250 Screens)

| Format | Purpose |
|--------|---------|
| `LOGINSERN` | Login screen |
| `ADSBRDCT` / `ADSBRD` | Admin dashboard subfile |
| `ADD_EMP` | Add/Update/View employee form |
| `ADHLD` / `UPHLD` / `VHLDYCNT` | Holiday management screens |
| `MLEVSTSC` / `MLEVSTS` | Leave approval subfile |
| `MAPPROVEC` / `MAPPROVE` | Comp-off approval subfile |
| `MLEVDESC` | Leave detail drill-down |
| `MCOMPDES` | Comp-off detail drill-down |
| `MALEAVES1` / `MALEAVES2` | Leave application screens (Manager) |
| `EALEAVES1` / `EALEAVES2` | Leave application screens (Employee) |
| `MACOMPOF` / `EACOMPOF` | Comp-off application screens |
| `MLSTSC` / `MLSTS` | Leave status view (Manager) |
| `ELSTSC` / `ELSTS` | Leave status view (Employee) |
| `MCSTSC` / `MCSTS` | Comp-off status view (Manager) |
| `ECSTSC` / `ECSTS` | Comp-off status view (Employee) |
| `MEMPCNTR` / `MEMPDTLS` | Team employee list (Manager) |
| `MVHLDYCNT` / `MVHLDY` | Holiday view (Manager) |
| `EVHLDYCNT` / `EVHLDY` | Holiday view (Employee) |
| `MCPASS` / `ECPASS` | Password change screens |
| `MGDSBRD` / `EMPDSBRD` | Manager / Employee dashboards |

---

## 🛠️ Technical Environment

| Item | Detail |
|------|--------|
| Platform | IBM i (AS/400 / iSeries) |
| Language | ILE RPG Free-Format |
| Database | DB2 for i (Embedded SQL) |
| Commitment Control | `*NONE` |
| Cursor Close | `*ENDMOD` |
| UI | 5250 DDS Display Files (Subfiles + Externally Described) |
| Date Handling | ISO format (`YYYY-MM-DD`), `%date`, `%diff`, `%days` |
| Email Validation | DB2 `regexp_count()` with RFC-compliant regex |
| Day-of-Week | `DAYOFWEEK()` via `SYSIBM.SYSDUMMY1` |

---

## ⚠️ Notes

- Default password for new employees is `12345678` (should be changed on first login).
- The `CASEDSPF` display file must be compiled before the RPG program.
- Teams supported: `RPG_TEAM`, `COBOL_TEAM`, `ANGULAR_TEAM`, `JAVA_TEAM` — extend via the `$team` subroutine.
- Comp-off can only be applied for dates within the **last 3 months**.
- Weekend days (DAYOFWEEK = 1 = Sunday, 7 = Saturday) and holiday dates are automatically excluded from leave day counts.

---

## 🏢 About

Developed by **Nexapro Technologies** — IBM i, Mainframe & Legacy Modernization specialists.

📧 nexaprotechnology@gmail.com | 🌐 nexaprotechnologies.com | 📞 +91 63502 82519
