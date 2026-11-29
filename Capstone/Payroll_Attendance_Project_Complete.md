# Payroll & Attendance System – Complete Project (single file)

All source files of the DBMS capstone in one document. To rebuild the project, copy each section's content into the path shown in its heading. Screenshots and the ER image (`docs/er_diagram.png`) are binary and are not included.

## Table of contents

1. `README.md`
2. `docs/er_diagram.dot`
3. `sql/01_schema.sql`
4. `sql/02_routines_triggers.sql`
5. `sql/03_sample_data.sql`
6. `sql/04_reports.sql`
7. `sql/05_indexes_explain.sql`
8. `sql/06_security_rbac.sql`
9. `sql/07_transactions.sql`
10. `sql/08_tests.sql`
11. `sql/09_verify_expected.sql`
12. `tests/README.md`
13. `tests/rbac_hr_tests.sql`
14. `tests/rbac_employee_tests.sql`
15. `app/requirements.txt`
16. `app/payroll_cli.py`
17. `tools/generate_sample_data.py`
18. `run_all.sh`
19. `run_all.ps1`
20. `docs/expected_payroll.csv`


---

## 1. `README.md`

~~~~markdown
# Payroll & Attendance System (DBMS Capstone)

Full-lifecycle DBMS application for a mid-sized IT firm (fictional "TechNova Solutions"):
data modelling → SQL/procedural logic → reports & optimisation → security & testing → role-based application.
Database: **MySQL 8.0.19+** (InnoDB). App: **Python 3.9+** with `mysql-connector-python`.

> **Verification status:** all scripts were run on MySQL 8.0 (MySQL Workbench, Windows). `08_tests.sql`: 57 of 57 tests PASS.
> `09_verify_expected.sql`: 36 of 36 payslips match an independent Python calculation (0 mismatches). The CLI was tested as
> `hr_admin` and as an employee (`emp3`).

## Folder layout
| Path | Phase | Content |
|------|-------|---------|
| `docs/er_diagram.png`, `Payroll_Attendance_Capstone_Report.docx` | 1, 5 | ER diagram, and the final report with all screenshots |
| `sql/01_schema.sql` | 1-2 | DDL: 8 tables, PK/FK/UNIQUE/CHECK |
| `sql/02_routines_triggers.sql` | 2 | functions (working days, tax, paid days), `sp_generate_payroll`, `sp_run_monthly_payroll`, validation triggers |
| `sql/03_sample_data.sql` | 2 | 12 employees, 780 attendance rows (Aug-Oct 2026), leaves, payroll Aug+Sep |
| `sql/04_reports.sql` | 3 | monthly attendance summary, salary slip, late-marks report |
| `sql/05_indexes_explain.sql` | 3 | indexes + EXPLAIN / EXPLAIN ANALYZE before/after (real data and 300k-row copy) |
| `sql/06_security_rbac.sql` | 4 | roles, own-record views, users |
| `sql/07_transactions.sql` | 4 | `sp_update_salary`, `sp_decide_leave`, `sp_add_employee`, COMMIT/ROLLBACK demo |
| `sql/08_tests.sql`, `tests/` | 4 | ~55 self-checking tests + RBAC tests per login |
| `sql/09_verify_expected.sql` | 4 | DB payroll vs independent Python calculation |
| `app/payroll_cli.py` | 5 | HR and Employee menus |
| `tools/generate_sample_data.py` | - | regenerates 03 and 09 and `docs/expected_payroll.csv` |

## Run it
```bash
./run_all.sh                       # Linux/macOS/Git Bash: runs 01..09 + RBAC tests, saves output_traces/*.txt
powershell -ExecutionPolicy Bypass -File .\run_all.ps1   # Windows PowerShell version
pip install -r app/requirements.txt
python app/payroll_cli.py          # log in as hr_admin or emp1..emp12
```
Demo logins: `hr_admin / HrAdmin@2026!`, `emp3 / Emp@3#2026` (pattern `emp<N> / Emp@<N>#2026`). Change for real use.
Run the scripts on a fresh server session; `01_schema.sql` drops and recreates `payroll_db`.
Dates: sample data is in the past only if you run it after 30 Oct 2026.

## Business rules
Working days = Mon-Fri. Paid days = PRESENT + LATE + ½ HALF_DAY + ON_LEAVE (paid leave types); everything else unpaid.
Earned gross = gross × paid/working. PF = 12% of basic (pro-rated). Tax = monthly TDS from slabs on annualised earned gross
(0% ≤ 3L, 5% ≤ 7L, 10% ≤ 10L, 15% ≤ 12L, 20% ≤ 15L, 30% above; no cess/rebate). Check-in after 09:30:00 = LATE.

## Screenshots to take for submission
`output_traces/04_reports.txt`, `05_indexes_explain.txt` (before/after plans), `08_tests.txt` (all PASS), `09_verify_expected.txt`,
`rbac_employee_tests.txt` (denials), and the CLI for both roles.

## Notes
* Script `05_indexes_explain.sql` creates a temporary 300,000-row table to measure the index; re-running it on the same database is safe now.
* `08_tests.sql` must be run on a fresh database: re-run `01, 02, 03, 04, 06, 07` first.
* Employees log in with their own MySQL account. The app runs `SET ROLE ALL` after connecting, so no default role is needed.
* `screenshots/` holds the screenshots used in the report.
~~~~

---

## 2. `docs/er_diagram.dot`

