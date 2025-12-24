# University ERP System: Test Plan

---

## 1. Introduction
This document outlines the test strategy for the University ERP system. The objective is to validate functional correctness, data integrity, security, and role-based access control according to the project specification.

## 2. Test Environment
*   **Application:** Java Swing Frontend (`Frontend.Main`)
*   **Database:** MySQL 8.0 (Dual Architecture: `auth_db` and `erp`)
*   **Configuration:** `db_config.properties` loaded with local credentials.
*   **Seed Data:** System pre-loaded with: db_seed.sql

---

## 3. Test Cases

### 3.1 Login & Roles
| S.No.    | Scenario | Steps                                | Expected Result |
|----------|---|--------------------------------------|---|
| **1** | Invalid Login | Enter `admin1` and a wrong password. | UI displays "Invalid username or password". |
| **2** | Admin Dashboard | Log in as `admin1` / `password`.     | Dashboard opens with "Manage Users", "Courses", "Settings" tabs. |
| **3** | Student Dashboard | Log in as `stud1` / `stud1_pass`.    | Dashboard opens with "Catalog", "My Courses", "Grades" tabs. |
| **4** | Instructor Dashboard | Log in as `inst1` / `inst1_pass`.    | Dashboard opens with "My Classes", "Gradebook" tabs. |

### 3.2 Student Functionality
| S.No.  | Scenario | Steps | Expected Result |
|--------|---|---|---|
| **5**  | View Catalog | Open "Course Catalog" tab. | List of courses appears with Code, Title, Credits, and Instructor Name. |
| **6**  | Enroll (Success) | Select a course with available seats. Click "Enroll". | Success message. Seats count decreases by 1. |
| **7**  | Enroll (Duplicate) | Try to enroll in the same course again. | Error message: "Already enrolled in this course". |
| **8**  | Enroll (Full) | Try to enroll in a course with 0 seats. | Error message: "Course is full". |
| **9**  | Drop (Success) | Go to "My Courses". Select course. Click "Drop". | Success message. Course removed from list. |
| **10** | Drop (Deadline) | Admin sets drop deadline to yesterday. Student tries to drop. | Error message: "Drop deadline passed". |
| **11** | View Grades | Open "My Grades" tab. | Table shows grading components and current scores. |
| **12** | Download Transcript | Click "Download Transcript". | `transcript.csv` file is created containing course history and CGPA. |

### 3.3 Instructor Functionality
| ID | Scenario | Steps | Expected Result |
|---|---|---|---|
| **13** | View Sections | Open "My Classes". | Table lists only courses assigned to `inst1`. |
| **14** | Grade Entry | Open "Gradebook". Load a course. Enter `85` for Midterm. Click "Save". | Message: "Scores saved successfully". Data persists. |
| **15** | Compute Grades | Click "Compute Grades". Set thresholds (A=90). Click "Calculate". | "Final Grade" column updates with Letter Grades (e.g., 'B'). |
| **16** | Access Control | Attempt to modify a course not assigned to `inst1`. | (N/A - Logic prevents unassigned courses from appearing in list). |

### 3.4 Admin & Maintenance
| ID | Scenario | Steps                                                      | Expected Result                                              |
|---|---|------------------------------------------------------------|--------------------------------------------------------------|
| **17** | Create User | Go to "Manage Users". Add new Student `stud3`.             | `stud3` added to database and can log in immediately.        |
| **18** | Create Course | Go to "Manage Courses". Create `CS103`. Assign `inst1`.    | Course appears in Student Catalog.                           |
| **19** | Maintenance ON | Go to "Settings". Check "Enable Maintenance". Click Apply. | Red Banner "MAINTENANCE MODE ACTIVE" appears on all screens. |
| **20** | Write Blocking | As Student `stud1`, try to Enroll while Maintenance is ON. | Error: "System is in maintenance mode". Action blocked.      |
| **21** | Maintenance OFF | Uncheck "Enable Maintenance". Click Apply.                 | Banner disappears. Student can enroll again.                 |
| **22** | Backup/Restore | Click "Backup". Delete a user. Click "Restore".            | "Restore Successful". Deleted user reappears in list.        |

### 3.5 Security & Architecture
| ID | Scenario | Steps                                                      | Expected Result                                                     |
|---|---|------------------------------------------------------------|---------------------------------------------------------------------|
| **T-23** | DB Separation | Inspect MySQL Tables.                                      | `auth_db` has passwords. `erp` has profiles. No passwords in `erp`. |
| **T-24** | Password Hashing | Inspect `auth_db.users`.                                   | `password_hash` column contains BCrypt strings , not plain text.    |
| **T-25** | Lockout | Enter wrong password 5 times for `stud1`.                  | On 6th try with correct password: "Account Locked".                 |
| **T-26** | Unlock | Admin clicks "Unlock" for `stud1`.                         | `stud1` can log in again.                                           |
| **T-27** | Change Password | Student requests change. Admin approves in "Security" tab. | Old password fails. New password works.                             |