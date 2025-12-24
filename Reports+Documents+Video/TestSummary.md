# University ERP System: Test Summary Report

## 1. Overview
All 27 test cases defined in the Test Plan were executed against the final build of the application. The testing covered user workflows, security constraints, data integrity, and administrative controls.

## 2. Summary of Results

| Category | Total Tests | Passed | Failed | Pass Rate |
| :--- | :---: | :---: | :---: | :---: |
| **Login & Roles** | 4 | 4 | 0 | 100% |
| **Student Features** | 8 | 8 | 0 | 100% |
| **Instructor Features**| 4 | 4 | 0 | 100% |
| **Admin & Maintenance**| 6 | 6 | 0 | 100% |
| **Security & Architecture** | 5 | 5 | 0 | 100% |
| **TOTAL** | **27** | **27** | **0** | **100%** |

## 3. Key Observations

### Security & Data Integrity
*   **Dual Database Verification:** Confirmed via MySQL Workbench that `auth_db` is isolated from `erp` data. Passwords are exclusively hashed (BCrypt).
*   **Lockout Logic:** The counter correctly increments on failures. The account status changes to `2` (Locked) immediately upon the 5th failure.
*   **Enrollment Integrity:** The system successfully blocked duplicate enrollments and attempts to enroll in full courses (Seats = 0).

### Maintenance Mode
*   **Immediate Effect:** Toggling the mode in the Admin panel instantly updated the global setting.
*   **Enforcement:** Student attempts to `Drop` and `Enroll` were successfully blocked by the `MaintenanceService` middleware layer while the mode was active.

### Backup & Restore
*   **Process:** The application successfully utilized the system's `mysqldump` binary to generate a `.sql` file.
*   **Recovery:** Restoring from the file successfully wiped the modified state and returned the database to the checkpoint. The UI refreshed automatically to reflect the restored data.

## 4. Known Issues / Limitations
*   Sometimes closing the window for input data using the close icon results in blank persisting window.
*   *Course Timetable Conflicts:* The conflict checker assumes standard weekly schedules.
*   *Backup Path:* Requires `mysql` binaries to be in the system PATH or configured in `db_config.properties`.