~~~~dot
digraph ER {
  rankdir=LR; graph [fontname="Helvetica", nodesep=0.45, ranksep=1.5, pad=0.3, labelloc=b, fontsize=11,
     label="Notation: | = exactly one (mandatory)   o| = zero or one   |< = one or many   o< = zero or many     PK = primary key, FK = foreign key, UQ = unique"];
  node [shape=plain, fontname="Helvetica", fontsize=10]; edge [fontname="Helvetica", fontsize=10, dir=both];

  department [label=<<TABLE BORDER="1" CELLBORDER="0" CELLSPACING="0" CELLPADDING="3">
    <TR><TD BGCOLOR="#cfe2ff"><B>DEPARTMENT</B></TD></TR>
    <TR><TD ALIGN="LEFT"><U>dept_id</U> &#8211; PK</TD></TR>
    <TR><TD ALIGN="LEFT">dept_name &#8211; UQ</TD></TR></TABLE>>];

  employee [label=<<TABLE BORDER="1" CELLBORDER="0" CELLSPACING="0" CELLPADDING="3">
    <TR><TD BGCOLOR="#cfe2ff"><B>EMPLOYEE</B></TD></TR>
    <TR><TD ALIGN="LEFT"><U>emp_id</U> &#8211; PK</TD></TR>
    <TR><TD ALIGN="LEFT">emp_code &#8211; UQ</TD></TR>
    <TR><TD ALIGN="LEFT">full_name</TD></TR>
    <TR><TD ALIGN="LEFT">email &#8211; UQ</TD></TR>
    <TR><TD ALIGN="LEFT">phone</TD></TR>
    <TR><TD ALIGN="LEFT">designation</TD></TR>
    <TR><TD ALIGN="LEFT">join_date</TD></TR>
    <TR><TD ALIGN="LEFT">status</TD></TR>
    <TR><TD ALIGN="LEFT">dept_id &#8211; FK</TD></TR></TABLE>>];

  salary [label=<<TABLE BORDER="1" CELLBORDER="0" CELLSPACING="0" CELLPADDING="3">
    <TR><TD BGCOLOR="#d1e7dd"><B>SALARY</B></TD></TR>
    <TR><TD ALIGN="LEFT"><U>salary_id</U> &#8211; PK</TD></TR>
    <TR><TD ALIGN="LEFT">emp_id &#8211; FK</TD></TR>
    <TR><TD ALIGN="LEFT">basic_salary</TD></TR>
    <TR><TD ALIGN="LEFT">hra</TD></TR>
    <TR><TD ALIGN="LEFT">allowances</TD></TR>
    <TR><TD ALIGN="LEFT">effective_from</TD></TR>
    <TR><TD ALIGN="LEFT">effective_to</TD></TR></TABLE>>];

  attendance [label=<<TABLE BORDER="1" CELLBORDER="0" CELLSPACING="0" CELLPADDING="3">
    <TR><TD BGCOLOR="#fff3cd"><B>ATTENDANCE</B></TD></TR>
    <TR><TD ALIGN="LEFT"><U>att_id</U> &#8211; PK</TD></TR>
    <TR><TD ALIGN="LEFT">emp_id &#8211; FK</TD></TR>
    <TR><TD ALIGN="LEFT">att_date (UQ with emp_id)</TD></TR>
    <TR><TD ALIGN="LEFT">check_in</TD></TR>
    <TR><TD ALIGN="LEFT">check_out</TD></TR>
    <TR><TD ALIGN="LEFT">status</TD></TR></TABLE>>];

  leave [label=<<TABLE BORDER="1" CELLBORDER="0" CELLSPACING="0" CELLPADDING="3">
    <TR><TD BGCOLOR="#fff3cd"><B>LEAVE_REQUEST</B></TD></TR>
    <TR><TD ALIGN="LEFT"><U>leave_id</U> &#8211; PK</TD></TR>
    <TR><TD ALIGN="LEFT">emp_id &#8211; FK (requester)</TD></TR>
    <TR><TD ALIGN="LEFT">approved_by &#8211; FK (approver)</TD></TR>
    <TR><TD ALIGN="LEFT">leave_type</TD></TR>
    <TR><TD ALIGN="LEFT">start_date</TD></TR>
    <TR><TD ALIGN="LEFT">end_date</TD></TR>
    <TR><TD ALIGN="LEFT">status</TD></TR>
    <TR><TD ALIGN="LEFT">reason, applied_on</TD></TR></TABLE>>];

  payroll [label=<<TABLE BORDER="1" CELLBORDER="0" CELLSPACING="0" CELLPADDING="3">
    <TR><TD BGCOLOR="#f8d7da"><B>PAYROLL</B></TD></TR>
    <TR><TD ALIGN="LEFT"><U>payroll_id</U> &#8211; PK</TD></TR>
    <TR><TD ALIGN="LEFT">emp_id + salary_id &#8211; composite FK</TD></TR>
    <TR><TD ALIGN="LEFT">pay_year, pay_month (UQ with emp_id)</TD></TR>
    <TR><TD ALIGN="LEFT">working_days, paid_days, unpaid_days</TD></TR>
    <TR><TD ALIGN="LEFT">gross_earned, pf_deduction</TD></TR>
    <TR><TD ALIGN="LEFT">tax_deduction, net_pay</TD></TR>
    <TR><TD ALIGN="LEFT">generated_on</TD></TR></TABLE>>];

  department -> employee   [label="employs", taillabel="1", headlabel="N", arrowtail=tee, arrowhead=crowodot];
  employee -> salary       [label="has salary structure", taillabel="1", headlabel="N", arrowtail=tee, arrowhead=crowtee];
  employee -> attendance   [label="is recorded in", taillabel="1", headlabel="N", arrowtail=tee, arrowhead=crowodot];
  employee -> leave        [label="requests", taillabel="1", headlabel="N", arrowtail=tee, arrowhead=crowodot];
  leave -> employee        [label="is approved by", taillabel="N", headlabel="0..1", arrowtail=crowodot, arrowhead=teeodot, constraint=false, style=dashed];
  employee -> payroll      [label="is paid through", taillabel="1", headlabel="N", arrowtail=tee, arrowhead=crowodot];
  salary -> payroll        [label="is used by", taillabel="1", headlabel="N", arrowtail=tee, arrowhead=crowodot];
}
~~~~

---

## 3. `sql/01_schema.sql`

~~~~sql
-- =====================================================================
-- PHASE 1 / PHASE 2 (DDL)  -  Payroll & Attendance System
-- Target : MySQL 8.0.19+ (InnoDB)      Run as : a privileged user (root)
-- Note   : This is the Phase 1 relational schema, implemented as DDL.
--          It is used UNCHANGED by Phases 2-5.
-- =====================================================================
DROP DATABASE IF EXISTS payroll_db;
CREATE DATABASE payroll_db CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
USE payroll_db;

-- ---------------------------------------------------------------------
-- DEPARTMENT : lookup entity (removes the transitive dependency
--              emp_id -> dept_id -> dept_name  => 3NF)
-- ---------------------------------------------------------------------
CREATE TABLE department (
    dept_id    INT UNSIGNED NOT NULL AUTO_INCREMENT,
    dept_name  VARCHAR(60)  NOT NULL,
    CONSTRAINT pk_department PRIMARY KEY (dept_id),
    CONSTRAINT uq_department_name UNIQUE (dept_name)
) ENGINE=InnoDB;

-- ---------------------------------------------------------------------
-- EMPLOYEE
-- ---------------------------------------------------------------------
CREATE TABLE employee (
    emp_id       INT UNSIGNED NOT NULL AUTO_INCREMENT,
    emp_code     VARCHAR(12)  NOT NULL,
    full_name    VARCHAR(100) NOT NULL,
    email        VARCHAR(120) NOT NULL,
    phone        VARCHAR(15)  NULL,
    dept_id      INT UNSIGNED NOT NULL,
    designation  VARCHAR(60)  NOT NULL,
    join_date    DATE         NOT NULL,
    status       ENUM('ACTIVE','INACTIVE') NOT NULL DEFAULT 'ACTIVE',
    CONSTRAINT pk_employee PRIMARY KEY (emp_id),
    CONSTRAINT uq_employee_code  UNIQUE (emp_code),
    CONSTRAINT uq_employee_email UNIQUE (email),
    CONSTRAINT fk_employee_dept FOREIGN KEY (dept_id) REFERENCES department (dept_id),
    CONSTRAINT chk_employee_email CHECK (email LIKE '_%@_%.__%')
) ENGINE=InnoDB;

-- ---------------------------------------------------------------------
-- SALARY : salary STRUCTURE history (one row per revision).
--          effective_to IS NULL  => the current structure.
-- ---------------------------------------------------------------------
CREATE TABLE salary (
    salary_id       INT UNSIGNED  NOT NULL AUTO_INCREMENT,
    emp_id          INT UNSIGNED  NOT NULL,
    basic_salary    DECIMAL(10,2) NOT NULL,
    hra             DECIMAL(10,2) NOT NULL DEFAULT 0,
    allowances      DECIMAL(10,2) NOT NULL DEFAULT 0,
    effective_from  DATE          NOT NULL,
    effective_to    DATE          NULL,
    CONSTRAINT pk_salary PRIMARY KEY (salary_id),
    CONSTRAINT uq_salary_emp_from UNIQUE (emp_id, effective_from),
    CONSTRAINT uq_salary_id_emp   UNIQUE (salary_id, emp_id),   -- target of payroll's composite FK
    CONSTRAINT fk_salary_emp FOREIGN KEY (emp_id) REFERENCES employee (emp_id),
    CONSTRAINT chk_salary_basic  CHECK (basic_salary > 0),
    CONSTRAINT chk_salary_hra    CHECK (hra >= 0),
    CONSTRAINT chk_salary_allow  CHECK (allowances >= 0),
    CONSTRAINT chk_salary_dates  CHECK (effective_to IS NULL OR effective_to >= effective_from)
) ENGINE=InnoDB;

-- ---------------------------------------------------------------------
-- ATTENDANCE : one row per employee per working day.
-- ---------------------------------------------------------------------
CREATE TABLE attendance (
    att_id     BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    emp_id     INT UNSIGNED    NOT NULL,
    att_date   DATE            NOT NULL,
    check_in   TIME            NULL,
    check_out  TIME            NULL,
    status     ENUM('PRESENT','LATE','HALF_DAY','ABSENT','ON_LEAVE') NOT NULL,
    CONSTRAINT pk_attendance PRIMARY KEY (att_id),
    CONSTRAINT uq_attendance_emp_date UNIQUE (emp_id, att_date),   -- no duplicate entries
    CONSTRAINT fk_attendance_emp FOREIGN KEY (emp_id) REFERENCES employee (emp_id),
    CONSTRAINT chk_attendance_times CHECK (check_in IS NULL OR check_out IS NULL OR check_out > check_in)
) ENGINE=InnoDB;

-- ---------------------------------------------------------------------
-- LEAVE_REQUEST
-- ---------------------------------------------------------------------
CREATE TABLE leave_request (
    leave_id     INT UNSIGNED NOT NULL AUTO_INCREMENT,
    emp_id       INT UNSIGNED NOT NULL,
    leave_type   ENUM('CASUAL','SICK','EARNED','UNPAID') NOT NULL,
    start_date   DATE NOT NULL,
    end_date     DATE NOT NULL,
    status       ENUM('PENDING','APPROVED','REJECTED') NOT NULL DEFAULT 'PENDING',
    reason       VARCHAR(255) NULL,
    applied_on   DATE NOT NULL DEFAULT (CURDATE()),
    approved_by  INT UNSIGNED NULL,
    CONSTRAINT pk_leave PRIMARY KEY (leave_id),
    CONSTRAINT fk_leave_emp      FOREIGN KEY (emp_id)      REFERENCES employee (emp_id),
    CONSTRAINT fk_leave_approver FOREIGN KEY (approved_by) REFERENCES employee (emp_id),
    CONSTRAINT chk_leave_dates CHECK (end_date >= start_date)
) ENGINE=InnoDB;

-- ---------------------------------------------------------------------
-- PAYROLL : one frozen payslip snapshot per employee per month.
--   (salary_id, emp_id) is a composite FK so a payslip can never point
--   at another employee's salary structure.
-- ---------------------------------------------------------------------
CREATE TABLE payroll (
    payroll_id    INT UNSIGNED  NOT NULL AUTO_INCREMENT,
    emp_id        INT UNSIGNED  NOT NULL,
    salary_id     INT UNSIGNED  NOT NULL,
    pay_year      SMALLINT      NOT NULL,
    pay_month     TINYINT       NOT NULL,
    working_days  TINYINT UNSIGNED NOT NULL,
    paid_days     DECIMAL(4,1)  NOT NULL,
    unpaid_days   DECIMAL(4,1)  NOT NULL,
    gross_earned  DECIMAL(12,2) NOT NULL,
    pf_deduction  DECIMAL(12,2) NOT NULL,
    tax_deduction DECIMAL(12,2) NOT NULL,
    net_pay       DECIMAL(12,2) NOT NULL,
    generated_on  DATETIME      NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT pk_payroll PRIMARY KEY (payroll_id),
    CONSTRAINT uq_payroll_period UNIQUE (emp_id, pay_year, pay_month),
    CONSTRAINT fk_payroll_salary FOREIGN KEY (salary_id, emp_id) REFERENCES salary (salary_id, emp_id),
    CONSTRAINT fk_payroll_emp    FOREIGN KEY (emp_id) REFERENCES employee (emp_id),
    CONSTRAINT chk_payroll_month CHECK (pay_month BETWEEN 1 AND 12),
    CONSTRAINT chk_payroll_days  CHECK (paid_days >= 0 AND unpaid_days >= 0),
    CONSTRAINT chk_payroll_money CHECK (gross_earned >= 0 AND pf_deduction >= 0 AND tax_deduction >= 0 AND net_pay >= 0)
) ENGINE=InnoDB;

-- ---------------------------------------------------------------------
-- Support tables (security + audit)
-- ---------------------------------------------------------------------
-- maps a MySQL login (e.g. 'emp3') to the employee it belongs to; used by
-- the "own records only" views in Phase 4
CREATE TABLE db_user_map (
    emp_id   INT UNSIGNED NOT NULL,
    db_user  VARCHAR(32)  NOT NULL,
    CONSTRAINT pk_db_user_map PRIMARY KEY (emp_id),
    CONSTRAINT uq_db_user UNIQUE (db_user),
    CONSTRAINT fk_db_user_emp FOREIGN KEY (emp_id) REFERENCES employee (emp_id)
) ENGINE=InnoDB;

CREATE TABLE audit_log (
    log_id      BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    table_name  VARCHAR(40)  NOT NULL,
    action      VARCHAR(10)  NOT NULL,
    record_id   BIGINT UNSIGNED NOT NULL,
    details     VARCHAR(500) NULL,
    changed_by  VARCHAR(100) NOT NULL,
    changed_at  DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT pk_audit_log PRIMARY KEY (log_id)
) ENGINE=InnoDB;
~~~~

---

## 4. `sql/02_routines_triggers.sql`

~~~~sql
-- =====================================================================
-- PHASE 2 : Stored functions, procedures and triggers
-- Requires : 01_schema.sql already executed
-- Business rules implemented here
--   * Working days  = Monday-Friday of the month (no holiday calendar)
--   * Paid days     = PRESENT + LATE + 0.5*HALF_DAY + ON_LEAVE (paid leave types)
--                     (ABSENT, unpaid leave and missing attendance rows are unpaid)
--   * Earned gross  = (basic+hra+allowances) * paid_days / working_days
--   * PF            = 12% of basic, pro-rated by paid_days / working_days
--   * Income tax    = monthly TDS from annualised earned gross using slabs:
--        up to 3,00,000 : 0%      3,00,001-7,00,000  : 5%
--        7,00,001-10,00,000 : 10% 10,00,001-12,00,000: 15%
--        12,00,001-15,00,000: 20% above 15,00,000    : 30%
--   * Net pay       = earned gross - PF - tax
-- =====================================================================
USE payroll_db;

DROP FUNCTION  IF EXISTS fn_working_days;
DROP FUNCTION  IF EXISTS fn_monthly_tax;
DROP FUNCTION  IF EXISTS fn_salary_on;
DROP FUNCTION  IF EXISTS fn_paid_days;
DROP PROCEDURE IF EXISTS sp_generate_payroll;
DROP PROCEDURE IF EXISTS sp_run_monthly_payroll;
DROP PROCEDURE IF EXISTS sp_validate_attendance;
DROP PROCEDURE IF EXISTS sp_validate_leave;
DROP TRIGGER   IF EXISTS trg_attendance_bi;
DROP TRIGGER   IF EXISTS trg_attendance_bu;
DROP TRIGGER   IF EXISTS trg_leave_bi;
DROP TRIGGER   IF EXISTS trg_leave_bu;
DROP TRIGGER   IF EXISTS trg_salary_ai;
DROP TRIGGER   IF EXISTS trg_payroll_au;
DROP TRIGGER   IF EXISTS trg_payroll_ad;

DELIMITER $$

-- ---------------------------------------------------------------------
-- fn_working_days(year, month) -> number of Mon-Fri days in the month
-- ---------------------------------------------------------------------
CREATE FUNCTION fn_working_days(p_year SMALLINT, p_month TINYINT)
RETURNS TINYINT UNSIGNED
DETERMINISTIC NO SQL
BEGIN
    DECLARE v_day  DATE;
    DECLARE v_last DATE;
    DECLARE v_n    INT DEFAULT 0;

    SET v_day  = STR_TO_DATE(CONCAT(p_year, '-', p_month, '-01'), '%Y-%m-%d');
    SET v_last = LAST_DAY(v_day);
    WHILE v_day <= v_last DO
        IF WEEKDAY(v_day) < 5 THEN          -- 0=Mon ... 4=Fri
            SET v_n = v_n + 1;
        END IF;
        SET v_day = DATE_ADD(v_day, INTERVAL 1 DAY);
    END WHILE;
    RETURN v_n;
END$$

-- ---------------------------------------------------------------------
-- fn_monthly_tax(monthly_gross) -> monthly income-tax deduction
--   progressive slabs applied to (gross * 12), result divided by 12
-- ---------------------------------------------------------------------
CREATE FUNCTION fn_monthly_tax(p_monthly_gross DECIMAL(12,2))
RETURNS DECIMAL(12,2)
DETERMINISTIC NO SQL
BEGIN
    DECLARE v_annual DECIMAL(14,2);
    DECLARE v_tax    DECIMAL(16,4);

    IF p_monthly_gross IS NULL OR p_monthly_gross < 0 THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Tax calculation rejected: gross pay cannot be negative';
    END IF;

    SET v_annual = p_monthly_gross * 12;
    SET v_tax =   0.05 * GREATEST(0, LEAST(v_annual,  700000) -  300000)
                + 0.10 * GREATEST(0, LEAST(v_annual, 1000000) -  700000)
                + 0.15 * GREATEST(0, LEAST(v_annual, 1200000) - 1000000)
                + 0.20 * GREATEST(0, LEAST(v_annual, 1500000) - 1200000)
                + 0.30 * GREATEST(0, v_annual - 1500000);
    RETURN ROUND(v_tax / 12, 2);
END$$

-- ---------------------------------------------------------------------
-- fn_salary_on(emp, date) -> salary_id of the structure effective on date
--                           (NULL when none)
-- ---------------------------------------------------------------------
CREATE FUNCTION fn_salary_on(p_emp INT UNSIGNED, p_date DATE)
RETURNS INT UNSIGNED
READS SQL DATA
BEGIN
    DECLARE v_id INT UNSIGNED DEFAULT NULL;
    SELECT s.salary_id INTO v_id
      FROM salary s
     WHERE s.emp_id = p_emp
       AND s.effective_from <= p_date
       AND (s.effective_to IS NULL OR s.effective_to >= p_date)
     ORDER BY s.effective_from DESC
     LIMIT 1;
    RETURN v_id;
END$$

-- ---------------------------------------------------------------------
-- fn_paid_days(emp, year, month) -> paid days (halves possible)
-- ---------------------------------------------------------------------
CREATE FUNCTION fn_paid_days(p_emp INT UNSIGNED, p_year SMALLINT, p_month TINYINT)
RETURNS DECIMAL(4,1)
READS SQL DATA
BEGIN
    DECLARE v_first DATE;
    DECLARE v_last  DATE;
    DECLARE v_paid  DECIMAL(4,1);

    SET v_first = STR_TO_DATE(CONCAT(p_year, '-', p_month, '-01'), '%Y-%m-%d');
    SET v_last  = LAST_DAY(v_first);

    SELECT COALESCE(SUM(
             CASE a.status
               WHEN 'PRESENT'  THEN 1
               WHEN 'LATE'     THEN 1
               WHEN 'HALF_DAY' THEN 0.5
               WHEN 'ON_LEAVE' THEN
                    CASE WHEN EXISTS (SELECT 1
                                        FROM leave_request l
                                       WHERE l.emp_id = a.emp_id
                                         AND l.status = 'APPROVED'
                                         AND l.leave_type <> 'UNPAID'
                                         AND a.att_date BETWEEN l.start_date AND l.end_date)
                         THEN 1 ELSE 0 END
               ELSE 0
             END), 0)
      INTO v_paid
      FROM attendance a
     WHERE a.emp_id = p_emp
       AND a.att_date BETWEEN v_first AND v_last;

    RETURN LEAST(v_paid, fn_working_days(p_year, p_month));
END$$

-- ---------------------------------------------------------------------
-- sp_generate_payroll(emp, year, month) : creates ONE payslip row.
--   (Transaction control is left to the caller; see sp_run_monthly_payroll)
-- ---------------------------------------------------------------------
CREATE PROCEDURE sp_generate_payroll(IN p_emp INT UNSIGNED, IN p_year SMALLINT, IN p_month TINYINT)
BEGIN
    DECLARE v_first  DATE;
    DECLARE v_last   DATE;
    DECLARE v_join   DATE DEFAULT NULL;
    DECLARE v_sal    INT UNSIGNED;
    DECLARE v_basic  DECIMAL(10,2);
    DECLARE v_hra    DECIMAL(10,2);
    DECLARE v_allow  DECIMAL(10,2);
    DECLARE v_wd     TINYINT UNSIGNED;
    DECLARE v_paid   DECIMAL(4,1);
    DECLARE v_gross  DECIMAL(12,2);
    DECLARE v_earned DECIMAL(12,2);
    DECLARE v_pf     DECIMAL(12,2);
    DECLARE v_tax    DECIMAL(12,2);
    DECLARE v_net    DECIMAL(12,2);

    IF p_month NOT BETWEEN 1 AND 12 OR p_year NOT BETWEEN 2000 AND 2100 THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Payroll rejected: invalid year or month';
    END IF;

    SET v_first = STR_TO_DATE(CONCAT(p_year, '-', p_month, '-01'), '%Y-%m-%d');
    SET v_last  = LAST_DAY(v_first);

    SELECT join_date INTO v_join FROM employee WHERE emp_id = p_emp;
    IF v_join IS NULL THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Payroll rejected: employee not found';
    END IF;
    IF v_join > v_last THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Payroll rejected: employee joined after the pay period';
    END IF;

    IF EXISTS (SELECT 1 FROM payroll
                WHERE emp_id = p_emp AND pay_year = p_year AND pay_month = p_month) THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Payroll rejected: payroll already generated for this employee and month';
    END IF;

    SET v_sal = fn_salary_on(p_emp, v_last);
    IF v_sal IS NULL THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Payroll rejected: No salary structure effective for this employee in the pay period';
    END IF;

    SELECT basic_salary, hra, allowances INTO v_basic, v_hra, v_allow
      FROM salary WHERE salary_id = v_sal;

    SET v_wd     = fn_working_days(p_year, p_month);
    SET v_paid   = fn_paid_days(p_emp, p_year, p_month);
    SET v_gross  = v_basic + v_hra + v_allow;
    SET v_earned = ROUND(v_gross * v_paid / v_wd, 2);
    SET v_pf     = ROUND(0.12 * v_basic * v_paid / v_wd, 2);
    SET v_tax    = fn_monthly_tax(v_earned);
    SET v_net    = GREATEST(v_earned - v_pf - v_tax, 0);

    INSERT INTO payroll
        (emp_id, salary_id, pay_year, pay_month, working_days, paid_days, unpaid_days,
         gross_earned, pf_deduction, tax_deduction, net_pay)
    VALUES
        (p_emp, v_sal, p_year, p_month, v_wd, v_paid, v_wd - v_paid,
         v_earned, v_pf, v_tax, v_net);
END$$

-- ---------------------------------------------------------------------
-- sp_run_monthly_payroll(year, month) : ALL-OR-NOTHING batch.
--   Generates payroll for every ACTIVE employee who had joined by month end.
--   One failure => ROLLBACK of the whole batch (Phase 4 transaction safety).
-- ---------------------------------------------------------------------
CREATE PROCEDURE sp_run_monthly_payroll(IN p_year SMALLINT, IN p_month TINYINT)
BEGIN
    DECLARE v_done  INT DEFAULT 0;
    DECLARE v_emp   INT UNSIGNED;
    DECLARE v_count INT DEFAULT 0;
    DECLARE v_last  DATE;
    DECLARE cur_emp CURSOR FOR
        SELECT emp_id FROM employee
         WHERE status = 'ACTIVE' AND join_date <= v_last
         ORDER BY emp_id;
    DECLARE CONTINUE HANDLER FOR NOT FOUND SET v_done = 1;
    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        RESIGNAL;
    END;

    IF p_month NOT BETWEEN 1 AND 12 OR p_year NOT BETWEEN 2000 AND 2100 THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Payroll rejected: invalid year or month';
    END IF;
    SET v_last = LAST_DAY(STR_TO_DATE(CONCAT(p_year, '-', p_month, '-01'), '%Y-%m-%d'));

    START TRANSACTION;
    OPEN cur_emp;
    emp_loop: LOOP
        FETCH cur_emp INTO v_emp;
        IF v_done = 1 THEN
            LEAVE emp_loop;
        END IF;
        CALL sp_generate_payroll(v_emp, p_year, p_month);
        SET v_count = v_count + 1;
    END LOOP;
    CLOSE cur_emp;
    COMMIT;

    SELECT v_count AS payslips_generated,
           p_year  AS pay_year,
           p_month AS pay_month,
           (SELECT SUM(net_pay) FROM payroll WHERE pay_year = p_year AND pay_month = p_month) AS total_net_pay;
END$$

-- ---------------------------------------------------------------------
-- sp_validate_attendance : shared validation used by both attendance triggers.
--   p_status is INOUT because a PRESENT check-in after 09:30:00 is
--   automatically recorded as LATE.
-- ---------------------------------------------------------------------
CREATE PROCEDURE sp_validate_attendance(IN p_emp INT UNSIGNED, IN p_date DATE,
                                        IN p_in TIME, IN p_out TIME,
                                        INOUT p_status VARCHAR(10))
READS SQL DATA
BEGIN
    DECLARE v_join  DATE DEFAULT NULL;
    DECLARE v_state VARCHAR(10) DEFAULT NULL;
    DECLARE v_on_leave INT DEFAULT 0;

    SELECT join_date, status INTO v_join, v_state FROM employee WHERE emp_id = p_emp;
    IF v_join IS NULL THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Attendance rejected: Unknown employee';
    END IF;
    IF v_state <> 'ACTIVE' THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Attendance rejected: employee is not ACTIVE';
    END IF;
    IF p_date < v_join THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Attendance rejected: date is before the employee join date';
    END IF;
    IF p_date > CURDATE() THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Attendance rejected: future date not allowed';
    END IF;
    IF DAYOFWEEK(p_date) IN (1, 7) THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Attendance rejected: weekend is not a working day';
    END IF;

    SELECT COUNT(*) INTO v_on_leave
      FROM leave_request l
     WHERE l.emp_id = p_emp AND l.status = 'APPROVED'
       AND p_date BETWEEN l.start_date AND l.end_date;

    IF p_status = 'ON_LEAVE' THEN
        IF v_on_leave = 0 THEN
            SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Attendance rejected: ON_LEAVE requires an approved leave covering this date (no approved leave found)';
        END IF;
    ELSE
        IF v_on_leave > 0 THEN
            SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Attendance rejected: conflicts with an approved leave on this date';
        END IF;
        IF p_status IN ('PRESENT', 'LATE', 'HALF_DAY') THEN
            IF p_in IS NULL THEN
                SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Attendance rejected: check_in is required for this status';
            END IF;
            IF p_out IS NOT NULL AND p_out <= p_in THEN
                SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Attendance rejected: check_out must be later than check_in';
            END IF;
            IF p_status = 'PRESENT' AND p_in > '09:30:00' THEN
                SET p_status = 'LATE';          -- late mark is automatic
            END IF;
        END IF;
    END IF;
END$$

-- ---------------------------------------------------------------------
-- sp_validate_leave : shared validation used by both leave triggers
-- ---------------------------------------------------------------------
CREATE PROCEDURE sp_validate_leave(IN p_id INT UNSIGNED, IN p_emp INT UNSIGNED,
                                   IN p_start DATE, IN p_end DATE,
                                   IN p_status VARCHAR(10), IN p_approver INT UNSIGNED)
READS SQL DATA
BEGIN
    DECLARE v_join  DATE DEFAULT NULL;
    DECLARE v_state VARCHAR(10) DEFAULT NULL;
    DECLARE v_appr  VARCHAR(10) DEFAULT NULL;

    SELECT join_date, status INTO v_join, v_state FROM employee WHERE emp_id = p_emp;
    IF v_join IS NULL THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Leave rejected: Unknown employee';
    END IF;
    IF v_state <> 'ACTIVE' THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Leave rejected: employee is not ACTIVE';
    END IF;
    IF p_end < p_start THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Leave rejected: end_date is earlier than start_date';
    END IF;
    IF p_start < v_join THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Leave rejected: leave starts before the employee join date';
    END IF;

    -- a request (not a rejected one) may never overlap an already APPROVED leave
    IF p_status <> 'REJECTED' THEN
        IF EXISTS (SELECT 1 FROM leave_request l
                    WHERE l.emp_id = p_emp
                      AND l.status = 'APPROVED'
                      AND l.leave_id <> p_id
                      AND l.start_date <= p_end
                      AND l.end_date   >= p_start) THEN
            SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Leave rejected: dates overlap with an already approved leave';
        END IF;
    END IF;

    IF p_status = 'APPROVED' THEN
        IF p_approver IS NULL THEN
            SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Leave rejected: approved_by is required to approve a leave';
        END IF;
        IF p_approver = p_emp THEN
            SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Leave rejected: an employee cannot approve their own leave';
        END IF;
        SELECT status INTO v_appr FROM employee WHERE emp_id = p_approver;
        IF v_appr IS NULL OR v_appr <> 'ACTIVE' THEN
            SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Leave rejected: approver must be an ACTIVE employee';
        END IF;
        IF EXISTS (SELECT 1 FROM attendance a
                    WHERE a.emp_id = p_emp
                      AND a.att_date BETWEEN p_start AND p_end
                      AND a.status IN ('PRESENT', 'LATE', 'HALF_DAY')) THEN
            SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Leave rejected: attendance already recorded as present within these dates';
        END IF;
    END IF;
END$$

-- ---------------------------------------------------------------------
-- TRIGGERS
-- ---------------------------------------------------------------------
CREATE TRIGGER trg_attendance_bi BEFORE INSERT ON attendance
FOR EACH ROW
BEGIN
    DECLARE v_status VARCHAR(10);
    SET v_status = NEW.status;
    CALL sp_validate_attendance(NEW.emp_id, NEW.att_date, NEW.check_in, NEW.check_out, v_status);
    SET NEW.status = v_status;
END$$

CREATE TRIGGER trg_attendance_bu BEFORE UPDATE ON attendance
FOR EACH ROW
BEGIN
    DECLARE v_status VARCHAR(10);
    SET v_status = NEW.status;
    CALL sp_validate_attendance(NEW.emp_id, NEW.att_date, NEW.check_in, NEW.check_out, v_status);
    SET NEW.status = v_status;
END$$

CREATE TRIGGER trg_leave_bi BEFORE INSERT ON leave_request
FOR EACH ROW
BEGIN
    CALL sp_validate_leave(0, NEW.emp_id, NEW.start_date, NEW.end_date, NEW.status, NEW.approved_by);
END$$

CREATE TRIGGER trg_leave_bu BEFORE UPDATE ON leave_request
FOR EACH ROW
BEGIN
    CALL sp_validate_leave(OLD.leave_id, NEW.emp_id, NEW.start_date, NEW.end_date, NEW.status, NEW.approved_by);
END$$

-- audit trail for money-related tables
CREATE TRIGGER trg_salary_ai AFTER INSERT ON salary
FOR EACH ROW
BEGIN
    INSERT INTO audit_log (table_name, action, record_id, details, changed_by)
    VALUES ('salary', 'INSERT', NEW.salary_id,
            CONCAT('emp_id=', NEW.emp_id, ' basic=', NEW.basic_salary, ' hra=', NEW.hra,
                   ' allowances=', NEW.allowances, ' from=', NEW.effective_from),
            USER());
END$$

CREATE TRIGGER trg_payroll_au AFTER UPDATE ON payroll
FOR EACH ROW
BEGIN
    INSERT INTO audit_log (table_name, action, record_id, details, changed_by)
    VALUES ('payroll', 'UPDATE', NEW.payroll_id,
            CONCAT('net_pay ', OLD.net_pay, ' -> ', NEW.net_pay), USER());
END$$

CREATE TRIGGER trg_payroll_ad AFTER DELETE ON payroll
FOR EACH ROW
BEGIN
    INSERT INTO audit_log (table_name, action, record_id, details, changed_by)
    VALUES ('payroll', 'DELETE', OLD.payroll_id,
            CONCAT('emp_id=', OLD.emp_id, ' period=', OLD.pay_year, '-', OLD.pay_month,
                   ' net_pay=', OLD.net_pay), USER());
END$$

DELIMITER ;
~~~~

---

## 5. `sql/03_sample_data.sql`

~~~~sql
-- =====================================================================
-- PHASE 2 : Sample data  (GENERATED by tools/generate_sample_data.py)
-- 12 employees / 4 departments / attendance for every weekday Aug-Oct 2026
-- All rows pass through the Phase 2 triggers, so the data is validated.
-- =====================================================================
USE payroll_db;

INSERT INTO department (dept_name) VALUES ('HR'), ('Engineering'), ('Finance'), ('Sales');

INSERT INTO employee (emp_id, emp_code, full_name, email, phone, dept_id, designation, join_date) VALUES
(1, 'EMP001', 'Neha Sharma', 'neha.sharma@technova.example', '9811234567', (SELECT dept_id FROM department WHERE dept_name = 'HR'), 'HR Manager', '2019-03-11'),
(2, 'EMP002', 'Rohit Verma', 'rohit.verma@technova.example', '9812469134', (SELECT dept_id FROM department WHERE dept_name = 'HR'), 'HR Executive', '2022-06-20'),
(3, 'EMP003', 'Ananya Iyer', 'ananya.iyer@technova.example', '9813703701', (SELECT dept_id FROM department WHERE dept_name = 'Engineering'), 'Senior Software Engineer', '2020-01-13'),
(4, 'EMP004', 'Karan Mehta', 'karan.mehta@technova.example', '9814938268', (SELECT dept_id FROM department WHERE dept_name = 'Engineering'), 'Software Engineer', '2023-02-06'),
(5, 'EMP005', 'Priya Nair', 'priya.nair@technova.example', '9816172835', (SELECT dept_id FROM department WHERE dept_name = 'Engineering'), 'QA Engineer', '2022-09-12'),
(6, 'EMP006', 'Arjun Singh', 'arjun.singh@technova.example', '9817407402', (SELECT dept_id FROM department WHERE dept_name = 'Engineering'), 'Tech Lead', '2018-07-02'),
(7, 'EMP007', 'Sneha Kulkarni', 'sneha.kulkarni@technova.example', '9818641969', (SELECT dept_id FROM department WHERE dept_name = 'Finance'), 'Accountant', '2021-04-05'),
(8, 'EMP008', 'Vikram Rao', 'vikram.rao@technova.example', '9819876536', (SELECT dept_id FROM department WHERE dept_name = 'Finance'), 'Finance Manager', '2017-11-20'),
(9, 'EMP009', 'Meera Joshi', 'meera.joshi@technova.example', '9821111103', (SELECT dept_id FROM department WHERE dept_name = 'Sales'), 'Sales Executive', '2024-01-08'),
(10, 'EMP010', 'Rahul Gupta', 'rahul.gupta@technova.example', '9822345670', (SELECT dept_id FROM department WHERE dept_name = 'Sales'), 'Account Manager', '2021-08-16'),
(11, 'EMP011', 'Divya Menon', 'divya.menon@technova.example', '9823580237', (SELECT dept_id FROM department WHERE dept_name = 'Engineering'), 'UI/UX Designer', '2023-10-09'),
(12, 'EMP012', 'Aditya Kapoor', 'aditya.kapoor@technova.example', '9824814804', (SELECT dept_id FROM department WHERE dept_name = 'Engineering'), 'DevOps Engineer', '2024-05-13');

-- salary structures (employee 4 has a revision effective 2026-10-01)
INSERT INTO salary (emp_id, basic_salary, hra, allowances, effective_from, effective_to) VALUES
(1, 90000.00, 36000.00, 12000.00, '2019-03-11', NULL),
(2, 38000.00, 15200.00, 4000.00, '2022-06-20', NULL),
(3, 95000.00, 38000.00, 15000.00, '2020-01-13', NULL),
(4, 60000.00, 24000.00, 8000.00, '2023-02-06', '2026-09-30'),
(5, 52000.00, 20800.00, 6000.00, '2022-09-12', NULL),
(6, 110000.00, 44000.00, 20000.00, '2018-07-02', NULL),
(7, 48000.00, 19200.00, 5000.00, '2021-04-05', NULL),
(8, 85000.00, 34000.00, 12000.00, '2017-11-20', NULL),
(9, 35000.00, 14000.00, 5000.00, '2024-01-08', NULL),
(10, 65000.00, 26000.00, 9000.00, '2021-08-16', NULL),
(11, 55000.00, 22000.00, 6000.00, '2023-10-09', NULL),
(12, 72000.00, 28800.00, 10000.00, '2024-05-13', NULL),
(4, 66000.00, 26400.00, 9000.00, '2026-10-01', NULL);

-- leave requests (loaded BEFORE attendance so ON_LEAVE rows can be validated)
INSERT INTO leave_request (emp_id, leave_type, start_date, end_date, status, reason, applied_on, approved_by) VALUES
(3, 'CASUAL', '2026-08-12', '2026-08-13', 'APPROVED', 'Family function', '2026-08-05', 1),
(4, 'SICK', '2026-09-07', '2026-09-09', 'APPROVED', 'Viral fever', '2026-09-07', 1),
(5, 'EARNED', '2026-10-12', '2026-10-16', 'APPROVED', 'Vacation', '2026-09-28', 1),
(6, 'UNPAID', '2026-09-21', '2026-09-22', 'APPROVED', 'Personal work', '2026-09-14', 1),
(7, 'SICK', '2026-08-24', '2026-08-25', 'APPROVED', 'Dental surgery', '2026-08-24', 8),
(9, 'CASUAL', '2026-10-26', '2026-10-26', 'APPROVED', 'Bank work', '2026-10-20', 1),
(10, 'CASUAL', '2026-09-28', '2026-09-28', 'PENDING', 'Relative visiting', '2026-09-25', NULL),
(8, 'EARNED', '2026-10-05', '2026-10-06', 'REJECTED', 'Peak quarter-end work', '2026-10-01', 1),
(12, 'CASUAL', '2026-11-02', '2026-11-03', 'PENDING', 'Wedding', '2026-10-28', NULL);

-- attendance: one INSERT per employee per month
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(1, '2026-08-03', '09:12:00', '18:35:00', 'PRESENT'),
(1, '2026-08-04', '08:46:00', '17:58:00', 'PRESENT'),
(1, '2026-08-05', '10:10:00', '19:05:00', 'LATE'),
(1, '2026-08-06', '09:16:00', '18:40:00', 'PRESENT'),
(1, '2026-08-07', '10:20:00', '19:19:00', 'LATE'),
(1, '2026-08-10', '09:29:00', '18:45:00', 'PRESENT'),
(1, '2026-08-11', '08:40:00', '18:48:00', 'PRESENT'),
(1, '2026-08-12', '08:58:00', '19:14:00', 'PRESENT'),
(1, '2026-08-13', '08:40:00', '19:14:00', 'PRESENT'),
(1, '2026-08-14', '10:02:00', '19:13:00', 'LATE'),
(1, '2026-08-17', '09:05:00', '18:02:00', 'PRESENT'),
(1, '2026-08-18', '09:02:00', '19:13:00', 'PRESENT'),
(1, '2026-08-19', '09:27:00', '18:35:00', 'PRESENT'),
(1, '2026-08-20', '09:26:00', '18:13:00', 'PRESENT'),
(1, '2026-08-21', '09:14:00', '18:07:00', 'PRESENT'),
(1, '2026-08-24', '08:49:00', '18:52:00', 'PRESENT'),
(1, '2026-08-25', '09:16:00', '18:09:00', 'PRESENT'),
(1, '2026-08-26', '09:25:00', '18:17:00', 'PRESENT'),
(1, '2026-08-27', '09:07:00', '17:41:00', 'PRESENT'),
(1, '2026-08-28', '09:17:00', '18:40:00', 'PRESENT'),
(1, '2026-08-31', '08:47:00', '18:24:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(1, '2026-09-01', '09:28:00', '18:46:00', 'PRESENT'),
(1, '2026-09-02', '09:56:00', '19:28:00', 'LATE'),
(1, '2026-09-03', '09:06:00', '18:42:00', 'PRESENT'),
(1, '2026-09-04', '09:15:00', '13:16:00', 'HALF_DAY'),
(1, '2026-09-07', '08:41:00', '18:43:00', 'PRESENT'),
(1, '2026-09-08', '08:48:00', '19:14:00', 'PRESENT'),
(1, '2026-09-09', '09:25:00', '18:36:00', 'PRESENT'),
(1, '2026-09-10', '09:37:00', '19:15:00', 'LATE'),
(1, '2026-09-11', '09:10:00', '17:48:00', 'PRESENT'),
(1, '2026-09-14', '08:54:00', '17:45:00', 'PRESENT'),
(1, '2026-09-15', '09:09:00', '18:56:00', 'PRESENT'),
(1, '2026-09-16', '09:14:00', '18:02:00', 'PRESENT'),
(1, '2026-09-17', '09:22:00', '18:09:00', 'PRESENT'),
(1, '2026-09-18', '09:21:00', '18:34:00', 'PRESENT'),
(1, '2026-09-21', '09:05:00', '18:25:00', 'PRESENT'),
(1, '2026-09-22', '08:57:00', '17:31:00', 'PRESENT'),
(1, '2026-09-23', '09:21:00', '18:46:00', 'PRESENT'),
(1, '2026-09-24', NULL, NULL, 'ABSENT'),
(1, '2026-09-25', '10:02:00', '18:53:00', 'LATE'),
(1, '2026-09-28', '09:08:00', '13:22:00', 'HALF_DAY'),
(1, '2026-09-29', '09:12:00', '19:08:00', 'PRESENT'),
(1, '2026-09-30', '10:22:00', '18:57:00', 'LATE');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(1, '2026-10-01', '08:42:00', '18:07:00', 'PRESENT'),
(1, '2026-10-02', '08:46:00', '18:26:00', 'PRESENT'),
(1, '2026-10-05', '09:12:00', '18:03:00', 'PRESENT'),
(1, '2026-10-06', '08:51:00', '18:24:00', 'PRESENT'),
(1, '2026-10-07', '10:01:00', '19:30:00', 'LATE'),
(1, '2026-10-08', '08:57:00', '18:33:00', 'PRESENT'),
(1, '2026-10-09', '08:52:00', '19:05:00', 'PRESENT'),
(1, '2026-10-12', '09:40:00', '18:58:00', 'LATE'),
(1, '2026-10-13', '09:02:00', '13:00:00', 'HALF_DAY'),
(1, '2026-10-14', '09:14:00', '17:40:00', 'PRESENT'),
(1, '2026-10-15', '08:52:00', '18:01:00', 'PRESENT'),
(1, '2026-10-16', '08:42:00', '19:06:00', 'PRESENT'),
(1, '2026-10-19', '08:57:00', '18:55:00', 'PRESENT'),
(1, '2026-10-20', '09:02:00', '17:49:00', 'PRESENT'),
(1, '2026-10-21', '09:22:00', '18:44:00', 'PRESENT'),
(1, '2026-10-22', '09:11:00', '18:58:00', 'PRESENT'),
(1, '2026-10-23', '08:48:00', '18:39:00', 'PRESENT'),
(1, '2026-10-26', '09:17:00', '17:46:00', 'PRESENT'),
(1, '2026-10-27', NULL, NULL, 'ABSENT'),
(1, '2026-10-28', '10:03:00', '18:48:00', 'LATE'),
(1, '2026-10-29', '09:22:00', '17:50:00', 'PRESENT'),
(1, '2026-10-30', '09:25:00', '13:25:00', 'HALF_DAY');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(2, '2026-08-03', '09:09:00', '13:16:00', 'HALF_DAY'),
(2, '2026-08-04', '08:49:00', '18:36:00', 'PRESENT'),
(2, '2026-08-05', '09:55:00', '18:30:00', 'LATE'),
(2, '2026-08-06', NULL, NULL, 'ABSENT'),
(2, '2026-08-07', '08:44:00', '17:36:00', 'PRESENT'),
(2, '2026-08-10', '10:12:00', '18:52:00', 'LATE'),
(2, '2026-08-11', '09:00:00', '13:00:00', 'HALF_DAY'),
(2, '2026-08-12', '09:00:00', '18:57:00', 'PRESENT'),
(2, '2026-08-13', '09:00:00', '17:45:00', 'PRESENT'),
(2, '2026-08-14', '09:09:00', '18:43:00', 'PRESENT'),
(2, '2026-08-17', '08:50:00', '17:49:00', 'PRESENT'),
(2, '2026-08-18', '08:53:00', '18:25:00', 'PRESENT'),
(2, '2026-08-19', '09:09:00', '18:46:00', 'PRESENT'),
(2, '2026-08-20', '09:25:00', '17:38:00', 'PRESENT'),
(2, '2026-08-21', '08:42:00', '17:55:00', 'PRESENT'),
(2, '2026-08-24', '08:51:00', '17:35:00', 'PRESENT'),
(2, '2026-08-25', '08:43:00', '18:27:00', 'PRESENT'),
(2, '2026-08-26', '10:12:00', '18:42:00', 'LATE'),
(2, '2026-08-27', '09:23:00', '17:32:00', 'PRESENT'),
(2, '2026-08-28', '09:13:00', '17:57:00', 'PRESENT'),
(2, '2026-08-31', '09:13:00', '17:47:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(2, '2026-09-01', '08:51:00', '18:19:00', 'PRESENT'),
(2, '2026-09-02', '09:14:00', '18:23:00', 'PRESENT'),
(2, '2026-09-03', '09:55:00', '18:49:00', 'LATE'),
(2, '2026-09-04', '08:51:00', '18:03:00', 'PRESENT'),
(2, '2026-09-07', '09:29:00', '19:14:00', 'PRESENT'),
(2, '2026-09-08', '09:09:00', '17:52:00', 'PRESENT'),
(2, '2026-09-09', '09:10:00', '18:26:00', 'PRESENT'),
(2, '2026-09-10', '09:13:00', '19:11:00', 'PRESENT'),
(2, '2026-09-11', '08:46:00', '17:57:00', 'PRESENT'),
(2, '2026-09-14', '08:45:00', '18:28:00', 'PRESENT'),
(2, '2026-09-15', '09:06:00', '18:39:00', 'PRESENT'),
(2, '2026-09-16', '09:22:00', '17:53:00', 'PRESENT'),
(2, '2026-09-17', NULL, NULL, 'ABSENT'),
(2, '2026-09-18', '08:50:00', '18:15:00', 'PRESENT'),
(2, '2026-09-21', '09:16:00', '19:11:00', 'PRESENT'),
(2, '2026-09-22', '08:47:00', '18:49:00', 'PRESENT'),
(2, '2026-09-23', '09:15:00', '19:06:00', 'PRESENT'),
(2, '2026-09-24', '08:53:00', '18:42:00', 'PRESENT'),
(2, '2026-09-25', '08:57:00', '18:55:00', 'PRESENT'),
(2, '2026-09-28', '08:46:00', '19:10:00', 'PRESENT'),
(2, '2026-09-29', '09:07:00', '17:51:00', 'PRESENT'),
(2, '2026-09-30', '08:43:00', '19:07:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(2, '2026-10-01', '08:51:00', '18:52:00', 'PRESENT'),
(2, '2026-10-02', '09:12:00', '18:10:00', 'PRESENT'),
(2, '2026-10-05', '08:44:00', '18:07:00', 'PRESENT'),
(2, '2026-10-06', '09:05:00', '13:08:00', 'HALF_DAY'),
(2, '2026-10-07', '08:40:00', '18:22:00', 'PRESENT'),
(2, '2026-10-08', '10:20:00', '18:46:00', 'LATE'),
(2, '2026-10-09', '08:40:00', '17:37:00', 'PRESENT'),
(2, '2026-10-12', '08:41:00', '18:09:00', 'PRESENT'),
(2, '2026-10-13', '09:23:00', '18:41:00', 'PRESENT'),
(2, '2026-10-14', '09:02:00', '18:10:00', 'PRESENT'),
(2, '2026-10-15', '09:18:00', '18:50:00', 'PRESENT'),
(2, '2026-10-16', '09:19:00', '17:34:00', 'PRESENT'),
(2, '2026-10-19', '09:10:00', '13:19:00', 'HALF_DAY'),
(2, '2026-10-20', '09:09:00', '18:24:00', 'PRESENT'),
(2, '2026-10-21', '09:18:00', '17:37:00', 'PRESENT'),
(2, '2026-10-22', '09:12:00', '18:57:00', 'PRESENT'),
(2, '2026-10-23', '08:58:00', '17:54:00', 'PRESENT'),
(2, '2026-10-26', '09:02:00', '17:37:00', 'PRESENT'),
(2, '2026-10-27', '09:07:00', '17:33:00', 'PRESENT'),
(2, '2026-10-28', '09:01:00', '18:07:00', 'PRESENT'),
(2, '2026-10-29', '09:29:00', '19:12:00', 'PRESENT'),
(2, '2026-10-30', '09:09:00', '13:24:00', 'HALF_DAY');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(3, '2026-08-03', '09:17:00', '17:32:00', 'PRESENT'),
(3, '2026-08-04', '09:01:00', '17:55:00', 'PRESENT'),
(3, '2026-08-05', '09:26:00', '17:44:00', 'PRESENT'),
(3, '2026-08-06', '08:47:00', '17:45:00', 'PRESENT'),
(3, '2026-08-07', '09:13:00', '18:15:00', 'PRESENT'),
(3, '2026-08-10', '09:21:00', '18:08:00', 'PRESENT'),
(3, '2026-08-11', '09:17:00', '17:46:00', 'PRESENT'),
(3, '2026-08-12', NULL, NULL, 'ON_LEAVE'),
(3, '2026-08-13', NULL, NULL, 'ON_LEAVE'),
(3, '2026-08-14', '09:04:00', '18:18:00', 'PRESENT'),
(3, '2026-08-17', '09:06:00', '18:54:00', 'PRESENT'),
(3, '2026-08-18', '08:48:00', '17:53:00', 'PRESENT'),
(3, '2026-08-19', '09:22:00', '19:01:00', 'PRESENT'),
(3, '2026-08-20', '09:21:00', '13:17:00', 'HALF_DAY'),
(3, '2026-08-21', '08:56:00', '19:10:00', 'PRESENT'),
(3, '2026-08-24', '08:41:00', '17:32:00', 'PRESENT'),
(3, '2026-08-25', '09:10:00', '18:23:00', 'PRESENT'),
(3, '2026-08-26', '09:00:00', '17:47:00', 'PRESENT'),
(3, '2026-08-27', NULL, NULL, 'ABSENT'),
(3, '2026-08-28', '08:51:00', '18:40:00', 'PRESENT'),
(3, '2026-08-31', '09:12:00', '19:14:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(3, '2026-09-01', '09:20:00', '18:36:00', 'PRESENT'),
(3, '2026-09-02', '09:00:00', '17:37:00', 'PRESENT'),
(3, '2026-09-03', '08:40:00', '18:50:00', 'PRESENT'),
(3, '2026-09-04', '09:05:00', '17:33:00', 'PRESENT'),
(3, '2026-09-07', '09:11:00', '18:02:00', 'PRESENT'),
(3, '2026-09-08', '10:18:00', '19:27:00', 'LATE'),
(3, '2026-09-09', '10:16:00', '18:53:00', 'LATE'),
(3, '2026-09-10', NULL, NULL, 'ABSENT'),
(3, '2026-09-11', '08:57:00', '18:13:00', 'PRESENT'),
(3, '2026-09-14', '09:54:00', '18:52:00', 'LATE'),
(3, '2026-09-15', '09:09:00', '18:40:00', 'PRESENT'),
(3, '2026-09-16', '10:21:00', '19:13:00', 'LATE'),
(3, '2026-09-17', '08:52:00', '17:50:00', 'PRESENT'),
(3, '2026-09-18', '08:49:00', '18:32:00', 'PRESENT'),
(3, '2026-09-21', '09:53:00', '19:22:00', 'LATE'),
(3, '2026-09-22', NULL, NULL, 'ABSENT'),
(3, '2026-09-23', '09:06:00', '19:11:00', 'PRESENT'),
(3, '2026-09-24', '08:51:00', '17:40:00', 'PRESENT'),
(3, '2026-09-25', '09:14:00', '19:03:00', 'PRESENT'),
(3, '2026-09-28', '09:25:00', '19:04:00', 'PRESENT'),
(3, '2026-09-29', '08:41:00', '18:38:00', 'PRESENT'),
(3, '2026-09-30', '09:24:00', '18:44:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(3, '2026-10-01', '08:42:00', '18:20:00', 'PRESENT'),
(3, '2026-10-02', '09:13:00', '19:13:00', 'PRESENT'),
(3, '2026-10-05', '08:50:00', '18:35:00', 'PRESENT'),
(3, '2026-10-06', '08:49:00', '19:03:00', 'PRESENT'),
(3, '2026-10-07', '09:15:00', '18:03:00', 'PRESENT'),
(3, '2026-10-08', '09:27:00', '18:45:00', 'PRESENT'),
(3, '2026-10-09', '08:52:00', '17:50:00', 'PRESENT'),
(3, '2026-10-12', '09:49:00', '19:04:00', 'LATE'),
(3, '2026-10-13', '08:48:00', '18:19:00', 'PRESENT'),
(3, '2026-10-14', '09:27:00', '18:50:00', 'PRESENT'),
(3, '2026-10-15', '09:18:00', '18:52:00', 'PRESENT'),
(3, '2026-10-16', '09:07:00', '18:15:00', 'PRESENT'),
(3, '2026-10-19', '10:20:00', '19:26:00', 'LATE'),
(3, '2026-10-20', '08:55:00', '18:16:00', 'PRESENT'),
(3, '2026-10-21', '08:51:00', '18:10:00', 'PRESENT'),
(3, '2026-10-22', '08:50:00', '17:33:00', 'PRESENT'),
(3, '2026-10-23', '10:03:00', '19:12:00', 'LATE'),
(3, '2026-10-26', '10:12:00', '19:19:00', 'LATE'),
(3, '2026-10-27', '09:03:00', '17:38:00', 'PRESENT'),
(3, '2026-10-28', '08:53:00', '18:38:00', 'PRESENT'),
(3, '2026-10-29', '09:19:00', '18:01:00', 'PRESENT'),
(3, '2026-10-30', '09:00:00', '18:32:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(4, '2026-08-03', '09:26:00', '17:39:00', 'PRESENT'),
(4, '2026-08-04', '09:19:00', '18:08:00', 'PRESENT'),
(4, '2026-08-05', '09:02:00', '18:30:00', 'PRESENT'),
(4, '2026-08-06', '09:03:00', '13:17:00', 'HALF_DAY'),
(4, '2026-08-07', '09:02:00', '18:57:00', 'PRESENT'),
(4, '2026-08-10', '10:08:00', '18:52:00', 'LATE'),
(4, '2026-08-11', '09:29:00', '17:41:00', 'PRESENT'),
(4, '2026-08-12', '10:20:00', '18:49:00', 'LATE'),
(4, '2026-08-13', '09:22:00', '17:58:00', 'PRESENT'),
(4, '2026-08-14', '09:07:00', '18:34:00', 'PRESENT'),
(4, '2026-08-17', '09:00:00', '19:02:00', 'PRESENT'),
(4, '2026-08-18', '09:11:00', '18:21:00', 'PRESENT'),
(4, '2026-08-19', '08:52:00', '19:13:00', 'PRESENT'),
(4, '2026-08-20', '09:24:00', '18:14:00', 'PRESENT'),
(4, '2026-08-21', '09:02:00', '18:22:00', 'PRESENT'),
(4, '2026-08-24', '10:08:00', '18:54:00', 'LATE'),
(4, '2026-08-25', '09:08:00', '19:05:00', 'PRESENT'),
(4, '2026-08-26', '09:27:00', '17:46:00', 'PRESENT'),
(4, '2026-08-27', '09:01:00', '17:45:00', 'PRESENT'),
(4, '2026-08-28', '09:08:00', '18:03:00', 'PRESENT'),
(4, '2026-08-31', '09:20:00', '18:04:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(4, '2026-09-01', '08:49:00', '18:41:00', 'PRESENT'),
(4, '2026-09-02', '08:57:00', '18:07:00', 'PRESENT'),
(4, '2026-09-03', '09:20:00', '18:21:00', 'PRESENT'),
(4, '2026-09-04', '09:15:00', '19:01:00', 'PRESENT'),
(4, '2026-09-07', NULL, NULL, 'ON_LEAVE'),
(4, '2026-09-08', NULL, NULL, 'ON_LEAVE'),
(4, '2026-09-09', NULL, NULL, 'ON_LEAVE'),
(4, '2026-09-10', '09:06:00', '18:13:00', 'PRESENT'),
(4, '2026-09-11', '09:29:00', '18:33:00', 'PRESENT'),
(4, '2026-09-14', '09:20:00', '13:30:00', 'HALF_DAY'),
(4, '2026-09-15', '10:19:00', '19:04:00', 'LATE'),
(4, '2026-09-16', '09:07:00', '18:15:00', 'PRESENT'),
(4, '2026-09-17', '08:43:00', '18:21:00', 'PRESENT'),
(4, '2026-09-18', '08:40:00', '18:04:00', 'PRESENT'),
(4, '2026-09-21', '08:56:00', '17:46:00', 'PRESENT'),
(4, '2026-09-22', '09:21:00', '18:48:00', 'PRESENT'),
(4, '2026-09-23', '09:29:00', '19:12:00', 'PRESENT'),
(4, '2026-09-24', '09:10:00', '18:13:00', 'PRESENT'),
(4, '2026-09-25', '09:28:00', '17:58:00', 'PRESENT'),
(4, '2026-09-28', '09:22:00', '18:04:00', 'PRESENT'),
(4, '2026-09-29', '09:29:00', '17:56:00', 'PRESENT'),
(4, '2026-09-30', '09:12:00', '18:05:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(4, '2026-10-01', '09:03:00', '17:40:00', 'PRESENT'),
(4, '2026-10-02', '08:52:00', '18:38:00', 'PRESENT'),
(4, '2026-10-05', '08:46:00', '17:49:00', 'PRESENT'),
(4, '2026-10-06', '08:54:00', '18:29:00', 'PRESENT'),
(4, '2026-10-07', '09:23:00', '17:51:00', 'PRESENT'),
(4, '2026-10-08', '08:45:00', '18:42:00', 'PRESENT'),
(4, '2026-10-09', '09:13:00', '18:57:00', 'PRESENT'),
(4, '2026-10-12', '08:48:00', '17:43:00', 'PRESENT'),
(4, '2026-10-13', '09:06:00', '17:35:00', 'PRESENT'),
(4, '2026-10-14', '09:26:00', '18:35:00', 'PRESENT'),
(4, '2026-10-15', '09:20:00', '18:28:00', 'PRESENT'),
(4, '2026-10-16', '09:22:00', '18:13:00', 'PRESENT'),
(4, '2026-10-19', '09:00:00', '18:47:00', 'PRESENT'),
(4, '2026-10-20', '09:11:00', '18:11:00', 'PRESENT'),
(4, '2026-10-21', '09:33:00', '19:11:00', 'LATE'),
(4, '2026-10-22', '08:41:00', '18:31:00', 'PRESENT'),
(4, '2026-10-23', '09:47:00', '19:23:00', 'LATE'),
(4, '2026-10-26', '08:52:00', '18:17:00', 'PRESENT'),
(4, '2026-10-27', '09:26:00', '18:21:00', 'PRESENT'),
(4, '2026-10-28', '09:17:00', '17:36:00', 'PRESENT'),
(4, '2026-10-29', '09:35:00', '19:16:00', 'LATE'),
(4, '2026-10-30', '09:22:00', '18:35:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(5, '2026-08-03', '09:29:00', '18:08:00', 'PRESENT'),
(5, '2026-08-04', '09:09:00', '17:35:00', 'PRESENT'),
(5, '2026-08-05', '10:04:00', '19:08:00', 'LATE'),
(5, '2026-08-06', '09:00:00', '18:54:00', 'PRESENT'),
(5, '2026-08-07', '08:51:00', '17:39:00', 'PRESENT'),
(5, '2026-08-10', '09:17:00', '18:21:00', 'PRESENT'),
(5, '2026-08-11', '08:56:00', '18:37:00', 'PRESENT'),
(5, '2026-08-12', '09:04:00', '18:50:00', 'PRESENT'),
(5, '2026-08-13', '09:18:00', '17:57:00', 'PRESENT'),
(5, '2026-08-14', '08:55:00', '17:56:00', 'PRESENT'),
(5, '2026-08-17', '09:13:00', '17:46:00', 'PRESENT'),
(5, '2026-08-18', '08:57:00', '19:09:00', 'PRESENT'),
(5, '2026-08-19', '10:02:00', '18:38:00', 'LATE'),
(5, '2026-08-20', '09:00:00', '18:16:00', 'PRESENT'),
(5, '2026-08-21', '09:02:00', '18:04:00', 'PRESENT'),
(5, '2026-08-24', '09:14:00', '17:54:00', 'PRESENT'),
(5, '2026-08-25', '09:15:00', '19:00:00', 'PRESENT'),
(5, '2026-08-26', '09:13:00', '17:39:00', 'PRESENT'),
(5, '2026-08-27', '09:22:00', '18:43:00', 'PRESENT'),
(5, '2026-08-28', '09:22:00', '17:34:00', 'PRESENT'),
(5, '2026-08-31', '08:59:00', '19:14:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(5, '2026-09-01', '08:57:00', '18:39:00', 'PRESENT'),
(5, '2026-09-02', '08:48:00', '18:28:00', 'PRESENT'),
(5, '2026-09-03', '09:24:00', '17:36:00', 'PRESENT'),
(5, '2026-09-04', '09:23:00', '17:49:00', 'PRESENT'),
(5, '2026-09-07', '09:19:00', '18:32:00', 'PRESENT'),
(5, '2026-09-08', '09:00:00', '13:09:00', 'HALF_DAY'),
(5, '2026-09-09', '09:03:00', '18:39:00', 'PRESENT'),
(5, '2026-09-10', '09:23:00', '19:05:00', 'PRESENT'),
(5, '2026-09-11', '09:00:00', '17:48:00', 'PRESENT'),
(5, '2026-09-14', '08:42:00', '18:30:00', 'PRESENT'),
(5, '2026-09-15', '08:46:00', '18:15:00', 'PRESENT'),
(5, '2026-09-16', '09:25:00', '18:59:00', 'PRESENT'),
(5, '2026-09-17', '09:47:00', '18:51:00', 'LATE'),
(5, '2026-09-18', '08:50:00', '18:34:00', 'PRESENT'),
(5, '2026-09-21', '08:45:00', '18:24:00', 'PRESENT'),
(5, '2026-09-22', '08:52:00', '17:51:00', 'PRESENT'),
(5, '2026-09-23', '09:22:00', '18:33:00', 'PRESENT'),
(5, '2026-09-24', '08:50:00', '18:38:00', 'PRESENT'),
(5, '2026-09-25', '09:03:00', '18:16:00', 'PRESENT'),
(5, '2026-09-28', '09:03:00', '19:00:00', 'PRESENT'),
(5, '2026-09-29', '08:59:00', '18:50:00', 'PRESENT'),
(5, '2026-09-30', '09:15:00', '18:47:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(5, '2026-10-01', '08:53:00', '19:04:00', 'PRESENT'),
(5, '2026-10-02', '09:28:00', '17:40:00', 'PRESENT'),
(5, '2026-10-05', '09:23:00', '18:49:00', 'PRESENT'),
(5, '2026-10-06', '08:47:00', '17:52:00', 'PRESENT'),
(5, '2026-10-07', '09:07:00', '17:54:00', 'PRESENT'),
(5, '2026-10-08', '09:58:00', '18:31:00', 'LATE'),
(5, '2026-10-09', '08:49:00', '18:52:00', 'PRESENT'),
(5, '2026-10-12', NULL, NULL, 'ON_LEAVE'),
(5, '2026-10-13', NULL, NULL, 'ON_LEAVE'),
(5, '2026-10-14', NULL, NULL, 'ON_LEAVE'),
(5, '2026-10-15', NULL, NULL, 'ON_LEAVE'),
(5, '2026-10-16', NULL, NULL, 'ON_LEAVE'),
(5, '2026-10-19', '10:11:00', '19:20:00', 'LATE'),
(5, '2026-10-20', '09:27:00', '18:16:00', 'PRESENT'),
(5, '2026-10-21', '09:10:00', '18:36:00', 'PRESENT'),
(5, '2026-10-22', '08:57:00', '18:15:00', 'PRESENT'),
(5, '2026-10-23', '08:48:00', '17:43:00', 'PRESENT'),
(5, '2026-10-26', '09:15:00', '17:58:00', 'PRESENT'),
(5, '2026-10-27', NULL, NULL, 'ABSENT'),
(5, '2026-10-28', '09:18:00', '18:51:00', 'PRESENT'),
(5, '2026-10-29', '09:24:00', '18:55:00', 'PRESENT'),
(5, '2026-10-30', '09:28:00', '18:02:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(6, '2026-08-03', NULL, NULL, 'ABSENT'),
(6, '2026-08-04', '09:09:00', '18:14:00', 'PRESENT'),
(6, '2026-08-05', '09:13:00', '19:15:00', 'PRESENT'),
(6, '2026-08-06', '08:46:00', '19:14:00', 'PRESENT'),
(6, '2026-08-07', '08:42:00', '17:40:00', 'PRESENT'),
(6, '2026-08-10', '08:44:00', '18:37:00', 'PRESENT'),
(6, '2026-08-11', '09:18:00', '13:03:00', 'HALF_DAY'),
(6, '2026-08-12', '09:21:00', '19:12:00', 'PRESENT'),
(6, '2026-08-13', '09:09:00', '18:48:00', 'PRESENT'),
(6, '2026-08-14', '08:41:00', '17:49:00', 'PRESENT'),
(6, '2026-08-17', '09:39:00', '18:31:00', 'LATE'),
(6, '2026-08-18', '08:45:00', '17:51:00', 'PRESENT'),
(6, '2026-08-19', '08:56:00', '17:32:00', 'PRESENT'),
(6, '2026-08-20', '09:13:00', '17:34:00', 'PRESENT'),
(6, '2026-08-21', '09:13:00', '17:45:00', 'PRESENT'),
(6, '2026-08-24', '09:01:00', '19:01:00', 'PRESENT'),
(6, '2026-08-25', '09:10:00', '18:00:00', 'PRESENT'),
(6, '2026-08-26', '09:09:00', '18:58:00', 'PRESENT'),
(6, '2026-08-27', '08:55:00', '18:35:00', 'PRESENT'),
(6, '2026-08-28', '09:51:00', '18:56:00', 'LATE'),
(6, '2026-08-31', '08:55:00', '18:46:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(6, '2026-09-01', '08:52:00', '19:08:00', 'PRESENT'),
(6, '2026-09-02', '09:10:00', '18:45:00', 'PRESENT'),
(6, '2026-09-03', '09:13:00', '17:32:00', 'PRESENT'),
(6, '2026-09-04', '08:53:00', '18:19:00', 'PRESENT'),
(6, '2026-09-07', '09:13:00', '18:29:00', 'PRESENT'),
(6, '2026-09-08', '08:58:00', '18:00:00', 'PRESENT'),
(6, '2026-09-09', '09:51:00', '18:47:00', 'LATE'),
(6, '2026-09-10', '09:27:00', '18:44:00', 'PRESENT'),
(6, '2026-09-11', '09:18:00', '18:36:00', 'PRESENT'),
(6, '2026-09-14', '09:13:00', '17:45:00', 'PRESENT'),
(6, '2026-09-15', '08:53:00', '18:45:00', 'PRESENT'),
(6, '2026-09-16', '08:50:00', '18:28:00', 'PRESENT'),
(6, '2026-09-17', '08:47:00', '19:12:00', 'PRESENT'),
(6, '2026-09-18', '09:06:00', '18:21:00', 'PRESENT'),
(6, '2026-09-21', NULL, NULL, 'ON_LEAVE'),
(6, '2026-09-22', NULL, NULL, 'ON_LEAVE'),
(6, '2026-09-23', '08:57:00', '17:42:00', 'PRESENT'),
(6, '2026-09-24', '09:28:00', '19:12:00', 'PRESENT'),
(6, '2026-09-25', '08:57:00', '18:17:00', 'PRESENT'),
(6, '2026-09-28', '08:50:00', '17:34:00', 'PRESENT'),
(6, '2026-09-29', '09:20:00', '19:12:00', 'PRESENT'),
(6, '2026-09-30', '08:47:00', '18:27:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(6, '2026-10-01', '08:42:00', '18:15:00', 'PRESENT'),
(6, '2026-10-02', NULL, NULL, 'ABSENT'),
(6, '2026-10-05', '09:12:00', '17:59:00', 'PRESENT'),
(6, '2026-10-06', '10:03:00', '19:10:00', 'LATE'),
(6, '2026-10-07', '09:06:00', '13:20:00', 'HALF_DAY'),
(6, '2026-10-08', '09:10:00', '17:36:00', 'PRESENT'),
(6, '2026-10-09', '08:50:00', '18:53:00', 'PRESENT'),
(6, '2026-10-12', '08:53:00', '17:30:00', 'PRESENT'),
(6, '2026-10-13', '09:21:00', '17:35:00', 'PRESENT'),
(6, '2026-10-14', '08:56:00', '17:39:00', 'PRESENT'),
(6, '2026-10-15', '10:17:00', '19:04:00', 'LATE'),
(6, '2026-10-16', '09:20:00', '18:36:00', 'PRESENT'),
(6, '2026-10-19', '08:55:00', '18:33:00', 'PRESENT'),
(6, '2026-10-20', '10:05:00', '18:52:00', 'LATE'),
(6, '2026-10-21', '09:05:00', '18:29:00', 'PRESENT'),
(6, '2026-10-22', '08:42:00', '17:31:00', 'PRESENT'),
(6, '2026-10-23', '09:15:00', '17:41:00', 'PRESENT'),
(6, '2026-10-26', '09:19:00', '17:52:00', 'PRESENT'),
(6, '2026-10-27', '08:50:00', '18:41:00', 'PRESENT'),
(6, '2026-10-28', '09:28:00', '18:13:00', 'PRESENT'),
(6, '2026-10-29', '09:21:00', '18:53:00', 'PRESENT'),
(6, '2026-10-30', '08:45:00', '17:32:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(7, '2026-08-03', '09:27:00', '19:06:00', 'PRESENT'),
(7, '2026-08-04', '09:16:00', '18:36:00', 'PRESENT'),
(7, '2026-08-05', '09:10:00', '18:58:00', 'PRESENT'),
(7, '2026-08-06', '09:00:00', '17:52:00', 'PRESENT'),
(7, '2026-08-07', '08:47:00', '17:47:00', 'PRESENT'),
(7, '2026-08-10', '09:04:00', '17:41:00', 'PRESENT'),
(7, '2026-08-11', NULL, NULL, 'ABSENT'),
(7, '2026-08-12', '09:06:00', '18:55:00', 'PRESENT'),
(7, '2026-08-13', '09:12:00', '18:15:00', 'PRESENT'),
(7, '2026-08-14', '09:23:00', '18:45:00', 'PRESENT'),
(7, '2026-08-17', '08:56:00', '18:00:00', 'PRESENT'),
(7, '2026-08-18', '08:55:00', '18:08:00', 'PRESENT'),
(7, '2026-08-19', '09:16:00', '18:57:00', 'PRESENT'),
(7, '2026-08-20', '08:55:00', '17:49:00', 'PRESENT'),
(7, '2026-08-21', '08:40:00', '17:33:00', 'PRESENT'),
(7, '2026-08-24', NULL, NULL, 'ON_LEAVE'),
(7, '2026-08-25', NULL, NULL, 'ON_LEAVE'),
(7, '2026-08-26', '09:27:00', '17:52:00', 'PRESENT'),
(7, '2026-08-27', '09:17:00', '17:42:00', 'PRESENT'),
(7, '2026-08-28', '09:10:00', '19:06:00', 'PRESENT'),
(7, '2026-08-31', NULL, NULL, 'ABSENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(7, '2026-09-01', '09:12:00', '18:54:00', 'PRESENT'),
(7, '2026-09-02', '08:44:00', '17:46:00', 'PRESENT'),
(7, '2026-09-03', '09:13:00', '18:09:00', 'PRESENT'),
(7, '2026-09-04', '08:56:00', '17:32:00', 'PRESENT'),
(7, '2026-09-07', '08:58:00', '17:49:00', 'PRESENT'),
(7, '2026-09-08', '09:20:00', '17:30:00', 'PRESENT'),
(7, '2026-09-09', '08:47:00', '17:42:00', 'PRESENT'),
(7, '2026-09-10', '09:00:00', '18:26:00', 'PRESENT'),
(7, '2026-09-11', '10:25:00', '18:54:00', 'LATE'),
(7, '2026-09-14', NULL, NULL, 'ABSENT'),
(7, '2026-09-15', '09:08:00', '19:03:00', 'PRESENT'),
(7, '2026-09-16', NULL, NULL, 'ABSENT'),
(7, '2026-09-17', '09:08:00', '19:04:00', 'PRESENT'),
(7, '2026-09-18', '09:10:00', '18:07:00', 'PRESENT'),
(7, '2026-09-21', '10:23:00', '18:40:00', 'LATE'),
(7, '2026-09-22', '09:15:00', '17:33:00', 'PRESENT'),
(7, '2026-09-23', '09:24:00', '18:07:00', 'PRESENT'),
(7, '2026-09-24', '09:28:00', '18:21:00', 'PRESENT'),
(7, '2026-09-25', '09:24:00', '18:55:00', 'PRESENT'),
(7, '2026-09-28', '08:46:00', '17:59:00', 'PRESENT'),
(7, '2026-09-29', '09:18:00', '18:12:00', 'PRESENT'),
(7, '2026-09-30', '09:05:00', '17:56:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(7, '2026-10-01', '08:59:00', '18:39:00', 'PRESENT'),
(7, '2026-10-02', '09:04:00', '18:58:00', 'PRESENT'),
(7, '2026-10-05', '09:08:00', '18:01:00', 'PRESENT'),
(7, '2026-10-06', '08:59:00', '17:34:00', 'PRESENT'),
(7, '2026-10-07', '08:52:00', '18:08:00', 'PRESENT'),
(7, '2026-10-08', '09:07:00', '18:55:00', 'PRESENT'),
(7, '2026-10-09', '09:08:00', '18:18:00', 'PRESENT'),
(7, '2026-10-12', '09:23:00', '17:37:00', 'PRESENT'),
(7, '2026-10-13', '09:27:00', '17:34:00', 'PRESENT'),
(7, '2026-10-14', '09:12:00', '18:13:00', 'PRESENT'),
(7, '2026-10-15', '09:06:00', '17:58:00', 'PRESENT'),
(7, '2026-10-16', '09:10:00', '18:26:00', 'PRESENT'),
(7, '2026-10-19', '09:12:00', '18:06:00', 'PRESENT'),
(7, '2026-10-20', '10:24:00', '19:09:00', 'LATE'),
(7, '2026-10-21', '09:02:00', '19:06:00', 'PRESENT'),
(7, '2026-10-22', '08:54:00', '17:31:00', 'PRESENT'),
(7, '2026-10-23', '09:07:00', '18:19:00', 'PRESENT'),
(7, '2026-10-26', '09:03:00', '19:12:00', 'PRESENT'),
(7, '2026-10-27', '09:17:00', '18:18:00', 'PRESENT'),
(7, '2026-10-28', '09:27:00', '17:33:00', 'PRESENT'),
(7, '2026-10-29', '08:53:00', '17:52:00', 'PRESENT'),
(7, '2026-10-30', '09:05:00', '18:30:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(8, '2026-08-03', '08:55:00', '17:57:00', 'PRESENT'),
(8, '2026-08-04', '09:03:00', '17:33:00', 'PRESENT'),
(8, '2026-08-05', '08:46:00', '17:44:00', 'PRESENT'),
(8, '2026-08-06', '08:47:00', '18:28:00', 'PRESENT'),
(8, '2026-08-07', '09:20:00', '18:36:00', 'PRESENT'),
(8, '2026-08-10', '09:10:00', '17:36:00', 'PRESENT'),
(8, '2026-08-11', '09:00:00', '18:09:00', 'PRESENT'),
(8, '2026-08-12', '09:37:00', '19:26:00', 'LATE'),
(8, '2026-08-13', '09:01:00', '18:54:00', 'PRESENT'),
(8, '2026-08-14', '09:20:00', '18:22:00', 'PRESENT'),
(8, '2026-08-17', '08:46:00', '19:15:00', 'PRESENT'),
(8, '2026-08-18', '10:22:00', '19:05:00', 'LATE'),
(8, '2026-08-19', '09:52:00', '19:08:00', 'LATE'),
(8, '2026-08-20', '08:45:00', '18:14:00', 'PRESENT'),
(8, '2026-08-21', '09:08:00', '18:29:00', 'PRESENT'),
(8, '2026-08-24', NULL, NULL, 'ABSENT'),
(8, '2026-08-25', '09:17:00', '13:25:00', 'HALF_DAY'),
(8, '2026-08-26', '09:14:00', '18:30:00', 'PRESENT'),
(8, '2026-08-27', '08:41:00', '18:57:00', 'PRESENT'),
(8, '2026-08-28', '08:44:00', '18:26:00', 'PRESENT'),
(8, '2026-08-31', '09:08:00', '18:30:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(8, '2026-09-01', '08:46:00', '17:36:00', 'PRESENT'),
(8, '2026-09-02', '09:07:00', '18:51:00', 'PRESENT'),
(8, '2026-09-03', '09:25:00', '18:39:00', 'PRESENT'),
(8, '2026-09-04', '09:07:00', '17:43:00', 'PRESENT'),
(8, '2026-09-07', '08:50:00', '17:31:00', 'PRESENT'),
(8, '2026-09-08', '10:09:00', '19:08:00', 'LATE'),
(8, '2026-09-09', '08:56:00', '19:09:00', 'PRESENT'),
(8, '2026-09-10', '10:21:00', '18:36:00', 'LATE'),
(8, '2026-09-11', '09:03:00', '19:06:00', 'PRESENT'),
(8, '2026-09-14', '09:20:00', '17:40:00', 'PRESENT'),
(8, '2026-09-15', '09:19:00', '18:03:00', 'PRESENT'),
(8, '2026-09-16', '09:19:00', '18:44:00', 'PRESENT'),
(8, '2026-09-17', '09:27:00', '19:15:00', 'PRESENT'),
(8, '2026-09-18', '08:51:00', '18:37:00', 'PRESENT'),
(8, '2026-09-21', '08:42:00', '18:41:00', 'PRESENT'),
(8, '2026-09-22', '09:13:00', '18:28:00', 'PRESENT'),
(8, '2026-09-23', '09:27:00', '18:03:00', 'PRESENT'),
(8, '2026-09-24', '09:29:00', '19:03:00', 'PRESENT'),
(8, '2026-09-25', '08:50:00', '18:15:00', 'PRESENT'),
(8, '2026-09-28', '09:50:00', '19:30:00', 'LATE'),
(8, '2026-09-29', '08:47:00', '18:47:00', 'PRESENT'),
(8, '2026-09-30', '08:52:00', '18:46:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(8, '2026-10-01', '09:24:00', '18:10:00', 'PRESENT'),
(8, '2026-10-02', '09:20:00', '17:45:00', 'PRESENT'),
(8, '2026-10-05', '09:05:00', '18:52:00', 'PRESENT'),
(8, '2026-10-06', '09:09:00', '18:47:00', 'PRESENT'),
(8, '2026-10-07', '08:46:00', '18:17:00', 'PRESENT'),
(8, '2026-10-08', '09:58:00', '19:18:00', 'LATE'),
(8, '2026-10-09', '09:17:00', '18:11:00', 'PRESENT'),
(8, '2026-10-12', '09:02:00', '17:31:00', 'PRESENT'),
(8, '2026-10-13', '09:04:00', '19:04:00', 'PRESENT'),
(8, '2026-10-14', '08:56:00', '19:10:00', 'PRESENT'),
(8, '2026-10-15', '09:03:00', '18:22:00', 'PRESENT'),
(8, '2026-10-16', '09:18:00', '17:32:00', 'PRESENT'),
(8, '2026-10-19', '09:49:00', '19:04:00', 'LATE'),
(8, '2026-10-20', '09:15:00', '17:33:00', 'PRESENT'),
(8, '2026-10-21', '09:01:00', '18:25:00', 'PRESENT'),
(8, '2026-10-22', '08:59:00', '19:00:00', 'PRESENT'),
(8, '2026-10-23', '08:53:00', '17:57:00', 'PRESENT'),
(8, '2026-10-26', '08:54:00', '17:52:00', 'PRESENT'),
(8, '2026-10-27', '09:03:00', '18:49:00', 'PRESENT'),
(8, '2026-10-28', '08:46:00', '18:56:00', 'PRESENT'),
(8, '2026-10-29', '09:13:00', '18:51:00', 'PRESENT'),
(8, '2026-10-30', '08:58:00', '17:46:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(9, '2026-08-03', '09:06:00', '17:59:00', 'PRESENT'),
(9, '2026-08-04', '08:44:00', '17:43:00', 'PRESENT'),
(9, '2026-08-05', '08:44:00', '18:45:00', 'PRESENT'),
(9, '2026-08-06', '10:17:00', '18:54:00', 'LATE'),
(9, '2026-08-07', '09:08:00', '18:41:00', 'PRESENT'),
(9, '2026-08-10', '09:28:00', '19:08:00', 'PRESENT'),
(9, '2026-08-11', '09:57:00', '19:29:00', 'LATE'),
(9, '2026-08-12', '09:23:00', '19:11:00', 'PRESENT'),
(9, '2026-08-13', '08:43:00', '18:23:00', 'PRESENT'),
(9, '2026-08-14', '08:57:00', '18:51:00', 'PRESENT'),
(9, '2026-08-17', '09:17:00', '13:05:00', 'HALF_DAY'),
(9, '2026-08-18', '09:25:00', '17:36:00', 'PRESENT'),
(9, '2026-08-19', '09:16:00', '18:22:00', 'PRESENT'),
(9, '2026-08-20', '09:59:00', '19:10:00', 'LATE'),
(9, '2026-08-21', '08:40:00', '18:06:00', 'PRESENT'),
(9, '2026-08-24', '08:46:00', '19:11:00', 'PRESENT'),
(9, '2026-08-25', '08:52:00', '18:04:00', 'PRESENT'),
(9, '2026-08-26', NULL, NULL, 'ABSENT'),
(9, '2026-08-27', '09:19:00', '17:49:00', 'PRESENT'),
(9, '2026-08-28', '08:50:00', '19:07:00', 'PRESENT'),
(9, '2026-08-31', '09:49:00', '18:31:00', 'LATE');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(9, '2026-09-01', '09:43:00', '18:59:00', 'LATE'),
(9, '2026-09-02', '09:03:00', '18:20:00', 'PRESENT'),
(9, '2026-09-03', NULL, NULL, 'ABSENT'),
(9, '2026-09-04', '09:31:00', '18:53:00', 'LATE'),
(9, '2026-09-07', '08:45:00', '18:05:00', 'PRESENT'),
(9, '2026-09-08', '08:52:00', '18:13:00', 'PRESENT'),
(9, '2026-09-09', '08:59:00', '18:38:00', 'PRESENT'),
(9, '2026-09-10', '09:14:00', '17:39:00', 'PRESENT'),
(9, '2026-09-11', '09:09:00', '18:41:00', 'PRESENT'),
(9, '2026-09-14', '08:48:00', '17:51:00', 'PRESENT'),
(9, '2026-09-15', '09:15:00', '18:02:00', 'PRESENT'),
(9, '2026-09-16', '09:04:00', '18:02:00', 'PRESENT'),
(9, '2026-09-17', '09:10:00', '18:16:00', 'PRESENT'),
(9, '2026-09-18', '09:28:00', '17:52:00', 'PRESENT'),
(9, '2026-09-21', '09:15:00', '13:02:00', 'HALF_DAY'),
(9, '2026-09-22', '09:19:00', '13:04:00', 'HALF_DAY'),
(9, '2026-09-23', '08:58:00', '19:12:00', 'PRESENT'),
(9, '2026-09-24', '09:07:00', '17:33:00', 'PRESENT'),
(9, '2026-09-25', '09:01:00', '18:24:00', 'PRESENT'),
(9, '2026-09-28', '09:23:00', '13:08:00', 'HALF_DAY'),
(9, '2026-09-29', '08:42:00', '18:09:00', 'PRESENT'),
(9, '2026-09-30', '09:09:00', '18:20:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(9, '2026-10-01', '10:16:00', '18:36:00', 'LATE'),
(9, '2026-10-02', '08:47:00', '18:03:00', 'PRESENT'),
(9, '2026-10-05', NULL, NULL, 'ABSENT'),
(9, '2026-10-06', '09:35:00', '19:00:00', 'LATE'),
(9, '2026-10-07', '08:59:00', '17:46:00', 'PRESENT'),
(9, '2026-10-08', '09:12:00', '18:28:00', 'PRESENT'),
(9, '2026-10-09', '09:35:00', '18:48:00', 'LATE'),
(9, '2026-10-12', '08:45:00', '17:55:00', 'PRESENT'),
(9, '2026-10-13', '09:14:00', '17:31:00', 'PRESENT'),
(9, '2026-10-14', '09:00:00', '17:55:00', 'PRESENT'),
(9, '2026-10-15', '09:00:00', '17:42:00', 'PRESENT'),
(9, '2026-10-16', '09:13:00', '18:22:00', 'PRESENT'),
(9, '2026-10-19', '09:14:00', '19:05:00', 'PRESENT'),
(9, '2026-10-20', '08:42:00', '18:15:00', 'PRESENT'),
(9, '2026-10-21', '10:07:00', '19:15:00', 'LATE'),
(9, '2026-10-22', '09:23:00', '18:32:00', 'PRESENT'),
(9, '2026-10-23', '08:43:00', '18:50:00', 'PRESENT'),
(9, '2026-10-26', NULL, NULL, 'ON_LEAVE'),
(9, '2026-10-27', '09:03:00', '17:55:00', 'PRESENT'),
(9, '2026-10-28', '08:56:00', '18:41:00', 'PRESENT'),
(9, '2026-10-29', '09:02:00', '19:12:00', 'PRESENT'),
(9, '2026-10-30', '09:28:00', '17:40:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(10, '2026-08-03', '09:28:00', '19:10:00', 'PRESENT'),
(10, '2026-08-04', '09:09:00', '18:57:00', 'PRESENT'),
(10, '2026-08-05', '09:18:00', '17:35:00', 'PRESENT'),
(10, '2026-08-06', '09:22:00', '18:30:00', 'PRESENT'),
(10, '2026-08-07', '09:25:00', '18:52:00', 'PRESENT'),
(10, '2026-08-10', '09:38:00', '18:46:00', 'LATE'),
(10, '2026-08-11', '09:07:00', '17:58:00', 'PRESENT'),
(10, '2026-08-12', '08:57:00', '17:57:00', 'PRESENT'),
(10, '2026-08-13', '09:23:00', '17:31:00', 'PRESENT'),
(10, '2026-08-14', '09:27:00', '18:37:00', 'PRESENT'),
(10, '2026-08-17', '08:51:00', '18:20:00', 'PRESENT'),
(10, '2026-08-18', '09:20:00', '13:04:00', 'HALF_DAY'),
(10, '2026-08-19', '10:15:00', '19:08:00', 'LATE'),
(10, '2026-08-20', '08:59:00', '19:06:00', 'PRESENT'),
(10, '2026-08-21', '09:07:00', '19:15:00', 'PRESENT'),
(10, '2026-08-24', '09:07:00', '17:55:00', 'PRESENT'),
(10, '2026-08-25', '09:04:00', '18:17:00', 'PRESENT'),
(10, '2026-08-26', '10:09:00', '19:04:00', 'LATE'),
(10, '2026-08-27', '09:16:00', '19:08:00', 'PRESENT'),
(10, '2026-08-28', '09:11:00', '18:03:00', 'PRESENT'),
(10, '2026-08-31', '09:25:00', '18:00:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(10, '2026-09-01', '09:27:00', '19:10:00', 'PRESENT'),
(10, '2026-09-02', '08:45:00', '17:54:00', 'PRESENT'),
(10, '2026-09-03', '08:51:00', '17:40:00', 'PRESENT'),
(10, '2026-09-04', '08:54:00', '19:02:00', 'PRESENT'),
(10, '2026-09-07', '08:59:00', '18:49:00', 'PRESENT'),
(10, '2026-09-08', '09:09:00', '17:35:00', 'PRESENT'),
(10, '2026-09-09', NULL, NULL, 'ABSENT'),
(10, '2026-09-10', '10:17:00', '19:26:00', 'LATE'),
(10, '2026-09-11', '10:15:00', '18:35:00', 'LATE'),
(10, '2026-09-14', '08:57:00', '19:09:00', 'PRESENT'),
(10, '2026-09-15', '09:24:00', '19:13:00', 'PRESENT'),
(10, '2026-09-16', '09:04:00', '18:37:00', 'PRESENT'),
(10, '2026-09-17', '09:27:00', '18:10:00', 'PRESENT'),
(10, '2026-09-18', '08:47:00', '18:59:00', 'PRESENT'),
(10, '2026-09-21', '08:47:00', '19:00:00', 'PRESENT'),
(10, '2026-09-22', '08:48:00', '18:01:00', 'PRESENT'),
(10, '2026-09-23', NULL, NULL, 'ABSENT'),
(10, '2026-09-24', '09:51:00', '19:30:00', 'LATE'),
(10, '2026-09-25', '09:19:00', '18:56:00', 'PRESENT'),
(10, '2026-09-28', '09:23:00', '18:06:00', 'PRESENT'),
(10, '2026-09-29', '09:18:00', '13:29:00', 'HALF_DAY'),
(10, '2026-09-30', '09:10:00', '18:05:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(10, '2026-10-01', '09:13:00', '19:06:00', 'PRESENT'),
(10, '2026-10-02', '09:27:00', '17:39:00', 'PRESENT'),
(10, '2026-10-05', '08:48:00', '18:04:00', 'PRESENT'),
(10, '2026-10-06', '09:56:00', '18:30:00', 'LATE'),
(10, '2026-10-07', '08:45:00', '18:49:00', 'PRESENT'),
(10, '2026-10-08', '09:28:00', '18:41:00', 'PRESENT'),
(10, '2026-10-09', '09:27:00', '18:41:00', 'PRESENT'),
(10, '2026-10-12', '08:43:00', '17:32:00', 'PRESENT'),
(10, '2026-10-13', '08:51:00', '18:10:00', 'PRESENT'),
(10, '2026-10-14', '08:48:00', '17:32:00', 'PRESENT'),
(10, '2026-10-15', '08:43:00', '19:08:00', 'PRESENT'),
(10, '2026-10-16', '08:46:00', '18:26:00', 'PRESENT'),
(10, '2026-10-19', '08:52:00', '19:06:00', 'PRESENT'),
(10, '2026-10-20', '09:40:00', '19:01:00', 'LATE'),
(10, '2026-10-21', '08:54:00', '17:34:00', 'PRESENT'),
(10, '2026-10-22', '08:42:00', '17:55:00', 'PRESENT'),
(10, '2026-10-23', '09:13:00', '18:34:00', 'PRESENT'),
(10, '2026-10-26', '09:24:00', '18:37:00', 'PRESENT'),
(10, '2026-10-27', '08:46:00', '18:23:00', 'PRESENT'),
(10, '2026-10-28', NULL, NULL, 'ABSENT'),
(10, '2026-10-29', '08:44:00', '17:43:00', 'PRESENT'),
(10, '2026-10-30', '08:55:00', '18:15:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(11, '2026-08-03', '08:40:00', '17:53:00', 'PRESENT'),
(11, '2026-08-04', '09:12:00', '18:00:00', 'PRESENT'),
(11, '2026-08-05', NULL, NULL, 'ABSENT'),
(11, '2026-08-06', '08:59:00', '17:30:00', 'PRESENT'),
(11, '2026-08-07', '08:40:00', '17:30:00', 'PRESENT'),
(11, '2026-08-10', '09:04:00', '17:55:00', 'PRESENT'),
(11, '2026-08-11', '08:45:00', '18:25:00', 'PRESENT'),
(11, '2026-08-12', '09:01:00', '18:14:00', 'PRESENT'),
(11, '2026-08-13', '09:17:00', '18:01:00', 'PRESENT'),
(11, '2026-08-14', '09:02:00', '13:28:00', 'HALF_DAY'),
(11, '2026-08-17', '09:03:00', '17:58:00', 'PRESENT'),
(11, '2026-08-18', '09:25:00', '17:41:00', 'PRESENT'),
(11, '2026-08-19', '09:29:00', '18:47:00', 'PRESENT'),
(11, '2026-08-20', '09:59:00', '19:00:00', 'LATE'),
(11, '2026-08-21', '09:01:00', '19:10:00', 'PRESENT'),
(11, '2026-08-24', '09:26:00', '17:52:00', 'PRESENT'),
(11, '2026-08-25', '09:19:00', '17:51:00', 'PRESENT'),
(11, '2026-08-26', '09:12:00', '17:38:00', 'PRESENT'),
(11, '2026-08-27', '08:52:00', '17:55:00', 'PRESENT'),
(11, '2026-08-28', '08:48:00', '18:32:00', 'PRESENT'),
(11, '2026-08-31', '08:46:00', '18:35:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(11, '2026-09-01', '09:03:00', '18:41:00', 'PRESENT'),
(11, '2026-09-02', '09:39:00', '19:22:00', 'LATE'),
(11, '2026-09-03', '09:18:00', '18:46:00', 'PRESENT'),
(11, '2026-09-04', '08:58:00', '18:32:00', 'PRESENT'),
(11, '2026-09-07', '09:21:00', '13:12:00', 'HALF_DAY'),
(11, '2026-09-08', '09:01:00', '18:10:00', 'PRESENT'),
(11, '2026-09-09', '09:00:00', '17:37:00', 'PRESENT'),
(11, '2026-09-10', '08:54:00', '19:14:00', 'PRESENT'),
(11, '2026-09-11', '09:05:00', '18:33:00', 'PRESENT'),
(11, '2026-09-14', '09:13:00', '17:48:00', 'PRESENT'),
(11, '2026-09-15', '09:16:00', '17:50:00', 'PRESENT'),
(11, '2026-09-16', '08:52:00', '18:02:00', 'PRESENT'),
(11, '2026-09-17', '08:45:00', '17:47:00', 'PRESENT'),
(11, '2026-09-18', '09:09:00', '18:57:00', 'PRESENT'),
(11, '2026-09-21', '09:12:00', '17:40:00', 'PRESENT'),
(11, '2026-09-22', '08:54:00', '19:14:00', 'PRESENT'),
(11, '2026-09-23', '09:03:00', '17:55:00', 'PRESENT'),
(11, '2026-09-24', '10:04:00', '19:21:00', 'LATE'),
(11, '2026-09-25', '08:41:00', '18:54:00', 'PRESENT'),
(11, '2026-09-28', '10:21:00', '18:41:00', 'LATE'),
(11, '2026-09-29', '09:26:00', '19:01:00', 'PRESENT'),
(11, '2026-09-30', '09:22:00', '13:23:00', 'HALF_DAY');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(11, '2026-10-01', '09:20:00', '17:49:00', 'PRESENT'),
(11, '2026-10-02', '08:58:00', '17:47:00', 'PRESENT'),
(11, '2026-10-05', '09:13:00', '17:58:00', 'PRESENT'),
(11, '2026-10-06', NULL, NULL, 'ABSENT'),
(11, '2026-10-07', '08:41:00', '19:10:00', 'PRESENT'),
(11, '2026-10-08', '10:22:00', '19:08:00', 'LATE'),
(11, '2026-10-09', '09:03:00', '17:35:00', 'PRESENT'),
(11, '2026-10-12', '09:21:00', '17:45:00', 'PRESENT'),
(11, '2026-10-13', '09:13:00', '18:45:00', 'PRESENT'),
(11, '2026-10-14', '09:08:00', '17:31:00', 'PRESENT'),
(11, '2026-10-15', '09:00:00', '17:45:00', 'PRESENT'),
(11, '2026-10-16', '09:14:00', '17:36:00', 'PRESENT'),
(11, '2026-10-19', '09:45:00', '18:44:00', 'LATE'),
(11, '2026-10-20', '08:49:00', '18:13:00', 'PRESENT'),
(11, '2026-10-21', '09:55:00', '19:07:00', 'LATE'),
(11, '2026-10-22', '09:27:00', '18:25:00', 'PRESENT'),
(11, '2026-10-23', '08:52:00', '18:52:00', 'PRESENT'),
(11, '2026-10-26', '08:48:00', '18:29:00', 'PRESENT'),
(11, '2026-10-27', '08:42:00', '18:52:00', 'PRESENT'),
(11, '2026-10-28', '08:46:00', '18:58:00', 'PRESENT'),
(11, '2026-10-29', '09:56:00', '19:10:00', 'LATE'),
(11, '2026-10-30', '08:46:00', '17:54:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(12, '2026-08-03', '09:02:00', '18:21:00', 'PRESENT'),
(12, '2026-08-04', '08:42:00', '17:32:00', 'PRESENT'),
(12, '2026-08-05', '08:53:00', '18:39:00', 'PRESENT'),
(12, '2026-08-06', '09:28:00', '18:58:00', 'PRESENT'),
(12, '2026-08-07', '09:18:00', '18:12:00', 'PRESENT'),
(12, '2026-08-10', '08:54:00', '17:46:00', 'PRESENT'),
(12, '2026-08-11', '09:29:00', '18:20:00', 'PRESENT'),
(12, '2026-08-12', '09:51:00', '18:32:00', 'LATE'),
(12, '2026-08-13', '09:27:00', '18:16:00', 'PRESENT'),
(12, '2026-08-14', '09:26:00', '19:00:00', 'PRESENT'),
(12, '2026-08-17', '08:51:00', '17:57:00', 'PRESENT'),
(12, '2026-08-18', '09:26:00', '18:32:00', 'PRESENT'),
(12, '2026-08-19', NULL, NULL, 'ABSENT'),
(12, '2026-08-20', '09:28:00', '18:30:00', 'PRESENT'),
(12, '2026-08-21', '09:21:00', '17:45:00', 'PRESENT'),
(12, '2026-08-24', '08:57:00', '17:58:00', 'PRESENT'),
(12, '2026-08-25', '09:03:00', '17:39:00', 'PRESENT'),
(12, '2026-08-26', '09:15:00', '18:16:00', 'PRESENT'),
(12, '2026-08-27', '09:15:00', '18:53:00', 'PRESENT'),
(12, '2026-08-28', '09:14:00', '17:32:00', 'PRESENT'),
(12, '2026-08-31', '09:00:00', '18:02:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(12, '2026-09-01', '09:04:00', '17:39:00', 'PRESENT'),
(12, '2026-09-02', '09:20:00', '17:33:00', 'PRESENT'),
(12, '2026-09-03', '09:02:00', '17:30:00', 'PRESENT'),
(12, '2026-09-04', '09:02:00', '17:50:00', 'PRESENT'),
(12, '2026-09-07', '09:25:00', '17:45:00', 'PRESENT'),
(12, '2026-09-08', '09:14:00', '17:47:00', 'PRESENT'),
(12, '2026-09-09', '08:56:00', '19:15:00', 'PRESENT'),
(12, '2026-09-10', '09:12:00', '17:57:00', 'PRESENT'),
(12, '2026-09-11', '09:16:00', '17:32:00', 'PRESENT'),
(12, '2026-09-14', '09:39:00', '19:21:00', 'LATE'),
(12, '2026-09-15', '09:12:00', '18:21:00', 'PRESENT'),
(12, '2026-09-16', '08:44:00', '19:15:00', 'PRESENT'),
(12, '2026-09-17', '08:48:00', '19:03:00', 'PRESENT'),
(12, '2026-09-18', '09:26:00', '17:46:00', 'PRESENT'),
(12, '2026-09-21', '08:53:00', '18:59:00', 'PRESENT'),
(12, '2026-09-22', '10:04:00', '19:26:00', 'LATE'),
(12, '2026-09-23', '09:04:00', '17:56:00', 'PRESENT'),
(12, '2026-09-24', '09:14:00', '18:29:00', 'PRESENT'),
(12, '2026-09-25', '08:42:00', '18:07:00', 'PRESENT'),
(12, '2026-09-28', '09:03:00', '18:09:00', 'PRESENT'),
(12, '2026-09-29', '09:09:00', '13:26:00', 'HALF_DAY'),
(12, '2026-09-30', '09:24:00', '18:11:00', 'PRESENT');
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES
(12, '2026-10-01', '08:49:00', '18:02:00', 'PRESENT'),
(12, '2026-10-02', '09:08:00', '18:25:00', 'PRESENT'),
(12, '2026-10-05', '08:44:00', '18:51:00', 'PRESENT'),
(12, '2026-10-06', '09:19:00', '19:13:00', 'PRESENT'),
(12, '2026-10-07', '10:11:00', '19:26:00', 'LATE'),
(12, '2026-10-08', '08:56:00', '19:03:00', 'PRESENT'),
(12, '2026-10-09', '09:05:00', '18:21:00', 'PRESENT'),
(12, '2026-10-12', '09:27:00', '18:29:00', 'PRESENT'),
(12, '2026-10-13', '09:19:00', '17:59:00', 'PRESENT'),
(12, '2026-10-14', '08:43:00', '18:54:00', 'PRESENT'),
(12, '2026-10-15', '08:41:00', '18:06:00', 'PRESENT'),
(12, '2026-10-16', '09:03:00', '18:28:00', 'PRESENT'),
(12, '2026-10-19', '09:06:00', '17:36:00', 'PRESENT'),
(12, '2026-10-20', '08:56:00', '18:59:00', 'PRESENT'),
(12, '2026-10-21', '08:53:00', '18:35:00', 'PRESENT'),
(12, '2026-10-22', '09:23:00', '18:47:00', 'PRESENT'),
(12, '2026-10-23', '09:14:00', '18:31:00', 'PRESENT'),
(12, '2026-10-26', '08:40:00', '18:49:00', 'PRESENT'),
(12, '2026-10-27', '09:18:00', '18:21:00', 'PRESENT'),
(12, '2026-10-28', '08:58:00', '18:21:00', 'PRESENT'),
(12, '2026-10-29', '09:50:00', '19:21:00', 'LATE'),
(12, '2026-10-30', '09:46:00', '18:59:00', 'LATE');

-- payroll for August and September 2026 (October is generated in Phase 4 tests / by HR in the app)
CALL sp_run_monthly_payroll(2026, 8);
CALL sp_run_monthly_payroll(2026, 9);

-- quick sanity check
SELECT (SELECT COUNT(*) FROM department)    AS departments,
       (SELECT COUNT(*) FROM employee)      AS employees,
       (SELECT COUNT(*) FROM leave_request) AS leave_requests,
       (SELECT COUNT(*) FROM attendance)    AS attendance_rows,
       (SELECT COUNT(*) FROM payroll)       AS payslips;
~~~~

---

## 6. `sql/04_reports.sql`

~~~~sql
-- =====================================================================
-- PHASE 3 : Query & report development
-- Requires : 01, 02, 03 executed (uses the Phase 2 data)
-- Reports  : (1) monthly attendance summary   (2) salary slip per employee
--            (3) late-marks report
-- Each report is a stored procedure so the Phase 5 application can reuse
-- exactly the same SQL.  Date filters use  att_date BETWEEN first AND last
-- (never YEAR(att_date)=..) so they can use indexes (see 05_indexes_explain.sql).
-- =====================================================================
USE payroll_db;

DROP PROCEDURE IF EXISTS sp_rpt_monthly_attendance;
DROP PROCEDURE IF EXISTS sp_rpt_salary_slip;
DROP PROCEDURE IF EXISTS sp_rpt_late_marks;

DELIMITER $$

-- ---------------------------------------------------------------------
-- Report 1 : monthly attendance summary for every active employee
-- ---------------------------------------------------------------------
CREATE PROCEDURE sp_rpt_monthly_attendance(IN p_year SMALLINT, IN p_month TINYINT)
READS SQL DATA
BEGIN
    DECLARE v_first DATE;
    DECLARE v_last  DATE;
    DECLARE v_wd    INT;

    SET v_first = STR_TO_DATE(CONCAT(p_year, '-', p_month, '-01'), '%Y-%m-%d');
    SET v_last  = LAST_DAY(v_first);
    SET v_wd    = fn_working_days(p_year, p_month);

    SELECT e.emp_code,
           e.full_name,
           d.dept_name,
           COALESCE(SUM(a.status = 'PRESENT'),  0) AS present_days,
           COALESCE(SUM(a.status = 'LATE'),     0) AS late_days,
           COALESCE(SUM(a.status = 'HALF_DAY'), 0) AS half_days,
           COALESCE(SUM(a.status = 'ABSENT'),   0) AS absent_days,
           COALESCE(SUM(a.status = 'ON_LEAVE'), 0) AS leave_days,
           v_wd                                    AS working_days,
           ROUND(100 * (COALESCE(SUM(a.status IN ('PRESENT','LATE')), 0)
                        + 0.5 * COALESCE(SUM(a.status = 'HALF_DAY'), 0)) / v_wd, 1) AS attendance_pct
      FROM employee e
      JOIN department d      ON d.dept_id = e.dept_id
      LEFT JOIN attendance a ON a.emp_id = e.emp_id
                            AND a.att_date BETWEEN v_first AND v_last
     WHERE e.status = 'ACTIVE'
       AND e.join_date <= v_last
     GROUP BY e.emp_id, e.emp_code, e.full_name, d.dept_name
     ORDER BY e.emp_code;
END$$

-- ---------------------------------------------------------------------
-- Report 2 : salary slip.  p_emp = NULL  => salary register (all employees)
-- ---------------------------------------------------------------------
CREATE PROCEDURE sp_rpt_salary_slip(IN p_emp INT UNSIGNED, IN p_year SMALLINT, IN p_month TINYINT)
READS SQL DATA
BEGIN
    SELECT e.emp_code,
           e.full_name,
           d.dept_name,
           e.designation,
           CONCAT(p.pay_year, '-', LPAD(p.pay_month, 2, '0')) AS pay_period,
           s.basic_salary,
           s.hra,
           s.allowances,
           (s.basic_salary + s.hra + s.allowances)            AS gross_monthly,
           p.working_days,
           p.paid_days,
           p.unpaid_days,
           p.gross_earned,
           p.pf_deduction,
           p.tax_deduction,
           (p.pf_deduction + p.tax_deduction)                 AS total_deductions,
           p.net_pay
      FROM payroll p
      JOIN employee   e ON e.emp_id   = p.emp_id
      JOIN department d ON d.dept_id  = e.dept_id
      JOIN salary     s ON s.salary_id = p.salary_id
     WHERE p.pay_year = p_year
       AND p.pay_month = p_month
       AND (p_emp IS NULL OR p.emp_id = p_emp)
     ORDER BY e.emp_code;
END$$

-- ---------------------------------------------------------------------
-- Report 3 : late-marks report (employees with >= p_min_lates late marks)
-- ---------------------------------------------------------------------
CREATE PROCEDURE sp_rpt_late_marks(IN p_year SMALLINT, IN p_month TINYINT, IN p_min_lates INT)
READS SQL DATA
BEGIN
    DECLARE v_first DATE;
    DECLARE v_last  DATE;

    SET v_first = STR_TO_DATE(CONCAT(p_year, '-', p_month, '-01'), '%Y-%m-%d');
    SET v_last  = LAST_DAY(v_first);

    SELECT e.emp_code,
           e.full_name,
           d.dept_name,
           COUNT(*)                                                       AS late_count,
           ROUND(AVG(TIME_TO_SEC(a.check_in) - TIME_TO_SEC('09:30:00')) / 60, 0) AS avg_minutes_late,
           MAX(a.check_in)                                                AS latest_check_in,
           CASE WHEN COUNT(*) >= 3 THEN 'HR WARNING' ELSE 'OK' END        AS remark
      FROM attendance a
      JOIN employee   e ON e.emp_id  = a.emp_id
      JOIN department d ON d.dept_id = e.dept_id
     WHERE a.status = 'LATE'
       AND a.att_date BETWEEN v_first AND v_last
     GROUP BY e.emp_id, e.emp_code, e.full_name, d.dept_name
    HAVING COUNT(*) >= p_min_lates
     ORDER BY late_count DESC, e.emp_code;
END$$

DELIMITER ;

-- ======================= demonstration calls ==========================
SELECT '--- Report 1 : monthly attendance summary, September 2026 ---' AS report;
CALL sp_rpt_monthly_attendance(2026, 9);

SELECT '--- Report 2a : salary slip of EMP004 (Karan Mehta), September 2026 ---' AS report;
CALL sp_rpt_salary_slip(4, 2026, 9);

SELECT '--- Report 2b : salary register for ALL employees, August 2026 ---' AS report;
CALL sp_rpt_salary_slip(NULL, 2026, 8);

SELECT '--- Report 3 : late-marks report, September 2026 (>= 1 late mark) ---' AS report;
CALL sp_rpt_late_marks(2026, 9, 1);

-- Extra analysis: department-wise payroll cost for each generated month
SELECT '--- Department-wise payroll cost ---' AS report;
SELECT d.dept_name, p.pay_year, p.pay_month,
       COUNT(*)           AS employees_paid,
       SUM(p.gross_earned) AS gross_cost,
       SUM(p.tax_deduction) AS tax_withheld,
       SUM(p.net_pay)     AS net_paid
  FROM payroll p
  JOIN employee e   ON e.emp_id = p.emp_id
  JOIN department d ON d.dept_id = e.dept_id
 GROUP BY d.dept_name, p.pay_year, p.pay_month
 ORDER BY p.pay_year, p.pay_month, d.dept_name;
~~~~

---

## 7. `sql/05_indexes_explain.sql`

~~~~sql
-- =====================================================================
-- PHASE 3 : Indexes + query-plan improvement (before / after)
-- Requires : 01-04 executed.  Re-runnable (indexes are dropped first).
--
-- Part A : the real Phase 2 data (780 attendance rows)
-- Part B : a 300,000-row copy (attendance_bench) so the effect is large enough
--          to measure.  attendance_bench is a throw-away table.
--
-- The report used for the comparison is the LATE-MARKS report:
--     WHERE status = 'LATE' AND att_date BETWEEN first AND last
-- Only the UNIQUE (emp_id, att_date) index exists at the start, so a query that
-- filters by status + date range cannot use it (emp_id is the leading column).
-- =====================================================================
USE payroll_db;

DROP PROCEDURE IF EXISTS sp_drop_index_if_exists;
DELIMITER $$
CREATE PROCEDURE sp_drop_index_if_exists(IN p_table VARCHAR(64), IN p_index VARCHAR(64))
BEGIN
    IF EXISTS (SELECT 1 FROM information_schema.statistics
                WHERE table_schema = DATABASE()
                  AND table_name = p_table AND index_name = p_index) THEN
        SET @ddl = CONCAT('DROP INDEX `', p_index, '` ON `', p_table, '`');
        PREPARE st FROM @ddl;
        EXECUTE st;
        DEALLOCATE PREPARE st;
    END IF;
END$$
DELIMITER ;

CALL sp_drop_index_if_exists('attendance',    'idx_att_status_date');
CALL sp_drop_index_if_exists('attendance',    'idx_att_date_emp');
CALL sp_drop_index_if_exists('payroll',       'idx_payroll_period');

-- =====================================================================
-- PART A  -  real data
-- =====================================================================
SELECT '=== PART A / BEFORE indexes : late-marks query, September 2026 ===' AS step;

EXPLAIN
SELECT e.emp_code, COUNT(*) AS late_count, AVG(TIME_TO_SEC(a.check_in)) AS avg_checkin_sec
  FROM attendance a JOIN employee e ON e.emp_id = a.emp_id
 WHERE a.status = 'LATE' AND a.att_date BETWEEN '2026-09-01' AND '2026-09-30'
 GROUP BY e.emp_id, e.emp_code;

EXPLAIN ANALYZE
SELECT e.emp_code, COUNT(*) AS late_count, AVG(TIME_TO_SEC(a.check_in)) AS avg_checkin_sec
  FROM attendance a JOIN employee e ON e.emp_id = a.emp_id
 WHERE a.status = 'LATE' AND a.att_date BETWEEN '2026-09-01' AND '2026-09-30'
 GROUP BY e.emp_id, e.emp_code;

-- ---- indexes chosen for the Phase 3 reports -------------------------
-- late-marks report: equality on status first, then range on att_date,
-- emp_id + check_in make it a COVERING index (no table lookups at all)
CREATE INDEX idx_att_status_date ON attendance (status, att_date, emp_id, check_in);
-- monthly attendance summary: range on att_date, emp_id/status carried in the index
CREATE INDEX idx_att_date_emp    ON attendance (att_date, emp_id, status);
-- salary register / slips: filter by (year, month)
CREATE INDEX idx_payroll_period  ON payroll (pay_year, pay_month);
-- paid-day and overlap checks: equality on emp/status, then date range
-- (MySQL ties this index to the leave_request foreign key, so it cannot be dropped and
--  re-created; the helper below creates it only when it does not exist yet.)
DROP PROCEDURE IF EXISTS sp_create_leave_index;
DELIMITER $$
CREATE PROCEDURE sp_create_leave_index()
BEGIN
    DECLARE CONTINUE HANDLER FOR 1061 BEGIN END;   -- 1061 = duplicate key name
    CREATE INDEX idx_leave_emp_status_dates ON leave_request (emp_id, status, start_date, end_date);
END$$
DELIMITER ;
CALL sp_create_leave_index();
DROP PROCEDURE sp_create_leave_index;

ANALYZE TABLE attendance, payroll, leave_request;

SELECT '=== PART A / AFTER indexes : same query ===' AS step;

EXPLAIN
SELECT e.emp_code, COUNT(*) AS late_count, AVG(TIME_TO_SEC(a.check_in)) AS avg_checkin_sec
  FROM attendance a JOIN employee e ON e.emp_id = a.emp_id
 WHERE a.status = 'LATE' AND a.att_date BETWEEN '2026-09-01' AND '2026-09-30'
 GROUP BY e.emp_id, e.emp_code;

EXPLAIN ANALYZE
SELECT e.emp_code, COUNT(*) AS late_count, AVG(TIME_TO_SEC(a.check_in)) AS avg_checkin_sec
  FROM attendance a JOIN employee e ON e.emp_id = a.emp_id
 WHERE a.status = 'LATE' AND a.att_date BETWEEN '2026-09-01' AND '2026-09-30'
 GROUP BY e.emp_id, e.emp_code;

-- The report procedure itself now runs on the new index too:
CALL sp_rpt_late_marks(2026, 9, 1);

-- =====================================================================
-- PART B  -  300,000-row benchmark copy (clear before/after numbers)
-- =====================================================================
DROP TABLE IF EXISTS attendance_bench;
CREATE TABLE attendance_bench (
    att_id    BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    emp_id    INT UNSIGNED NOT NULL,
    att_date  DATE NOT NULL,
    check_in  TIME NULL,
    check_out TIME NULL,
    status    ENUM('PRESENT','LATE','HALF_DAY','ABSENT','ON_LEAVE') NOT NULL,
    UNIQUE KEY uq_bench_emp_date (emp_id, att_date)      -- same starting point as the real table
) ENGINE=InnoDB;

SET SESSION cte_max_recursion_depth = 400000;

-- 1,000 employees x 300 days = 300,000 rows; every 12th row is LATE (~8%)
INSERT INTO attendance_bench (emp_id, att_date, check_in, check_out, status)
WITH RECURSIVE seq (n) AS (
    SELECT 0
    UNION ALL
    SELECT n + 1 FROM seq WHERE n < 299999
)
SELECT 1 + (n MOD 1000),
       DATE_ADD('2026-01-01', INTERVAL (n DIV 1000) DAY),
       CASE WHEN n MOD 12 = 0 THEN '09:47:00' ELSE '09:05:00' END,
       '18:00:00',
       CASE WHEN n MOD 12 = 0 THEN 'LATE' ELSE 'PRESENT' END
  FROM seq;

ANALYZE TABLE attendance_bench;
SELECT COUNT(*) AS bench_rows FROM attendance_bench;

SELECT '=== PART B / BEFORE index : 300k rows, late marks in September 2026 ===' AS step;
EXPLAIN
SELECT emp_id, COUNT(*) AS late_count
  FROM attendance_bench
 WHERE status = 'LATE' AND att_date BETWEEN '2026-09-01' AND '2026-09-30'
 GROUP BY emp_id;

EXPLAIN ANALYZE
SELECT emp_id, COUNT(*) AS late_count
  FROM attendance_bench
 WHERE status = 'LATE' AND att_date BETWEEN '2026-09-01' AND '2026-09-30'
 GROUP BY emp_id;

CREATE INDEX idx_bench_status_date ON attendance_bench (status, att_date, emp_id, check_in);
ANALYZE TABLE attendance_bench;

SELECT '=== PART B / AFTER index : same query ===' AS step;
EXPLAIN
SELECT emp_id, COUNT(*) AS late_count
  FROM attendance_bench
 WHERE status = 'LATE' AND att_date BETWEEN '2026-09-01' AND '2026-09-30'
 GROUP BY emp_id;

EXPLAIN ANALYZE
SELECT emp_id, COUNT(*) AS late_count
  FROM attendance_bench
 WHERE status = 'LATE' AND att_date BETWEEN '2026-09-01' AND '2026-09-30'
 GROUP BY emp_id;

-- clean up the benchmark table
DROP TABLE attendance_bench;

-- Index overview
SELECT table_name, index_name, GROUP_CONCAT(column_name ORDER BY seq_in_index) AS columns_in_index
  FROM information_schema.statistics
 WHERE table_schema = 'payroll_db'
   AND table_name IN ('attendance', 'payroll', 'leave_request')
 GROUP BY table_name, index_name
 ORDER BY table_name, index_name;
~~~~

---

## 8. `sql/06_security_rbac.sql`

~~~~sql
-- =====================================================================
-- PHASE 4 : Security - role based access control (RBAC)
-- Run as : root (needs CREATE USER / CREATE ROLE / GRANT OPTION)
--
-- Roles
--   role_hr_admin : full DATA access (SELECT/INSERT/UPDATE/DELETE) and EXECUTE
--                   on every procedure/function in payroll_db.  No DDL, no
--                   user management (least privilege).
--   role_employee : READ-ONLY, and only through four "own records" views.
--                   No privilege on any base table and no EXECUTE at all.
--
-- How "own records only" works
--   Each employee has a personal MySQL login (emp<ID>, e.g. emp3).  The views
--   filter rows with   db_user_map.db_user = SUBSTRING_INDEX(USER(),'@',1)
--   USER() is the account that actually connected, so an employee cannot see
--   another person's rows no matter what query they write.
--
-- Roles are not active automatically after login: clients run  SET ROLE ALL;
-- (the Python app does this).  hr_admin has a default role set below.
-- =====================================================================
USE payroll_db;

CREATE ROLE IF NOT EXISTS 'role_hr_admin', 'role_employee';

-- ---------------------------------------------------------------------
-- 1. own-record views (employee-facing)
-- ---------------------------------------------------------------------
CREATE OR REPLACE SQL SECURITY DEFINER VIEW v_my_profile AS
SELECT e.emp_code, e.full_name, e.email, e.phone,
       d.dept_name, e.designation, e.join_date
  FROM employee e
  JOIN department d  ON d.dept_id = e.dept_id
  JOIN db_user_map m ON m.emp_id  = e.emp_id
 WHERE m.db_user = SUBSTRING_INDEX(USER(), '@', 1);

CREATE OR REPLACE SQL SECURITY DEFINER VIEW v_my_attendance AS
SELECT e.emp_code, a.att_date, a.check_in, a.check_out, a.status
  FROM attendance a
  JOIN employee e    ON e.emp_id = a.emp_id
  JOIN db_user_map m ON m.emp_id = a.emp_id
 WHERE m.db_user = SUBSTRING_INDEX(USER(), '@', 1);

CREATE OR REPLACE SQL SECURITY DEFINER VIEW v_my_leaves AS
SELECT e.emp_code, l.leave_type, l.start_date, l.end_date, l.status, l.reason, l.applied_on
  FROM leave_request l
  JOIN employee e    ON e.emp_id = l.emp_id
  JOIN db_user_map m ON m.emp_id = l.emp_id
 WHERE m.db_user = SUBSTRING_INDEX(USER(), '@', 1);

CREATE OR REPLACE SQL SECURITY DEFINER VIEW v_my_payroll AS
SELECT e.emp_code,
       CONCAT(p.pay_year, '-', LPAD(p.pay_month, 2, '0')) AS pay_period,
       s.basic_salary, s.hra, s.allowances,
       p.working_days, p.paid_days, p.unpaid_days,
       p.gross_earned, p.pf_deduction, p.tax_deduction, p.net_pay
  FROM payroll p
  JOIN employee e    ON e.emp_id    = p.emp_id
  JOIN salary s      ON s.salary_id = p.salary_id
  JOIN db_user_map m ON m.emp_id    = p.emp_id
 WHERE m.db_user = SUBSTRING_INDEX(USER(), '@', 1);

-- ---------------------------------------------------------------------
-- 2. privileges
-- ---------------------------------------------------------------------
GRANT SELECT, INSERT, UPDATE, DELETE, EXECUTE ON payroll_db.* TO 'role_hr_admin';

GRANT SELECT ON payroll_db.v_my_profile    TO 'role_employee';
GRANT SELECT ON payroll_db.v_my_attendance TO 'role_employee';
GRANT SELECT ON payroll_db.v_my_leaves     TO 'role_employee';
GRANT SELECT ON payroll_db.v_my_payroll    TO 'role_employee';

-- ---------------------------------------------------------------------
-- 3. login provisioning procedure (SQL SECURITY DEFINER = runs with root's
--    privileges so HR can onboard an employee without owning CREATE USER)
-- ---------------------------------------------------------------------
DROP PROCEDURE IF EXISTS sp_provision_login;
DELIMITER $$
CREATE PROCEDURE sp_provision_login(IN p_emp INT UNSIGNED, IN p_password VARCHAR(64))
SQL SECURITY DEFINER
BEGIN
    DECLARE v_user VARCHAR(32);

    IF NOT EXISTS (SELECT 1 FROM employee WHERE emp_id = p_emp) THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Provisioning rejected: employee not found';
    END IF;
    IF p_password IS NULL OR CHAR_LENGTH(p_password) < 8 THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Provisioning rejected: password must be at least 8 characters';
    END IF;

    SET v_user = CONCAT('emp', p_emp);          -- name is built from the numeric id only

    SET @prov_sql = CONCAT('CREATE USER IF NOT EXISTS ', QUOTE(v_user), '@', QUOTE('localhost'),
                           ' IDENTIFIED BY ', QUOTE(p_password));
    PREPARE st FROM @prov_sql;  EXECUTE st;  DEALLOCATE PREPARE st;

    SET @prov_sql = CONCAT('GRANT ''role_employee'' TO ', QUOTE(v_user), '@', QUOTE('localhost'));
    PREPARE st FROM @prov_sql;  EXECUTE st;  DEALLOCATE PREPARE st;

    INSERT INTO db_user_map (emp_id, db_user) VALUES (p_emp, v_user)
    ON DUPLICATE KEY UPDATE db_user = VALUES(db_user);
END$$
DELIMITER ;

-- ---------------------------------------------------------------------
-- 4. accounts  (DEMO passwords - change them for any real deployment)
-- ---------------------------------------------------------------------
CREATE USER IF NOT EXISTS 'hr_admin'@'localhost' IDENTIFIED BY 'HrAdmin@2026!';
GRANT 'role_hr_admin' TO 'hr_admin'@'localhost';
SET DEFAULT ROLE 'role_hr_admin' TO 'hr_admin'@'localhost';

-- one login per sample employee:  emp1 / Emp@1#2026 ,  emp2 / Emp@2#2026 ...
CALL sp_provision_login(1,  'Emp@1#2026');
CALL sp_provision_login(2,  'Emp@2#2026');
CALL sp_provision_login(3,  'Emp@3#2026');
CALL sp_provision_login(4,  'Emp@4#2026');
CALL sp_provision_login(5,  'Emp@5#2026');
CALL sp_provision_login(6,  'Emp@6#2026');
CALL sp_provision_login(7,  'Emp@7#2026');
CALL sp_provision_login(8,  'Emp@8#2026');
CALL sp_provision_login(9,  'Emp@9#2026');
CALL sp_provision_login(10, 'Emp@10#2026');
CALL sp_provision_login(11, 'Emp@11#2026');
CALL sp_provision_login(12, 'Emp@12#2026');

-- ---------------------------------------------------------------------
-- 5. evidence
-- ---------------------------------------------------------------------
SHOW GRANTS FOR 'role_hr_admin';
SHOW GRANTS FOR 'role_employee';
SELECT emp_id, db_user FROM db_user_map ORDER BY emp_id;
~~~~

---

## 9. `sql/07_transactions.sql`

~~~~sql
-- =====================================================================
-- PHASE 4 : Transaction safety (COMMIT / ROLLBACK)
-- Requires : 01-06 executed
--
-- Every procedure below follows the same pattern:
--     DECLARE EXIT HANDLER FOR SQLEXCEPTION  ->  ROLLBACK + RESIGNAL
--     START TRANSACTION ... validations ... writes ... COMMIT
-- so a failure at ANY step leaves the database exactly as it was.
-- (sp_run_monthly_payroll in 02_routines_triggers.sql uses the same pattern.)
-- =====================================================================
USE payroll_db;

DROP PROCEDURE IF EXISTS sp_update_salary;
DROP PROCEDURE IF EXISTS sp_decide_leave;
DROP PROCEDURE IF EXISTS sp_add_employee;

DELIMITER $$

-- ---------------------------------------------------------------------
-- sp_update_salary : give an employee a new salary structure.
--   closes the current structure (effective_to = day before) and inserts the
--   new one - both or neither.
-- ---------------------------------------------------------------------
CREATE PROCEDURE sp_update_salary(IN p_emp INT UNSIGNED,
                                  IN p_basic DECIMAL(10,2), IN p_hra DECIMAL(10,2),
                                  IN p_allow DECIMAL(10,2), IN p_effective DATE)
BEGIN
    DECLARE v_cur_id   INT UNSIGNED DEFAULT NULL;
    DECLARE v_cur_from DATE         DEFAULT NULL;
    DECLARE v_exists   INT          DEFAULT 0;

    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        RESIGNAL;
    END;

    START TRANSACTION;

    SELECT COUNT(*) INTO v_exists FROM employee WHERE emp_id = p_emp AND status = 'ACTIVE';
    IF v_exists = 0 THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Salary update rejected: active employee not found';
    END IF;
    IF p_basic IS NULL OR p_basic <= 0 THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Salary update rejected: basic salary must be positive';
    END IF;
    IF p_hra < 0 OR p_allow < 0 THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Salary update rejected: HRA and allowances cannot be negative';
    END IF;

    -- lock the current structure row while we replace it
    SELECT salary_id, effective_from INTO v_cur_id, v_cur_from
      FROM salary
     WHERE emp_id = p_emp AND effective_to IS NULL
       FOR UPDATE;

    IF v_cur_id IS NOT NULL THEN
        IF p_effective <= v_cur_from THEN
            SIGNAL SQLSTATE '45000'
                SET MESSAGE_TEXT = 'Salary update rejected: effective date must be after the start of the current structure';
        END IF;
        UPDATE salary
           SET effective_to = DATE_SUB(p_effective, INTERVAL 1 DAY)
         WHERE salary_id = v_cur_id;
    END IF;

    INSERT INTO salary (emp_id, basic_salary, hra, allowances, effective_from, effective_to)
    VALUES (p_emp, p_basic, p_hra, p_allow, p_effective, NULL);

    COMMIT;
    SELECT 'Salary structure updated' AS result, p_emp AS emp_id, p_basic AS new_basic, p_effective AS effective_from;
END$$

-- ---------------------------------------------------------------------
-- sp_decide_leave : approve / reject a PENDING leave request
-- ---------------------------------------------------------------------
CREATE PROCEDURE sp_decide_leave(IN p_leave INT UNSIGNED, IN p_approver INT UNSIGNED,
                                 IN p_decision VARCHAR(10))
BEGIN
    DECLARE v_status VARCHAR(10) DEFAULT NULL;

    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        RESIGNAL;
    END;

    START TRANSACTION;

    IF p_decision NOT IN ('APPROVED', 'REJECTED') THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Decision rejected: decision must be APPROVED or REJECTED';
    END IF;

    SELECT status INTO v_status FROM leave_request WHERE leave_id = p_leave FOR UPDATE;
    IF v_status IS NULL THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Decision rejected: leave request not found';
    END IF;
    IF v_status <> 'PENDING' THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Decision rejected: leave request is not PENDING';
    END IF;

    -- the leave triggers re-validate overlap / self-approval / attendance clashes
    UPDATE leave_request
       SET status = p_decision, approved_by = p_approver
     WHERE leave_id = p_leave;

    COMMIT;
    SELECT 'Leave decision saved' AS result, p_leave AS leave_id, p_decision AS decision;
END$$

-- ---------------------------------------------------------------------
-- sp_add_employee : employee row + first salary structure, atomically
-- ---------------------------------------------------------------------
CREATE PROCEDURE sp_add_employee(IN p_code VARCHAR(12), IN p_name VARCHAR(100), IN p_email VARCHAR(120),
                                 IN p_phone VARCHAR(15), IN p_dept VARCHAR(60), IN p_designation VARCHAR(60),
                                 IN p_join DATE, IN p_basic DECIMAL(10,2), IN p_hra DECIMAL(10,2),
                                 IN p_allow DECIMAL(10,2), OUT p_emp_id INT UNSIGNED)
BEGIN
    DECLARE v_dept INT UNSIGNED DEFAULT NULL;

    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        RESIGNAL;
    END;

    START TRANSACTION;

    SELECT dept_id INTO v_dept FROM department WHERE dept_name = p_dept;
    IF v_dept IS NULL THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Employee rejected: unknown department';
    END IF;

    INSERT INTO employee (emp_code, full_name, email, phone, dept_id, designation, join_date)
    VALUES (p_code, p_name, p_email, p_phone, v_dept, p_designation, p_join);
    SET p_emp_id = LAST_INSERT_ID();

    INSERT INTO salary (emp_id, basic_salary, hra, allowances, effective_from, effective_to)
    VALUES (p_emp_id, p_basic, p_hra, p_allow, p_join, NULL);

    COMMIT;
END$$

DELIMITER ;

-- =====================================================================
-- Demonstration of explicit COMMIT / ROLLBACK
-- =====================================================================
SELECT '=== 1. ROLLBACK : a salary change is made, inspected, then undone ===' AS step;
SELECT emp_id, basic_salary FROM salary WHERE emp_id = 2 AND effective_to IS NULL;
START TRANSACTION;
    UPDATE salary SET basic_salary = basic_salary + 5000 WHERE emp_id = 2 AND effective_to IS NULL;
    SELECT 'inside the transaction (changed, not yet permanent)' AS state, emp_id, basic_salary
      FROM salary WHERE emp_id = 2 AND effective_to IS NULL;
ROLLBACK;
SELECT 'after ROLLBACK (back to the original value)' AS state, emp_id, basic_salary
  FROM salary WHERE emp_id = 2 AND effective_to IS NULL;

SELECT '=== 2. failed procedure call leaves no trace (negative salary) ===' AS step;
SELECT COUNT(*) AS salary_rows_before FROM salary WHERE emp_id = 2;
-- the next CALL is EXPECTED to fail with ERROR 1644 (45000); mysql continues (--force)
CALL sp_update_salary(2, -100.00, 0, 0, '2026-12-01');
SELECT COUNT(*) AS salary_rows_after FROM salary WHERE emp_id = 2;

SELECT '=== 3. COMMIT : valid raise for EMP002 effective 2026-12-01 ===' AS step;
CALL sp_update_salary(2, 42000.00, 16800.00, 4500.00, '2026-12-01');
SELECT salary_id, emp_id, basic_salary, effective_from, effective_to
  FROM salary WHERE emp_id = 2 ORDER BY effective_from;
SELECT * FROM audit_log ORDER BY log_id DESC LIMIT 3;
~~~~

---

## 10. `sql/08_tests.sql`

~~~~sql
-- =====================================================================
-- PHASE 4 : Test suite (valid, invalid and boundary cases)
-- Requires : 01-07 executed on a FRESH database (data as generated).
-- Run as   : root.   Re-run 01..08 from scratch to repeat the tests.
--
-- Harness
--   sp_run_test(id, category, description, sql, expected_error_substring)
--        executes sql; PASS when it fails with a message containing the
--        expected text, or (expected = NULL) when it succeeds.
--   sp_assert(id, category, description, 'SELECT <expr> INTO @t_actual ...', expected)
--        PASS when the value equals the expected text.
--        (decimal values are wrapped in CAST(... AS CHAR) inside the test so MySQL keeps the decimals)
-- Every result is stored in test_log and listed at the end.
--
-- NOTE: A01..A13 use dates in November 2026 (before the real "today") and
--       A06 uses CURDATE()+1, so the suite stays valid whenever it is run
--       after 2026-11-03.
-- =====================================================================
USE payroll_db;

DROP TABLE IF EXISTS test_log;
CREATE TABLE test_log (
    seq          INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    test_id      VARCHAR(8)   NOT NULL,
    category     VARCHAR(20)  NOT NULL,
    description  VARCHAR(200) NOT NULL,
    expected     VARCHAR(200) NOT NULL,
    actual       VARCHAR(500) NOT NULL,
    result       VARCHAR(4)   NOT NULL,
    run_at       DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB;

DROP PROCEDURE IF EXISTS sp_run_test;
DROP PROCEDURE IF EXISTS sp_assert;

DELIMITER $$

CREATE PROCEDURE sp_run_test(IN p_id VARCHAR(8), IN p_cat VARCHAR(20), IN p_desc VARCHAR(200),
                             IN p_sql TEXT, IN p_expect_err VARCHAR(200))
BEGIN
    DECLARE v_msg    TEXT DEFAULT NULL;
    DECLARE v_errno  INT  DEFAULT NULL;
    DECLARE v_actual VARCHAR(500);
    DECLARE v_pass   VARCHAR(4);

    DECLARE CONTINUE HANDLER FOR SQLEXCEPTION
    BEGIN
        GET DIAGNOSTICS CONDITION 1 v_msg = MESSAGE_TEXT, v_errno = MYSQL_ERRNO;
    END;

    SET @t_sql = p_sql;
    PREPARE st FROM @t_sql;
    EXECUTE st;
    DEALLOCATE PREPARE st;

    IF v_msg IS NULL THEN
        SET v_actual = 'OK (statement succeeded)';
        SET v_pass   = IF(p_expect_err IS NULL, 'PASS', 'FAIL');
    ELSE
        SET v_actual = CONCAT('ERROR ', v_errno, ': ', LEFT(v_msg, 300));
        SET v_pass   = IF(p_expect_err IS NOT NULL AND LOCATE(p_expect_err, v_msg) > 0, 'PASS', 'FAIL');
    END IF;

    INSERT INTO test_log (test_id, category, description, expected, actual, result)
    VALUES (p_id, p_cat, p_desc,
            IF(p_expect_err IS NULL, 'success', CONCAT('error containing: ', p_expect_err)),
            v_actual, v_pass);
END$$

CREATE PROCEDURE sp_assert(IN p_id VARCHAR(8), IN p_cat VARCHAR(20), IN p_desc VARCHAR(200),
                           IN p_select TEXT, IN p_expected VARCHAR(200))
BEGIN
    DECLARE v_msg    TEXT DEFAULT NULL;
    DECLARE v_actual VARCHAR(500) DEFAULT NULL;

    DECLARE CONTINUE HANDLER FOR SQLEXCEPTION
    BEGIN
        GET DIAGNOSTICS CONDITION 1 v_msg = MESSAGE_TEXT;
    END;

    SET @t_actual = NULL;
    SET @t_sql = p_select;
    PREPARE st FROM @t_sql;
    EXECUTE st;
    DEALLOCATE PREPARE st;

    SET v_actual = IF(v_msg IS NULL, CAST(@t_actual AS CHAR), CONCAT('ERROR: ', LEFT(v_msg, 300)));

    INSERT INTO test_log (test_id, category, description, expected, actual, result)
    VALUES (p_id, p_cat, p_desc, p_expected, COALESCE(v_actual, 'NULL'),
            IF(v_msg IS NULL AND v_actual = p_expected, 'PASS', 'FAIL'));
END$$

DELIMITER ;

-- =====================================================================
-- F : stored functions (valid + boundary + invalid)
-- =====================================================================
CALL sp_assert('F01','function','Working days Aug-2026 (31 days, starts Saturday)',
    "SELECT fn_working_days(2026,8) INTO @t_actual", '21');
CALL sp_assert('F02','function','Working days Feb-2026 (boundary: 28-day month = exactly 4 weeks)',
    "SELECT fn_working_days(2026,2) INTO @t_actual", '20');
CALL sp_assert('F03','function','Working days Sep-2026',
    "SELECT fn_working_days(2026,9) INTO @t_actual", '22');
CALL sp_assert('F04','function','Tax at exactly the 3,00,000 annual limit (boundary) = 0',
    "SELECT CAST(fn_monthly_tax(25000) AS CHAR) INTO @t_actual", '0.00');
CALL sp_assert('F05','function','Tax, annual 6,00,000 (one slab): 5% of 3,00,000 / 12',
    "SELECT CAST(fn_monthly_tax(50000) AS CHAR) INTO @t_actual", '1250.00');
CALL sp_assert('F06','function','Tax, annual 12,00,000 (three slabs) = 80,000 / 12',
    "SELECT CAST(fn_monthly_tax(100000) AS CHAR) INTO @t_actual", '6666.67');
CALL sp_run_test('F07','function','Tax on a negative gross is rejected',
    "SELECT fn_monthly_tax(-1)", 'cannot be negative');
CALL sp_assert('F08','function','Salary structure changes on the revision date (emp 4: 30-Sep vs 01-Oct)',
    "SELECT (fn_salary_on(4,'2026-10-01') <> fn_salary_on(4,'2026-09-30')) INTO @t_actual", '1');

-- =====================================================================
-- A : attendance triggers
-- =====================================================================
CALL sp_run_test('A01','attendance','Valid attendance entry (weekday, check-out after check-in)',
    "INSERT INTO attendance (emp_id,att_date,check_in,check_out,status) VALUES (3,'2026-11-02','09:00:00','18:00:00','PRESENT')", NULL);
CALL sp_run_test('A02','attendance','Duplicate attendance entry (same employee + date)',
    "INSERT INTO attendance (emp_id,att_date,check_in,check_out,status) VALUES (3,'2026-11-02','09:10:00','18:00:00','PRESENT')", 'Duplicate entry');
CALL sp_run_test('A03','attendance','Boundary: check-in exactly 09:30:00 is accepted',
    "INSERT INTO attendance (emp_id,att_date,check_in,check_out,status) VALUES (4,'2026-11-02','09:30:00','18:00:00','PRESENT')", NULL);
CALL sp_assert('A03b','attendance','... and is NOT a late mark (status stays PRESENT)',
    "SELECT status INTO @t_actual FROM attendance WHERE emp_id=4 AND att_date='2026-11-02'", 'PRESENT');
CALL sp_run_test('A04','attendance','Boundary: check-in 09:30:01 is accepted',
    "INSERT INTO attendance (emp_id,att_date,check_in,check_out,status) VALUES (5,'2026-11-02','09:30:01','18:00:00','PRESENT')", NULL);
CALL sp_assert('A04b','attendance','... and is automatically converted to LATE',
    "SELECT status INTO @t_actual FROM attendance WHERE emp_id=5 AND att_date='2026-11-02'", 'LATE');
CALL sp_run_test('A05','attendance','Attendance on a Saturday is rejected',
    "INSERT INTO attendance (emp_id,att_date,check_in,check_out,status) VALUES (3,'2026-11-07','09:00:00','18:00:00','PRESENT')", 'weekend');
CALL sp_run_test('A06','attendance','Attendance dated tomorrow (future) is rejected',
    "INSERT INTO attendance (emp_id,att_date,check_in,check_out,status) VALUES (3,DATE_ADD(CURDATE(),INTERVAL 1 DAY),'09:00:00','18:00:00','PRESENT')", 'future date');
CALL sp_run_test('A07','attendance','Check-out earlier than check-in is rejected',
    "INSERT INTO attendance (emp_id,att_date,check_in,check_out,status) VALUES (6,'2026-11-02','10:00:00','09:00:00','PRESENT')", 'check_out must be later');
CALL sp_run_test('A08','attendance','Attendance before the employee joined is rejected (emp 9 joined 2024-01-08)',
    "INSERT INTO attendance (emp_id,att_date,check_in,check_out,status) VALUES (9,'2023-12-04','09:00:00','18:00:00','PRESENT')", 'before the employee join date');
CALL sp_run_test('A09','attendance','PRESENT on a day covered by an approved leave is rejected',
    "INSERT INTO attendance (emp_id,att_date,check_in,check_out,status) VALUES (3,'2026-08-12','09:00:00','18:00:00','PRESENT')", 'conflicts with an approved leave');
CALL sp_run_test('A10','attendance','ON_LEAVE without any approved leave is rejected',
    "INSERT INTO attendance (emp_id,att_date,check_in,check_out,status) VALUES (6,'2026-11-03',NULL,NULL,'ON_LEAVE')", 'no approved leave found');
CALL sp_run_test('A11','attendance','Attendance for an unknown employee id is rejected',
    "INSERT INTO attendance (emp_id,att_date,check_in,check_out,status) VALUES (9999,'2026-11-02','09:00:00','18:00:00','PRESENT')", 'Unknown employee');
CALL sp_run_test('A12','attendance','PRESENT without a check-in time is rejected',
    "INSERT INTO attendance (emp_id,att_date,check_in,check_out,status) VALUES (7,'2026-11-02',NULL,NULL,'PRESENT')", 'check_in is required');
CALL sp_run_test('A13','attendance','Clean-up of the November test rows',
    "DELETE FROM attendance WHERE att_date = '2026-11-02'", NULL);
CALL sp_assert('A13b','attendance','... no November rows remain',
    "SELECT COUNT(*) INTO @t_actual FROM attendance WHERE att_date >= '2026-11-01'", '0');

-- =====================================================================
-- L : leave triggers / procedure
-- =====================================================================
CALL sp_run_test('L01','leave','Request overlapping an approved leave is rejected (emp 3, 13-14 Aug vs 12-13 Aug)',
    "INSERT INTO leave_request (emp_id,leave_type,start_date,end_date,status,reason) VALUES (3,'CASUAL','2026-08-13','2026-08-14','PENDING','TEST')", 'overlap');
CALL sp_run_test('L02','leave','end_date before start_date is rejected',
    "INSERT INTO leave_request (emp_id,leave_type,start_date,end_date,status,reason) VALUES (8,'CASUAL','2026-11-10','2026-11-09','PENDING','TEST')", 'earlier than start_date');
CALL sp_run_test('L03','leave','Boundary: one-day leave (start = end) is accepted',
    "INSERT INTO leave_request (emp_id,leave_type,start_date,end_date,status,reason) VALUES (8,'CASUAL','2026-11-16','2026-11-16','PENDING','TEST')", NULL);
CALL sp_run_test('L04','leave','Boundary: leave starting the day after an approved leave is NOT an overlap',
    "INSERT INTO leave_request (emp_id,leave_type,start_date,end_date,status,reason) VALUES (3,'CASUAL','2026-08-14','2026-08-14','PENDING','TEST')", NULL);
CALL sp_run_test('L05','leave','Self-approval is rejected',
    "INSERT INTO leave_request (emp_id,leave_type,start_date,end_date,status,reason,approved_by) VALUES (9,'CASUAL','2026-11-23','2026-11-23','APPROVED','TEST',9)", 'cannot approve their own');
CALL sp_run_test('L06','leave','Deciding an already-approved request (id 1) is rejected',
    "CALL sp_decide_leave(1,1,'APPROVED')", 'not PENDING');
CALL sp_run_test('L07','leave','Approving leave (id 7) on a day the employee was present is rejected',
    "CALL sp_decide_leave(7,1,'APPROVED')", 'attendance already recorded');
CALL sp_assert('L07b','leave','... and the failed approval was rolled back (still PENDING)',
    "SELECT status INTO @t_actual FROM leave_request WHERE leave_id = 7", 'PENDING');
CALL sp_run_test('L08','leave','Valid approval of pending request id 9 (emp 12, 2-3 Nov) by HR manager',
    "CALL sp_decide_leave(9,1,'APPROVED')", NULL);
CALL sp_assert('L08b','leave','... status is now APPROVED',
    "SELECT status INTO @t_actual FROM leave_request WHERE leave_id = 9", 'APPROVED');
CALL sp_run_test('L09','leave','A new request overlapping the just-approved leave is rejected',
    "INSERT INTO leave_request (emp_id,leave_type,start_date,end_date,status,reason) VALUES (12,'SICK','2026-11-03','2026-11-04','PENDING','TEST')", 'overlap');
CALL sp_run_test('L10','leave','Clean-up of the TEST leave rows',
    "DELETE FROM leave_request WHERE reason = 'TEST'", NULL);

-- =====================================================================
-- S : salary (negative values, invalid dates, constraints, rollback)
-- =====================================================================
CALL sp_run_test('S01','salary','NEGATIVE salary via sp_update_salary is rejected',
    "CALL sp_update_salary(4,-5000.00,0,0,'2026-12-01')", 'must be positive');
CALL sp_assert('S01b','salary','... transaction rolled back: emp 4 still has 2 salary rows',
    "SELECT COUNT(*) INTO @t_actual FROM salary WHERE emp_id = 4", '2');
CALL sp_run_test('S02','salary','Boundary: new structure effective ON the current start date is rejected',
    "CALL sp_update_salary(4,70000.00,28000.00,9000.00,'2026-10-01')", 'effective date must be after');
CALL sp_assert('S02b','salary','... still 2 rows and the current structure is still open-ended',
    "SELECT COUNT(*) INTO @t_actual FROM salary WHERE emp_id = 4 AND effective_to IS NULL", '1');
CALL sp_run_test('S03','salary','Salary update for a non-existent employee is rejected',
    "CALL sp_update_salary(99999,50000.00,0,0,'2026-12-01')", 'active employee not found');
CALL sp_run_test('S04','salary','Valid salary revision (emp 7, effective 2026-11-01) is committed',
    "CALL sp_update_salary(7,55000.00,22000.00,5000.00,'2026-11-01')", NULL);
CALL sp_assert('S04b','salary','... old structure was closed the day before (2026-10-31)',
    "SELECT effective_to INTO @t_actual FROM salary WHERE emp_id = 7 AND effective_from < '2026-11-01'", '2026-10-31');
CALL sp_run_test('S05','salary','Direct INSERT of a negative basic salary violates the CHECK constraint',
    "INSERT INTO salary (emp_id,basic_salary,hra,allowances,effective_from) VALUES (5,-100.00,0,0,'2027-01-01')", 'chk_salary_basic');
CALL sp_run_test('S06','salary','Boundary: basic salary = 0 violates the CHECK constraint',
    "INSERT INTO salary (emp_id,basic_salary,hra,allowances,effective_from) VALUES (5,0.00,0,0,'2027-01-01')", 'chk_salary_basic');

-- =====================================================================
-- P : payroll (duplicates, integrity, atomic batch rollback)
-- =====================================================================
CALL sp_run_test('P01','payroll','Generating a payslip twice for the same month is rejected',
    "CALL sp_generate_payroll(3,2026,8)", 'already generated');
CALL sp_run_test('P02','payroll','Invalid month (13) is rejected',
    "CALL sp_run_monthly_payroll(2026,13)", 'invalid year or month');
CALL sp_run_test('P03','payroll','Payslip pointing at ANOTHER employee''s salary row violates the composite FK',
    "INSERT INTO payroll (emp_id,salary_id,pay_year,pay_month,working_days,paid_days,unpaid_days,gross_earned,pf_deduction,tax_deduction,net_pay) VALUES (3,(SELECT salary_id FROM salary WHERE emp_id=4 LIMIT 1),2027,1,20,20,0,1,0,0,1)", 'foreign key constraint fails');
CALL sp_run_test('P04','payroll','Negative net pay violates the CHECK constraint',
    "INSERT INTO payroll (emp_id,salary_id,pay_year,pay_month,working_days,paid_days,unpaid_days,gross_earned,pf_deduction,tax_deduction,net_pay) VALUES (3,(SELECT salary_id FROM salary WHERE emp_id=3 LIMIT 1),2027,1,20,20,0,1,0,0,-5)", 'chk_payroll_money');

-- atomic batch: employee 13 has NO salary structure => whole October run must roll back
CALL sp_run_test('P05','payroll','Setup: add employee EMP999 WITHOUT a salary structure',
    "INSERT INTO employee (emp_code,full_name,email,dept_id,designation,join_date) VALUES ('EMP999','Temp Intern','temp.intern@technova.example',(SELECT dept_id FROM department WHERE dept_name='Sales'),'Intern','2026-01-01')", NULL);
CALL sp_run_test('P06','payroll','Monthly payroll batch fails on the employee without salary',
    "CALL sp_run_monthly_payroll(2026,10)", 'No salary structure');
CALL sp_assert('P06b','payroll','... ROLLBACK: the 12 payslips generated before the failure were undone',
    "SELECT COUNT(*) INTO @t_actual FROM payroll WHERE pay_year=2026 AND pay_month=10", '0');
CALL sp_run_test('P07','payroll','Setup undone: delete EMP999',
    "DELETE FROM employee WHERE emp_code = 'EMP999'", NULL);
CALL sp_run_test('P08','payroll','October payroll batch now succeeds',
    "CALL sp_run_monthly_payroll(2026,10)", NULL);
CALL sp_assert('P08b','payroll','... COMMIT: 12 payslips exist for October',
    "SELECT COUNT(*) INTO @t_actual FROM payroll WHERE pay_year=2026 AND pay_month=10", '12');
CALL sp_assert('P08c','payroll','... emp 4 October payslip used the REVISED salary (basic 66000)',
    "SELECT CAST(s.basic_salary AS CHAR) INTO @t_actual FROM payroll p JOIN salary s ON s.salary_id=p.salary_id WHERE p.emp_id=4 AND p.pay_year=2026 AND p.pay_month=10", '66000.00');
CALL sp_assert('P08d','payroll','... emp 4 September payslip used the OLD salary (basic 60000)',
    "SELECT CAST(s.basic_salary AS CHAR) INTO @t_actual FROM payroll p JOIN salary s ON s.salary_id=p.salary_id WHERE p.emp_id=4 AND p.pay_year=2026 AND p.pay_month=9", '60000.00');

-- =====================================================================
-- RESULTS
-- =====================================================================
SELECT '=================== TEST RESULTS ===================' AS summary;
SELECT test_id, category, result, description FROM test_log ORDER BY seq;
SELECT '--- details of every test that did not pass (empty = all passed) ---' AS summary;
SELECT test_id, description, expected, actual FROM test_log WHERE result <> 'PASS' ORDER BY seq;
SELECT result, COUNT(*) AS number_of_tests FROM test_log GROUP BY result;
~~~~

---

## 11. `sql/09_verify_expected.sql`

~~~~sql
-- =====================================================================
-- Cross-check: payroll computed by the SQL procedures vs an INDEPENDENT
-- Python calculation (tools/generate_sample_data.py).  GENERATED FILE.
-- Run AFTER 08_tests.sql (which generates the October payroll).
-- Tolerance: 0.01 (rounding differences between DECIMAL and Python Decimal).
-- =====================================================================
USE payroll_db;
DROP TEMPORARY TABLE IF EXISTS expected_payroll;
CREATE TEMPORARY TABLE expected_payroll (
  emp_code VARCHAR(12), pay_year SMALLINT, pay_month TINYINT, working_days INT,
  paid_days DECIMAL(4,1), gross_earned DECIMAL(12,2), pf_deduction DECIMAL(12,2),
  tax_deduction DECIMAL(12,2), net_pay DECIMAL(12,2));
INSERT INTO expected_payroll VALUES
('EMP001', 2026, 8, 21, 21, 138000.00, 10800.00, 15566.67, 111633.33),
('EMP002', 2026, 8, 21, 19.0, 51752.38, 4125.71, 1337.62, 46289.05),
('EMP003', 2026, 8, 21, 19.5, 137428.57, 10585.71, 15395.24, 111447.62),
('EMP004', 2026, 8, 21, 20.5, 89809.52, 7028.57, 5138.09, 77642.86),
('EMP005', 2026, 8, 21, 21, 78800.00, 6240.00, 3713.33, 68846.67),
('EMP006', 2026, 8, 21, 19.5, 161571.43, 12257.14, 22638.10, 126676.19),
('EMP007', 2026, 8, 21, 19, 65323.81, 5211.43, 2365.71, 57746.67),
('EMP008', 2026, 8, 21, 19.5, 121642.86, 9471.43, 10995.24, 101176.19),
('EMP009', 2026, 8, 21, 19.5, 50142.86, 3900.00, 1257.14, 44985.72),
('EMP010', 2026, 8, 21, 20.5, 97619.05, 7614.29, 6309.52, 83695.24),
('EMP011', 2026, 8, 21, 19.5, 77071.43, 6128.57, 3540.48, 67402.38),
('EMP012', 2026, 8, 21, 20, 105523.81, 8228.57, 7771.43, 89523.81),
('EMP001', 2026, 9, 22, 20.0, 125454.55, 9818.18, 11803.03, 103833.34),
('EMP002', 2026, 9, 22, 21, 54600.00, 4352.73, 1480.00, 48767.27),
('EMP003', 2026, 9, 22, 20, 134545.45, 10363.64, 14530.30, 109651.51),
('EMP004', 2026, 9, 22, 21.5, 89909.09, 7036.36, 5153.03, 77719.70),
('EMP005', 2026, 9, 22, 21.5, 77009.09, 6098.18, 3534.24, 67376.67),
('EMP006', 2026, 9, 22, 20, 158181.82, 12000.00, 21621.21, 124560.61),
('EMP007', 2026, 9, 22, 20, 65636.36, 5236.36, 2396.97, 58003.03),
('EMP008', 2026, 9, 22, 22, 131000.00, 10200.00, 13466.67, 107333.33),
('EMP009', 2026, 9, 22, 19.5, 47863.64, 3722.73, 1143.18, 42997.73),
('EMP010', 2026, 9, 22, 19.5, 88636.36, 6913.64, 4962.12, 76760.60),
('EMP011', 2026, 9, 22, 21.0, 79227.27, 6300.00, 3756.06, 69171.21),
('EMP012', 2026, 9, 22, 21.5, 108281.82, 8443.64, 8323.03, 91515.15),
('EMP001', 2026, 10, 22, 20.0, 125454.55, 9818.18, 11803.03, 103833.34),
('EMP002', 2026, 10, 22, 20.5, 53300.00, 4249.09, 1415.00, 47635.91),
('EMP003', 2026, 10, 22, 22, 148000.00, 11400.00, 18566.67, 118033.33),
('EMP004', 2026, 10, 22, 22, 101400.00, 7920.00, 6946.67, 86533.33),
('EMP005', 2026, 10, 22, 21, 75218.18, 5956.36, 3355.15, 65906.67),
('EMP006', 2026, 10, 22, 20.5, 162136.36, 12300.00, 22807.57, 127028.79),
('EMP007', 2026, 10, 22, 22, 72200.00, 5760.00, 3053.33, 63386.67),
('EMP008', 2026, 10, 22, 22, 131000.00, 10200.00, 13466.67, 107333.33),
('EMP009', 2026, 10, 22, 21, 51545.45, 4009.09, 1327.27, 46209.09),
('EMP010', 2026, 10, 22, 21, 95454.55, 7445.45, 5984.85, 82024.25),
('EMP011', 2026, 10, 22, 21, 79227.27, 6300.00, 3756.06, 69171.21),
('EMP012', 2026, 10, 22, 22, 110800.00, 8640.00, 8826.67, 93333.33);

SELECT COUNT(*) AS expected_rows,
       (SELECT COUNT(*) FROM payroll) AS payroll_rows_in_db FROM expected_payroll;

SELECT '--- rows where DB and Python disagree (empty = everything matches) ---' AS check_name;
SELECT x.emp_code, x.pay_year, x.pay_month,
       p.paid_days AS db_paid, x.paid_days AS py_paid,
       p.gross_earned AS db_gross, x.gross_earned AS py_gross,
       p.pf_deduction AS db_pf, x.pf_deduction AS py_pf,
       p.tax_deduction AS db_tax, x.tax_deduction AS py_tax,
       p.net_pay AS db_net, x.net_pay AS py_net
  FROM expected_payroll x
  JOIN employee e ON e.emp_code = x.emp_code
  LEFT JOIN payroll p ON p.emp_id = e.emp_id AND p.pay_year = x.pay_year AND p.pay_month = x.pay_month
 WHERE p.payroll_id IS NULL
    OR p.working_days <> x.working_days
    OR p.paid_days <> x.paid_days
    OR ABS(p.gross_earned - x.gross_earned) > 0.01
    OR ABS(p.pf_deduction - x.pf_deduction) > 0.01
    OR ABS(p.tax_deduction - x.tax_deduction) > 0.01
    OR ABS(p.net_pay - x.net_pay) > 0.01;

SELECT COUNT(*) AS matching_payslips
  FROM expected_payroll x
  JOIN employee e ON e.emp_code = x.emp_code
  JOIN payroll p ON p.emp_id = e.emp_id AND p.pay_year = x.pay_year AND p.pay_month = x.pay_month
 WHERE p.working_days = x.working_days AND p.paid_days = x.paid_days
   AND ABS(p.gross_earned - x.gross_earned) <= 0.01 AND ABS(p.pf_deduction - x.pf_deduction) <= 0.01
   AND ABS(p.tax_deduction - x.tax_deduction) <= 0.01 AND ABS(p.net_pay - x.net_pay) <= 0.01;
~~~~

---

## 12. `tests/README.md`

~~~~markdown
# Test assets

| File | Run as | What it proves |
|------|--------|----------------|
| `../sql/08_tests.sql` | root | 50+ self-checking tests (valid / invalid / boundary) for functions, triggers, constraints, transactions. Results land in table `test_log`. |
| `rbac_employee_tests.sql` | `emp3` | employee sees only own data; base tables, writes, procedures, DDL are denied |
| `rbac_hr_tests.sql` | `hr_admin` | HR has full data access + procedures, but no DDL / user management |
| `../sql/09_verify_expected.sql` | root | DB payroll == independent Python calculation (36 payslips) |

`../run_all.sh` runs everything in order and stores each output in `../output_traces/`.
~~~~

---

## 13. `tests/rbac_hr_tests.sql`

~~~~sql
-- =====================================================================
-- PHASE 4 : RBAC tests, run as the HR / ADMIN login (hr_admin)
--   mysql --force --table -v -u hr_admin -p'HrAdmin@2026!' payroll_db < tests/rbac_hr_tests.sql
-- =====================================================================
SELECT CURRENT_USER() AS logged_in_as, CURRENT_ROLE() AS active_role;

-- ---- allowed: full data access --------------------------------------
-- EXPECTED: 12 employees
SELECT COUNT(*) AS employees_visible FROM employee;
-- EXPECTED: every employee's salary
SELECT e.emp_code, e.full_name, s.basic_salary FROM salary s JOIN employee e ON e.emp_id = s.emp_id WHERE s.effective_to IS NULL ORDER BY e.emp_code;
-- EXPECTED: report procedures work
CALL sp_rpt_monthly_attendance(2026, 10);
-- EXPECTED: transactional write works (then is visible)
CALL sp_update_salary(9, 38000.00, 15200.00, 5000.00, '2026-12-01');
SELECT * FROM audit_log ORDER BY log_id DESC LIMIT 3;

-- ---- NOT allowed even for HR (least privilege) ----------------------
-- EXPECTED: ERROR 1142 (DROP / CREATE / ALTER denied)
DROP TABLE payroll;
ALTER TABLE employee ADD COLUMN hacked INT;
-- EXPECTED: ERROR 1227 (needs CREATE USER privilege)
CREATE USER 'someone'@'localhost' IDENTIFIED BY 'Passw0rd!2026';
-- EXPECTED: ERROR 1044/1142 (cannot touch the mysql system schema)
SELECT user, host FROM mysql.user;
~~~~

---

## 14. `tests/rbac_employee_tests.sql`

~~~~sql
-- =====================================================================
-- PHASE 4 : RBAC tests, run as an ordinary EMPLOYEE login (emp3 = Ananya Iyer)
--   mysql --force --table -v -u emp3 -p'Emp@3#2026' payroll_db < tests/rbac_employee_tests.sql
-- "--force" keeps going after an error, because most statements below are
-- EXPECTED to be rejected.  The expected outcome is written above each one.
-- =====================================================================
SET ROLE ALL;
SELECT CURRENT_USER() AS logged_in_as, CURRENT_ROLE() AS active_role;

-- ---- allowed: only her own data -------------------------------------
-- EXPECTED: exactly 1 row (EMP003)
SELECT * FROM v_my_profile;
-- EXPECTED: 65 rows (every weekday 3 Aug - 30 Oct), all with emp_code EMP003
SELECT COUNT(*) AS my_attendance_rows, MIN(emp_code) AS only_code, MAX(emp_code) AS also_only_code FROM v_my_attendance;
-- EXPECTED: her own approved leave (12-13 Aug)
SELECT * FROM v_my_leaves;
-- EXPECTED: her own payslips only (Aug, Sep, Oct)
SELECT emp_code, pay_period, gross_earned, tax_deduction, net_pay FROM v_my_payroll ORDER BY pay_period;

-- ---- unauthorised: another employee's records -----------------------
-- EXPECTED: empty set (0 rows) - the view only ever returns her own rows
SELECT * FROM v_my_payroll WHERE emp_code = 'EMP008';
SELECT * FROM v_my_profile WHERE emp_code <> 'EMP003';

-- ---- unauthorised: base tables --------------------------------------
-- EXPECTED for each: ERROR 1142 (42000): SELECT command denied
SELECT * FROM employee;
SELECT * FROM salary;
SELECT * FROM payroll;
SELECT * FROM attendance;
SELECT * FROM db_user_map;
SELECT * FROM audit_log;

-- ---- unauthorised: any write ----------------------------------------
-- EXPECTED for each: ERROR 1142 (42000): INSERT/UPDATE/DELETE command denied
INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES (3, '2026-11-02', '09:00:00', '18:00:00', 'PRESENT');
UPDATE salary SET basic_salary = 999999 WHERE emp_id = 3;
DELETE FROM payroll;
-- EXPECTED: ERROR 1142 (the view only grants SELECT)
UPDATE v_my_payroll SET net_pay = 999999;

-- ---- unauthorised: business procedures ------------------------------
-- EXPECTED for each: ERROR 1370 (42000): execute command denied
CALL sp_update_salary(3, 999999.00, 0, 0, '2026-12-01');
CALL sp_run_monthly_payroll(2026, 11);
CALL sp_decide_leave(9, 3, 'APPROVED');
CALL sp_provision_login(3, 'Hacked@12345');
CALL sp_rpt_salary_slip(NULL, 2026, 8);

-- ---- unauthorised: schema / account management ----------------------
-- EXPECTED: ERROR 1142 (DROP denied) and ERROR 1227 (CREATE USER needs privilege)
DROP TABLE payroll;
CREATE USER 'intruder'@'localhost' IDENTIFIED BY 'Passw0rd!2026';
GRANT ALL PRIVILEGES ON payroll_db.* TO CURRENT_USER();
~~~~

---

## 15. `app/requirements.txt`

~~~~text
mysql-connector-python>=8.0
~~~~

---

## 16. `app/payroll_cli.py`

~~~~python
#!/usr/bin/env python3
"""
Payroll & Attendance System - role-based command line application (Phase 5)

* Log in with a MySQL account.  The role is read from the database
  (role_hr_admin or role_employee) - the application does not decide what you
  may do; MySQL does (Phase 4 RBAC).
* Every business rule (validation, tax, transactions) lives in the database
  (Phases 1-4).  This program only calls the same tables, views and stored
  procedures - it never re-implements them.

Run:   python app/payroll_cli.py
Demo logins (created by sql/06_security_rbac.sql):
       hr_admin / HrAdmin@2026!          (HR / Admin)
       emp3     / Emp@3#2026             (Employee, Ananya Iyer)   emp1..emp12 exist
"""
import datetime as dt
import getpass
import os
import sys
import warnings

try:
    import mysql.connector
    from mysql.connector import Error
except ImportError:                                    # pragma: no cover
    sys.exit("mysql-connector-python is missing.  Install it with:\n"
             "    pip install -r app/requirements.txt")

warnings.filterwarnings("ignore", category=DeprecationWarning)   # connector deprecation notice is harmless
DB_NAME = os.environ.get("PAYROLL_DB", "payroll_db")


# --------------------------------------------------------------------------- helpers
def show_table(columns, rows):
    """Print rows as an aligned text table."""
    if not rows:
        print("  (no rows)")
        return
    data = [[("" if v is None else str(v)) for v in row] for row in rows]
    widths = [max(len(str(c)), *(len(r[i]) for r in data)) for i, c in enumerate(columns)]
    line = "+-" + "-+-".join("-" * w for w in widths) + "-+"
    print(line)
    print("| " + " | ".join(str(c).ljust(w) for c, w in zip(columns, widths)) + " |")
    print(line)
    for r in data:
        print("| " + " | ".join(r[i].ljust(widths[i]) for i in range(len(columns))) + " |")
    print(line)
    print(f"  {len(rows)} row(s)")


def query(conn, sql, params=None):
    cur = conn.cursor()
    cur.execute(sql, params or ())
    cols = [c[0] for c in cur.description] if cur.description else []
    rows = cur.fetchall() if cur.description else []
    cur.close()
    show_table(cols, rows)


def call(conn, proc, args=()):
    """Call a stored procedure, print every result set it returns, commit."""
    cur = conn.cursor()
    try:
        cur.callproc(proc, args)
        for result in cur.stored_results():
            show_table(result.column_names, result.fetchall())
        conn.commit()
    except Error:
        conn.rollback()
        raise
    finally:
        cur.close()


def guarded(fn):
    """Show database errors (trigger / constraint / privilege) in plain words."""
    def wrapper(conn, *a, **kw):
        try:
            return fn(conn, *a, **kw)
        except Error as exc:
            print(f"\n  [DATABASE REJECTED THE REQUEST]  error {exc.errno}: {exc.msg}\n")
        except ValueError as exc:
            print(f"\n  [INVALID INPUT]  {exc}\n")
    return wrapper


def ask(prompt, default=None):
    text = input(f"{prompt}" + (f" [{default}]" if default is not None else "") + ": ").strip()
    return text if text else (default if default is not None else "")


def ask_int(prompt, default=None):
    raw = ask(prompt, default)
    try:
        return int(raw)
    except ValueError:
        raise ValueError(f"'{raw}' is not a whole number")


def ask_date(prompt, default=None):
    raw = ask(prompt + " (YYYY-MM-DD)", default)
    try:
        return dt.date.fromisoformat(raw)
    except ValueError:
        raise ValueError(f"'{raw}' is not a valid date (use YYYY-MM-DD)")


def ask_money(prompt):
    raw = ask(prompt)
    try:
        return float(raw)
    except ValueError:
        raise ValueError(f"'{raw}' is not a number")


def ask_period():
    today = dt.date.today()
    return ask_int("Year", today.year), ask_int("Month (1-12)", today.month)


def banner(title):
    print("\n" + "=" * 64 + f"\n  {title}\n" + "=" * 64)


# --------------------------------------------------------------------------- login
def login():
    banner("Payroll & Attendance System  -  TechNova Solutions")
    host = ask("MySQL host", "localhost")
    user = ask("Username")
    password = getpass.getpass("Password: ")
    # Connect WITHOUT selecting the database: an employee's privileges come from a role
    # that is not active yet, so MySQL would refuse "USE payroll_db" at connect time.
    conn = mysql.connector.connect(host=host, user=user, password=password, autocommit=False)
    cur = conn.cursor()
    cur.execute("SET ROLE ALL")
    cur.execute(f"USE `{DB_NAME}`")
    cur.execute("SELECT CURRENT_ROLE()")
    role_text = cur.fetchone()[0] or ""
    cur.close()
    if "role_hr_admin" in role_text:
        role = "HR"
    elif "role_employee" in role_text:
        role = "EMPLOYEE"
    else:
        conn.close()
        raise SystemExit("This account has no payroll role - access denied.")
    return conn, user, role


# --------------------------------------------------------------------------- HR / ADMIN
@guarded
def hr_list_employees(conn):
    query(conn, """SELECT e.emp_id, e.emp_code, e.full_name, d.dept_name, e.designation,
                          e.join_date, e.status
                     FROM employee e JOIN department d ON d.dept_id = e.dept_id
                    ORDER BY e.emp_id""")


@guarded
def hr_add_employee(conn):
    print("Add a new employee (employee row + first salary structure, one transaction)")
    code = ask("Employee code (e.g. EMP013)")
    name = ask("Full name")
    email = ask("Email")
    phone = ask("Phone", "")
    query(conn, "SELECT dept_name FROM department ORDER BY dept_name")
    dept = ask("Department (as listed)")
    desig = ask("Designation")
    join = ask_date("Join date")
    basic = ask_money("Basic salary (monthly)")
    hra = ask_money("HRA")
    allow = ask_money("Allowances")
    cur = conn.cursor()
    try:
        res = cur.callproc("sp_add_employee", (code, name, email, phone or None, dept, desig,
                                               join, basic, hra, allow, 0))
        new_id = res[-1]
        conn.commit()
    finally:
        cur.close()
    print(f"\n  Employee created with emp_id = {new_id}")
    if ask("Create a login for this employee now? (y/n)", "y").lower().startswith("y"):
        pwd = getpass.getpass("  Choose an initial password (min 8 chars): ")
        call(conn, "sp_provision_login", (new_id, pwd))
        print(f"  Login 'emp{new_id}' created.")


@guarded
def hr_mark_attendance(conn):
    emp = ask_int("Employee id")
    day = ask_date("Date", dt.date.today().isoformat())
    status = ask("Status (PRESENT/LATE/HALF_DAY/ABSENT/ON_LEAVE)", "PRESENT").upper()
    cin = cout = None
    if status in ("PRESENT", "LATE", "HALF_DAY"):
        cin = ask("Check-in  (HH:MM:SS)", "09:00:00")
        cout = ask("Check-out (HH:MM:SS, blank = none)", "") or None
    cur = conn.cursor()
    try:
        cur.execute("INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) "
                    "VALUES (%s, %s, %s, %s, %s)", (emp, day, cin, cout, status))
        conn.commit()
        cur.execute("SELECT status FROM attendance WHERE emp_id=%s AND att_date=%s", (emp, day))
        print(f"\n  Saved.  Recorded status: {cur.fetchone()[0]}")
    except Error:
        conn.rollback()
        raise
    finally:
        cur.close()


@guarded
def hr_leave_menu(conn):
    print("  1) List leave requests   2) Submit leave request   3) Approve / reject a PENDING request")
    choice = ask("Choice")
    if choice == "1":
        query(conn, """SELECT l.leave_id, e.emp_code, e.full_name, l.leave_type, l.start_date,
                              l.end_date, l.status, l.approved_by
                         FROM leave_request l JOIN employee e ON e.emp_id = l.emp_id
                        ORDER BY l.leave_id""")
    elif choice == "2":
        emp = ask_int("Employee id")
        ltype = ask("Type (CASUAL/SICK/EARNED/UNPAID)", "CASUAL").upper()
        start = ask_date("Start date")
        end = ask_date("End date")
        reason = ask("Reason", "")
        cur = conn.cursor()
        try:
            cur.execute("INSERT INTO leave_request (emp_id, leave_type, start_date, end_date, status, reason) "
                        "VALUES (%s, %s, %s, %s, 'PENDING', %s)", (emp, ltype, start, end, reason or None))
            conn.commit()
            print("\n  Leave request saved with status PENDING.")
        except Error:
            conn.rollback()
            raise
        finally:
            cur.close()
    elif choice == "3":
        leave_id = ask_int("Leave request id")
        approver = ask_int("Your employee id (approver)")
        decision = ask("Decision (APPROVED/REJECTED)", "APPROVED").upper()
        call(conn, "sp_decide_leave", (leave_id, approver, decision))


@guarded
def hr_update_salary(conn):
    emp = ask_int("Employee id")
    basic = ask_money("New basic salary")
    hra = ask_money("New HRA")
    allow = ask_money("New allowances")
    eff = ask_date("Effective from")
    call(conn, "sp_update_salary", (emp, basic, hra, allow, eff))


@guarded
def hr_run_payroll(conn):
    year, month = ask_period()
    if ask(f"Generate payroll for ALL active employees for {year}-{month:02d}? (y/n)", "n").lower().startswith("y"):
        call(conn, "sp_run_monthly_payroll", (year, month))


@guarded
def hr_reports(conn):
    print("  1) Monthly attendance summary   2) Salary slip (one employee)")
    print("  3) Salary register (all)        4) Late-marks report   5) Department payroll cost")
    choice = ask("Choice")
    if choice == "1":
        y, m = ask_period()
        call(conn, "sp_rpt_monthly_attendance", (y, m))
    elif choice == "2":
        emp = ask_int("Employee id")
        y, m = ask_period()
        call(conn, "sp_rpt_salary_slip", (emp, y, m))
    elif choice == "3":
        y, m = ask_period()
        call(conn, "sp_rpt_salary_slip", (None, y, m))
    elif choice == "4":
        y, m = ask_period()
        call(conn, "sp_rpt_late_marks", (y, m, ask_int("Minimum late marks", 1)))
    elif choice == "5":
        query(conn, """SELECT d.dept_name, p.pay_year, p.pay_month, COUNT(*) AS employees_paid,
                              SUM(p.gross_earned) AS gross_cost, SUM(p.tax_deduction) AS tax_withheld,
                              SUM(p.net_pay) AS net_paid
                         FROM payroll p JOIN employee e ON e.emp_id = p.emp_id
                         JOIN department d ON d.dept_id = e.dept_id
                        GROUP BY d.dept_name, p.pay_year, p.pay_month
                        ORDER BY p.pay_year, p.pay_month, d.dept_name""")


@guarded
def hr_audit(conn):
    query(conn, "SELECT log_id, table_name, action, record_id, details, changed_by, changed_at "
                "FROM audit_log ORDER BY log_id DESC LIMIT 20")


def hr_menu(conn, user):
    actions = {
        "1": ("List employees", hr_list_employees),
        "2": ("Add employee", hr_add_employee),
        "3": ("Mark attendance", hr_mark_attendance),
        "4": ("Leave requests", hr_leave_menu),
        "5": ("Update salary structure", hr_update_salary),
        "6": ("Run monthly payroll", hr_run_payroll),
        "7": ("Reports", hr_reports),
        "8": ("Audit log (last 20)", hr_audit),
    }
    while True:
        banner(f"HR / ADMIN MENU   (logged in as {user})")
        for k, (label, _) in actions.items():
            print(f"  {k}) {label}")
        print("  0) Logout")
        choice = ask("Choice")
        if choice == "0":
            return
        if choice in actions:
            actions[choice][1](conn)
        else:
            print("  Unknown option.")


# --------------------------------------------------------------------------- EMPLOYEE
@guarded
def emp_profile(conn):
    query(conn, "SELECT * FROM v_my_profile")


@guarded
def emp_attendance(conn):
    y, m = ask_period()
    first = dt.date(y, m, 1)
    last = (dt.date(y + (m == 12), m % 12 + 1, 1) - dt.timedelta(days=1))
    query(conn, "SELECT att_date, check_in, check_out, status FROM v_my_attendance "
                "WHERE att_date BETWEEN %s AND %s ORDER BY att_date", (first, last))
    query(conn, "SELECT status, COUNT(*) AS days FROM v_my_attendance "
                "WHERE att_date BETWEEN %s AND %s GROUP BY status", (first, last))


@guarded
def emp_leaves(conn):
    query(conn, "SELECT leave_type, start_date, end_date, status, reason FROM v_my_leaves "
                "ORDER BY start_date DESC")


@guarded
def emp_salary(conn):
    query(conn, "SELECT pay_period, basic_salary, hra, allowances, paid_days, unpaid_days, "
                "gross_earned, pf_deduction, tax_deduction, net_pay FROM v_my_payroll "
                "ORDER BY pay_period DESC")


def employee_menu(conn, user):
    actions = {
        "1": ("My profile", emp_profile),
        "2": ("My attendance for a month", emp_attendance),
        "3": ("My leave requests", emp_leaves),
        "4": ("My salary slips", emp_salary),
    }
    while True:
        banner(f"EMPLOYEE MENU   (logged in as {user})  -  read-only, own records")
        for k, (label, _) in actions.items():
            print(f"  {k}) {label}")
        print("  0) Logout")
        choice = ask("Choice")
        if choice == "0":
            return
        if choice in actions:
            actions[choice][1](conn)
        else:
            print("  Unknown option.")


# --------------------------------------------------------------------------- main
def main():
    try:
        conn, user, role = login()
    except Error as exc:
        sys.exit(f"Login failed: {exc.msg}")
    try:
        if role == "HR":
            hr_menu(conn, user)
        else:
            employee_menu(conn, user)
    except (KeyboardInterrupt, EOFError):
        print()
    finally:
        conn.close()
        print("Logged out.")


if __name__ == "__main__":
    main()
~~~~

---

## 17. `tools/generate_sample_data.py`

~~~~python
#!/usr/bin/env python3
"""
Generates sql/03_sample_data.sql (Phase 2 sample data) and
docs/expected_payroll.csv (an INDEPENDENT Python calculation of the payroll the
SQL procedures should produce, used to cross-check the database results).

Data set : 12 employees, 4 departments, Aug-Oct 2026 attendance (every weekday),
           8 leave requests, 1 salary revision.   Seeded => reproducible.
"""
import csv
import datetime as dt
import random
from decimal import Decimal, ROUND_HALF_UP
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent
D = Decimal
random.seed(2026)

# ----------------------------------------------------------------- master data
DEPTS = ["HR", "Engineering", "Finance", "Sales"]

# emp_id, code, name, dept, designation, join_date, basic, hra, allowances
EMPLOYEES = [
    (1,  "EMP001", "Neha Sharma",    "HR",          "HR Manager",              "2019-03-11", 90000, 36000, 12000),
    (2,  "EMP002", "Rohit Verma",    "HR",          "HR Executive",            "2022-06-20", 38000, 15200,  4000),
    (3,  "EMP003", "Ananya Iyer",    "Engineering", "Senior Software Engineer","2020-01-13", 95000, 38000, 15000),
    (4,  "EMP004", "Karan Mehta",    "Engineering", "Software Engineer",       "2023-02-06", 60000, 24000,  8000),
    (5,  "EMP005", "Priya Nair",     "Engineering", "QA Engineer",             "2022-09-12", 52000, 20800,  6000),
    (6,  "EMP006", "Arjun Singh",    "Engineering", "Tech Lead",               "2018-07-02",110000, 44000, 20000),
    (7,  "EMP007", "Sneha Kulkarni", "Finance",     "Accountant",              "2021-04-05", 48000, 19200,  5000),
    (8,  "EMP008", "Vikram Rao",     "Finance",     "Finance Manager",         "2017-11-20", 85000, 34000, 12000),
    (9,  "EMP009", "Meera Joshi",    "Sales",       "Sales Executive",         "2024-01-08", 35000, 14000,  5000),
    (10, "EMP010", "Rahul Gupta",    "Sales",       "Account Manager",         "2021-08-16", 65000, 26000,  9000),
    (11, "EMP011", "Divya Menon",    "Engineering", "UI/UX Designer",          "2023-10-09", 55000, 22000,  6000),
    (12, "EMP012", "Aditya Kapoor",  "Engineering", "DevOps Engineer",         "2024-05-13", 72000, 28800, 10000),
]
PHONES = {i: f"98{(10000000 + i * 1234567) % 100000000:08d}" for i in range(1, 13)}

# one revision: emp 4 gets a raise from 2026-10-01
OLD_STRUCT_END = {4: "2026-09-30"}
RAISE = {4: (66000, 26400, 9000, "2026-10-01")}

# leave_id order matters (tests refer to ids)
# emp, type, start, end, status, approver, reason, applied_on
LEAVES = [
    (3,  "CASUAL", "2026-08-12", "2026-08-13", "APPROVED", 1, "Family function",          "2026-08-05"),  # 1
    (4,  "SICK",   "2026-09-07", "2026-09-09", "APPROVED", 1, "Viral fever",              "2026-09-07"),  # 2
    (5,  "EARNED", "2026-10-12", "2026-10-16", "APPROVED", 1, "Vacation",                 "2026-09-28"),  # 3
    (6,  "UNPAID", "2026-09-21", "2026-09-22", "APPROVED", 1, "Personal work",            "2026-09-14"),  # 4
    (7,  "SICK",   "2026-08-24", "2026-08-25", "APPROVED", 8, "Dental surgery",           "2026-08-24"),  # 5
    (9,  "CASUAL", "2026-10-26", "2026-10-26", "APPROVED", 1, "Bank work",                "2026-10-20"),  # 6
    (10, "CASUAL", "2026-09-28", "2026-09-28", "PENDING",  None, "Relative visiting",     "2026-09-25"),  # 7
    (8,  "EARNED", "2026-10-05", "2026-10-06", "REJECTED", 1, "Peak quarter-end work",    "2026-10-01"),  # 8
    (12, "CASUAL", "2026-11-02", "2026-11-03", "PENDING",  None, "Wedding",               "2026-10-28"),  # 9
]
PAID_LEAVE_TYPES = {"CASUAL", "SICK", "EARNED"}

# deterministic overrides for test cases
FORCE_PRESENT = {(10, dt.date(2026, 9, 28))}      # pending leave day on which emp10 actually worked

START, END = dt.date(2026, 8, 3), dt.date(2026, 10, 30)   # attendance window


def d(s):
    return dt.date.fromisoformat(s)


def weekdays(a, b):
    x = a
    while x <= b:
        if x.weekday() < 5:
            yield x
        x += dt.timedelta(days=1)


def working_days(y, m):
    first = dt.date(y, m, 1)
    last = (dt.date(y + (m == 12), m % 12 + 1, 1) - dt.timedelta(days=1))
    return sum(1 for _ in weekdays(first, last))


def hhmm(minutes):
    return f"{minutes // 60:02d}:{minutes % 60:02d}:00"


# ------------------------------------------------------------ attendance data
leave_of = {}      # (emp, date) -> leave type
for (e, t, s, en, st, *_r) in LEAVES:
    if st == "APPROVED":
        for day in weekdays(d(s), d(en)):
            leave_of[(e, day)] = t

attendance = []    # (emp, date, in, out, status)
for emp in EMPLOYEES:
    eid = emp[0]
    for day in weekdays(START, END):
        if (eid, day) in leave_of:
            attendance.append((eid, day, None, None, "ON_LEAVE"))
            continue
        r = random.random()
        if (eid, day) in FORCE_PRESENT:
            r = 0.0
        if r < 0.80:                                   # on time
            cin = random.randint(8 * 60 + 40, 9 * 60 + 29)
            cout = random.randint(17 * 60 + 30, 19 * 60 + 15)
            attendance.append((eid, day, hhmm(cin), hhmm(cout), "PRESENT"))
        elif r < 0.90:                                 # late
            cin = random.randint(9 * 60 + 31, 10 * 60 + 25)
            cout = random.randint(18 * 60 + 30, 19 * 60 + 30)
            attendance.append((eid, day, hhmm(cin), hhmm(cout), "LATE"))
        elif r < 0.94:                                 # half day
            cin = random.randint(9 * 60, 9 * 60 + 25)
            cout = random.randint(13 * 60, 13 * 60 + 30)
            attendance.append((eid, day, hhmm(cin), hhmm(cout), "HALF_DAY"))
        elif r < 0.97:                                 # absent
            attendance.append((eid, day, None, None, "ABSENT"))
        else:                                          # on time again
            cin = random.randint(8 * 60 + 50, 9 * 60 + 20)
            cout = random.randint(17 * 60 + 30, 18 * 60 + 30)
            attendance.append((eid, day, hhmm(cin), hhmm(cout), "PRESENT"))

# --------------------------------------------------------------- write SQL
out = []
w = out.append
w("-- =====================================================================")
w("-- PHASE 2 : Sample data  (GENERATED by tools/generate_sample_data.py)")
w("-- 12 employees / 4 departments / attendance for every weekday Aug-Oct 2026")
w("-- All rows pass through the Phase 2 triggers, so the data is validated.")
w("-- =====================================================================")
w("USE payroll_db;")
w("")
w("INSERT INTO department (dept_name) VALUES " + ", ".join(f"('{x}')" for x in DEPTS) + ";")
w("")
w("INSERT INTO employee (emp_id, emp_code, full_name, email, phone, dept_id, designation, join_date) VALUES")
rows = []
for (eid, code, name, dept, desg, join, *_s) in EMPLOYEES:
    email = name.lower().replace(" ", ".") + "@technova.example"
    rows.append(f"({eid}, '{code}', '{name}', '{email}', '{PHONES[eid]}', "
                f"(SELECT dept_id FROM department WHERE dept_name = '{dept}'), '{desg}', '{join}')")
w(",\n".join(rows) + ";")
w("")
w("-- salary structures (employee 4 has a revision effective 2026-10-01)")
w("INSERT INTO salary (emp_id, basic_salary, hra, allowances, effective_from, effective_to) VALUES")
rows = []
for (eid, code, name, dept, desg, join, basic, hra, allow) in EMPLOYEES:
    eff_to = f"'{OLD_STRUCT_END[eid]}'" if eid in OLD_STRUCT_END else "NULL"
    rows.append(f"({eid}, {basic}.00, {hra}.00, {allow}.00, '{join}', {eff_to})")
for eid, (basic, hra, allow, eff) in RAISE.items():
    rows.append(f"({eid}, {basic}.00, {hra}.00, {allow}.00, '{eff}', NULL)")
w(",\n".join(rows) + ";")
w("")
w("-- leave requests (loaded BEFORE attendance so ON_LEAVE rows can be validated)")
w("INSERT INTO leave_request (emp_id, leave_type, start_date, end_date, status, reason, applied_on, approved_by) VALUES")
rows = []
for (e, t, s, en, st, ap, reason, applied) in LEAVES:
    rows.append(f"({e}, '{t}', '{s}', '{en}', '{st}', '{reason}', '{applied}', {ap if ap else 'NULL'})")
w(",\n".join(rows) + ";")
w("")
w("-- attendance: one INSERT per employee per month")
by = {}
for (eid, day, cin, cout, st) in attendance:
    by.setdefault((eid, day.month), []).append((day, cin, cout, st))
for (eid, month), items in sorted(by.items()):
    w(f"INSERT INTO attendance (emp_id, att_date, check_in, check_out, status) VALUES")
    vals = []
    for (day, cin, cout, st) in items:
        ci = f"'{cin}'" if cin else "NULL"
        co = f"'{cout}'" if cout else "NULL"
        vals.append(f"({eid}, '{day}', {ci}, {co}, '{st}')")
    w(",\n".join(vals) + ";")
w("")
w("-- payroll for August and September 2026 (October is generated in Phase 4 tests / by HR in the app)")
w("CALL sp_run_monthly_payroll(2026, 8);")
w("CALL sp_run_monthly_payroll(2026, 9);")
w("")
w("-- quick sanity check")
w("SELECT (SELECT COUNT(*) FROM department)    AS departments,")
w("       (SELECT COUNT(*) FROM employee)      AS employees,")
w("       (SELECT COUNT(*) FROM leave_request) AS leave_requests,")
w("       (SELECT COUNT(*) FROM attendance)    AS attendance_rows,")
w("       (SELECT COUNT(*) FROM payroll)       AS payslips;")
(ROOT / "sql" / "03_sample_data.sql").write_text("\n".join(out) + "\n", encoding="utf-8")

# ------------------------------------------------- independent expected payroll
def q2(x):
    return x.quantize(D("0.01"), rounding=ROUND_HALF_UP)


def monthly_tax(monthly):
    a = monthly * 12
    t = (D("0.05") * max(D(0), min(a, D(700000)) - 300000)
         + D("0.10") * max(D(0), min(a, D(1000000)) - 700000)
         + D("0.15") * max(D(0), min(a, D(1200000)) - 1000000)
         + D("0.20") * max(D(0), min(a, D(1500000)) - 1200000)
         + D("0.30") * max(D(0), a - 1500000))
    return q2(t / 12)


def struct_on(eid, day):
    base = next(e for e in EMPLOYEES if e[0] == eid)
    if eid in RAISE and day >= d(RAISE[eid][3]):
        b, h, a, _ = RAISE[eid]
        return D(b), D(h), D(a)
    return D(base[6]), D(base[7]), D(base[8])


expected = []
for (y, m) in [(2026, 8), (2026, 9), (2026, 10)]:
    wd = working_days(y, m)
    last = dt.date(y, m + 1, 1) - dt.timedelta(days=1)
    for emp in EMPLOYEES:
        eid = emp[0]
        paid = D(0)
        for (e, day, cin, cout, st) in attendance:
            if e != eid or day.year != y or day.month != m:
                continue
            if st in ("PRESENT", "LATE"):
                paid += 1
            elif st == "HALF_DAY":
                paid += D("0.5")
            elif st == "ON_LEAVE" and leave_of[(e, day)] in PAID_LEAVE_TYPES:
                paid += 1
        paid = min(paid, D(wd))
        basic, hra, allow = struct_on(eid, last)
        gross = basic + hra + allow
        earned = q2(gross * paid / wd)
        pf = q2(D("0.12") * basic * paid / wd)
        tax = monthly_tax(earned)
        net = max(earned - pf - tax, D(0))
        expected.append([emp[1], emp[2], y, m, wd, paid, D(wd) - paid, earned, pf, tax, net])

with open(ROOT / "docs" / "expected_payroll.csv", "w", newline="", encoding="utf-8") as fh:
    cw = csv.writer(fh)
    cw.writerow(["emp_code", "full_name", "pay_year", "pay_month", "working_days", "paid_days",
                 "unpaid_days", "gross_earned", "pf_deduction", "tax_deduction", "net_pay"])
    cw.writerows(expected)

# ----------------------------------------- SQL that cross-checks DB vs Python
v = []
v.append("-- =====================================================================")
v.append("-- Cross-check: payroll computed by the SQL procedures vs an INDEPENDENT")
v.append("-- Python calculation (tools/generate_sample_data.py).  GENERATED FILE.")
v.append("-- Run AFTER 08_tests.sql (which generates the October payroll).")
v.append("-- Tolerance: 0.01 (rounding differences between DECIMAL and Python Decimal).")
v.append("-- =====================================================================")
v.append("USE payroll_db;")
v.append("DROP TEMPORARY TABLE IF EXISTS expected_payroll;")
v.append("CREATE TEMPORARY TABLE expected_payroll (")
v.append("  emp_code VARCHAR(12), pay_year SMALLINT, pay_month TINYINT, working_days INT,")
v.append("  paid_days DECIMAL(4,1), gross_earned DECIMAL(12,2), pf_deduction DECIMAL(12,2),")
v.append("  tax_deduction DECIMAL(12,2), net_pay DECIMAL(12,2));")
v.append("INSERT INTO expected_payroll VALUES")
v.append(",\n".join(f"('{r[0]}', {r[2]}, {r[3]}, {r[4]}, {r[5]}, {r[7]}, {r[8]}, {r[9]}, {r[10]})" for r in expected) + ";")
v.append("")
v.append("SELECT COUNT(*) AS expected_rows,")
v.append("       (SELECT COUNT(*) FROM payroll) AS payroll_rows_in_db FROM expected_payroll;")
v.append("")
v.append("SELECT '--- rows where DB and Python disagree (empty = everything matches) ---' AS check_name;")
v.append("SELECT x.emp_code, x.pay_year, x.pay_month,")
v.append("       p.paid_days AS db_paid, x.paid_days AS py_paid,")
v.append("       p.gross_earned AS db_gross, x.gross_earned AS py_gross,")
v.append("       p.pf_deduction AS db_pf, x.pf_deduction AS py_pf,")
v.append("       p.tax_deduction AS db_tax, x.tax_deduction AS py_tax,")
v.append("       p.net_pay AS db_net, x.net_pay AS py_net")
v.append("  FROM expected_payroll x")
v.append("  JOIN employee e ON e.emp_code = x.emp_code")
v.append("  LEFT JOIN payroll p ON p.emp_id = e.emp_id AND p.pay_year = x.pay_year AND p.pay_month = x.pay_month")
v.append(" WHERE p.payroll_id IS NULL")
v.append("    OR p.working_days <> x.working_days")
v.append("    OR p.paid_days <> x.paid_days")
v.append("    OR ABS(p.gross_earned - x.gross_earned) > 0.01")
v.append("    OR ABS(p.pf_deduction - x.pf_deduction) > 0.01")
v.append("    OR ABS(p.tax_deduction - x.tax_deduction) > 0.01")
v.append("    OR ABS(p.net_pay - x.net_pay) > 0.01;")
v.append("")
v.append("SELECT COUNT(*) AS matching_payslips")
v.append("  FROM expected_payroll x")
v.append("  JOIN employee e ON e.emp_code = x.emp_code")
v.append("  JOIN payroll p ON p.emp_id = e.emp_id AND p.pay_year = x.pay_year AND p.pay_month = x.pay_month")
v.append(" WHERE p.working_days = x.working_days AND p.paid_days = x.paid_days")
v.append("   AND ABS(p.gross_earned - x.gross_earned) <= 0.01 AND ABS(p.pf_deduction - x.pf_deduction) <= 0.01")
v.append("   AND ABS(p.tax_deduction - x.tax_deduction) <= 0.01 AND ABS(p.net_pay - x.net_pay) <= 0.01;")
(ROOT / "sql" / "09_verify_expected.sql").write_text("\n".join(v) + "\n", encoding="utf-8")

print("attendance rows :", len(attendance))
print("working days    :", {m: working_days(2026, m) for m in (2, 8, 9, 10)})
print("status counts   :", {s: sum(1 for a in attendance if a[4] == s) for s in
                            ("PRESENT", "LATE", "HALF_DAY", "ABSENT", "ON_LEAVE")})
print("expected rows   :", len(expected))
print("tax(25000)=%s tax(50000)=%s tax(100000)=%s" % (monthly_tax(D(25000)), monthly_tax(D(50000)), monthly_tax(D(100000))))
~~~~

---

## 18. `run_all.sh`

~~~~bash
#!/usr/bin/env bash
# Runs every phase in order and stores the output in output_traces/ (for screenshots).
# Usage:  MYSQL_ROOT_USER=root ./run_all.sh     (you will be asked for the root password once)
set -u
cd "$(dirname "$0")"
U="${MYSQL_ROOT_USER:-root}"
if [ -z "${MYSQL_PWD:-}" ]; then read -r -s -p "MySQL password for $U: " MYSQL_PWD; echo; export MYSQL_PWD; fi
mkdir -p output_traces
run() {  # file  flags
  echo ">> $1"
  mysql -u"$U" --table --force $2 < "$1" 2>&1 | tee "output_traces/$(basename "${1%.sql}").txt" > /dev/null
}
run sql/01_schema.sql
run sql/02_routines_triggers.sql
run sql/03_sample_data.sql
run sql/04_reports.sql -v
run sql/05_indexes_explain.sql -v
run sql/06_security_rbac.sql
run sql/07_transactions.sql -v
run sql/08_tests.sql
run sql/09_verify_expected.sql
echo ">> RBAC test as employee emp3"
MYSQL_PWD='Emp@3#2026' mysql -uemp3 --table --force -v payroll_db < tests/rbac_employee_tests.sql 2>&1 > output_traces/rbac_employee_tests.txt
echo ">> RBAC test as hr_admin"
MYSQL_PWD='HrAdmin@2026!' mysql -uhr_admin --table --force -v payroll_db < tests/rbac_hr_tests.sql 2>&1 > output_traces/rbac_hr_tests.txt
echo "Done. Open output_traces/*.txt and take your screenshots."
~~~~

---

## 19. `run_all.ps1`

~~~~powershell
# Windows PowerShell version of run_all.sh
# Usage (from inside the project folder):   powershell -ExecutionPolicy Bypass -File .\run_all.ps1
$ErrorActionPreference = "Continue"
Set-Location $PSScriptRoot
$u = if ($env:MYSQL_ROOT_USER) { $env:MYSQL_ROOT_USER } else { "root" }
if (-not $env:MYSQL_PWD) {
    $sec = Read-Host "MySQL password for $u" -AsSecureString
    $env:MYSQL_PWD = [Runtime.InteropServices.Marshal]::PtrToStringAuto([Runtime.InteropServices.Marshal]::SecureStringToBSTR($sec))
}
if (-not (Get-Command mysql -ErrorAction SilentlyContinue)) {
    Write-Host "mysql.exe not found. Add C:\Program Files\MySQL\MySQL Server 8.x\bin to PATH and retry." -ForegroundColor Red; exit 1
}
New-Item -ItemType Directory -Force output_traces | Out-Null

function Run-Sql($file, $flags, $user) {
    $name = [IO.Path]::GetFileNameWithoutExtension($file)
    Write-Host ">> $file"
    # cmd /c is used because PowerShell has no '<' file redirection
    cmd /c "mysql -u$user --table --force $flags < `"$file`" > `"output_traces\$name.txt`" 2>&1"
}

Run-Sql "sql\01_schema.sql" "" $u
Run-Sql "sql\02_routines_triggers.sql" "" $u
Run-Sql "sql\03_sample_data.sql" "" $u
Run-Sql "sql\04_reports.sql" "-v" $u
Run-Sql "sql\05_indexes_explain.sql" "-v" $u
Run-Sql "sql\06_security_rbac.sql" "" $u
Run-Sql "sql\07_transactions.sql" "-v" $u
Run-Sql "sql\08_tests.sql" "" $u
Run-Sql "sql\09_verify_expected.sql" "" $u

Write-Host ">> RBAC test as employee emp3"
$env:MYSQL_PWD = 'Emp@3#2026'
cmd /c "mysql -uemp3 --table --force -v payroll_db < tests\rbac_employee_tests.sql > output_traces\rbac_employee_tests.txt 2>&1"
Write-Host ">> RBAC test as hr_admin"
$env:MYSQL_PWD = 'HrAdmin@2026!'
cmd /c "mysql -uhr_admin --table --force -v payroll_db < tests\rbac_hr_tests.sql > output_traces\rbac_hr_tests.txt 2>&1"
Remove-Item Env:MYSQL_PWD
Write-Host "Done. Check output_traces\08_tests.txt (all PASS) and output_traces\09_verify_expected.txt."
~~~~

---

## 20. `docs/expected_payroll.csv`

~~~~csv
emp_code,full_name,pay_year,pay_month,working_days,paid_days,unpaid_days,gross_earned,pf_deduction,tax_deduction,net_pay
EMP001,Neha Sharma,2026,8,21,21,0,138000.00,10800.00,15566.67,111633.33
EMP002,Rohit Verma,2026,8,21,19.0,2.0,51752.38,4125.71,1337.62,46289.05
EMP003,Ananya Iyer,2026,8,21,19.5,1.5,137428.57,10585.71,15395.24,111447.62
EMP004,Karan Mehta,2026,8,21,20.5,0.5,89809.52,7028.57,5138.09,77642.86
EMP005,Priya Nair,2026,8,21,21,0,78800.00,6240.00,3713.33,68846.67
EMP006,Arjun Singh,2026,8,21,19.5,1.5,161571.43,12257.14,22638.10,126676.19
EMP007,Sneha Kulkarni,2026,8,21,19,2,65323.81,5211.43,2365.71,57746.67
EMP008,Vikram Rao,2026,8,21,19.5,1.5,121642.86,9471.43,10995.24,101176.19
EMP009,Meera Joshi,2026,8,21,19.5,1.5,50142.86,3900.00,1257.14,44985.72
EMP010,Rahul Gupta,2026,8,21,20.5,0.5,97619.05,7614.29,6309.52,83695.24
EMP011,Divya Menon,2026,8,21,19.5,1.5,77071.43,6128.57,3540.48,67402.38
EMP012,Aditya Kapoor,2026,8,21,20,1,105523.81,8228.57,7771.43,89523.81
EMP001,Neha Sharma,2026,9,22,20.0,2.0,125454.55,9818.18,11803.03,103833.34
EMP002,Rohit Verma,2026,9,22,21,1,54600.00,4352.73,1480.00,48767.27
EMP003,Ananya Iyer,2026,9,22,20,2,134545.45,10363.64,14530.30,109651.51
EMP004,Karan Mehta,2026,9,22,21.5,0.5,89909.09,7036.36,5153.03,77719.70
EMP005,Priya Nair,2026,9,22,21.5,0.5,77009.09,6098.18,3534.24,67376.67
EMP006,Arjun Singh,2026,9,22,20,2,158181.82,12000.00,21621.21,124560.61
EMP007,Sneha Kulkarni,2026,9,22,20,2,65636.36,5236.36,2396.97,58003.03
EMP008,Vikram Rao,2026,9,22,22,0,131000.00,10200.00,13466.67,107333.33
EMP009,Meera Joshi,2026,9,22,19.5,2.5,47863.64,3722.73,1143.18,42997.73
EMP010,Rahul Gupta,2026,9,22,19.5,2.5,88636.36,6913.64,4962.12,76760.60
EMP011,Divya Menon,2026,9,22,21.0,1.0,79227.27,6300.00,3756.06,69171.21
EMP012,Aditya Kapoor,2026,9,22,21.5,0.5,108281.82,8443.64,8323.03,91515.15
EMP001,Neha Sharma,2026,10,22,20.0,2.0,125454.55,9818.18,11803.03,103833.34
EMP002,Rohit Verma,2026,10,22,20.5,1.5,53300.00,4249.09,1415.00,47635.91
EMP003,Ananya Iyer,2026,10,22,22,0,148000.00,11400.00,18566.67,118033.33
EMP004,Karan Mehta,2026,10,22,22,0,101400.00,7920.00,6946.67,86533.33
EMP005,Priya Nair,2026,10,22,21,1,75218.18,5956.36,3355.15,65906.67
EMP006,Arjun Singh,2026,10,22,20.5,1.5,162136.36,12300.00,22807.57,127028.79
EMP007,Sneha Kulkarni,2026,10,22,22,0,72200.00,5760.00,3053.33,63386.67
EMP008,Vikram Rao,2026,10,22,22,0,131000.00,10200.00,13466.67,107333.33
EMP009,Meera Joshi,2026,10,22,21,1,51545.45,4009.09,1327.27,46209.09
EMP010,Rahul Gupta,2026,10,22,21,1,95454.55,7445.45,5984.85,82024.25
EMP011,Divya Menon,2026,10,22,21,1,79227.27,6300.00,3756.06,69171.21
EMP012,Aditya Kapoor,2026,10,22,22,0,110800.00,8640.00,8826.67,93333.33
~~~~
