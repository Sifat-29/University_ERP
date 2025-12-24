# Database Schema Documentation

## Architecture Overview

The system utilizes a **Dual-Database Architecture** to ensure a strict separation between security credentials and academic data.

### 1. auth_db (Authentication Database)
*   **Purpose:** Stores sensitive login credentials, password hashes, and system roles.
*   **Security:** Only the `UserDAO` and `AuthService` interact directly with this database.

### 2. erp (Enterprise Resource Planning Database)
*   **Purpose:** Stores all academic data, user profiles, course catalogs, grades, and settings.
*   **Logic:** Data here is linked to the `auth_db` via the **User ID (uid)**.

---

## Database 1: auth_db

### Table: users
The central repository for system access. This is the only table that stores password data.

| Column          | Type         | Constraints                                     | Description                                      |
| :-------------- | :----------- | :---------------------------------------------- | :----------------------------------------------- |
| `uid`           | `INT`        | **PK**, Auto-Increment                          | Unique System ID for every user.                 |
| `username`      | `VARCHAR(50)`| **Unique**, Not Null                            | Login identifier.                                |
| `password_hash` | `VARCHAR(255)`| Not Null                                        | BCrypt encrypted password.                       |
| `user_type`     | `TINYINT`    | Not Null                                        | `0`: Admin, `1`: Instructor, `2`: Student.       |
| `status`        | `INT`        | Default `0`                                     | `0`: Active, `1`: Suspended, `2`: Locked.        |
| `failed_attempts`| `INT`       | Default `0`                                     | Counter for incorrect logins (Locks at 5).       |

### Table: password_requests
Queue for users requesting password resets.

| Column              | Type         | Constraints                                     | Description                                      |
| :------------------ | :----------- | :---------------------------------------------- | :----------------------------------------------- |
| `req_id`            | `INT`        | **PK**, Auto-Increment                          | Unique request ID.                               |
| `uid`               | `INT`        | **FK** (`users.uid`)                            | The user requesting the change.                  |
| `new_password_hash` | `VARCHAR(255)`| Not Null                                        | The new password hash awaiting approval.         |
| `request_date`      | `TIMESTAMP`  | Default Current                                 | Time of request.                                 |

---

## Database 2: erp

### Table: students
Profile data for students.

| Column    | Type         | Constraints                                     | Description                                      |
| :-------- | :----------- | :---------------------------------------------- | :----------------------------------------------- |
| `uid`     | `INT`        | **PK**                                          | **Logical Link:** Matches `auth_db.users.uid`.   |
| `roll`    | `VARCHAR(50)`| **Unique**, Not Null                            | Official University Roll Number.                 |
| `program` | `VARCHAR(100)`| Not Null                                        | Degree program (e.g., B.Tech).                   |
| `year`    | `VARCHAR(10)`| Not Null                                        | Academic Batch/Year.                             |

### Table: instructors
Profile data for faculty.

| Column       | Type         | Constraints                                     | Description                                      |
| :----------- | :----------- | :---------------------------------------------- | :----------------------------------------------- |
| `uid`        | `INT`        | **PK**                                          | **Logical Link:** Matches `auth_db.users.uid`.   |
| `department` | `VARCHAR(100)`| Not Null                                        | Faculty Department (e.g., CSE).                  |

### Table: courses
The core academic catalog.

| Column          | Type         | Constraints                                     | Description                                      |
| :-------------- | :----------- | :---------------------------------------------- | :----------------------------------------------- |
| `cid`           | `INT`        | **PK**, Auto-Increment                          | Unique Course ID.                                |
| `code`          | `VARCHAR(20)`| Indexed                                         | Course Code (e.g., CSE101).                      |
| `name`          | `VARCHAR(200)`| Not Null                                        | Full Name (e.g., Intro to Java).                 |
| `credits`       | `INT`        | Check > 0                                       | Credit weight of the course.                     |
| `instructor_id` | `INT`        | Indexed                                         | Links to `instructors.uid`.                      |
| `seats`         | `INT`        | Check > 0                                       | Total student capacity.                          |
| `section`       | `VARCHAR(10)`| Not Null                                        | Section ID (e.g., "A", "B").                     |
| `description`   | `TEXT`       | Not Null                                        | Description & Drop Deadline metadata.            |

### Table: enrollments
Mapping table for Student-Course registration.

| Column            | Type         | Constraints                                     | Description                                      |
| :---------------- | :----------- | :---------------------------------------------- | :----------------------------------------------- |
| `enrollment_id`   | `INT`        | **PK**, Auto-Increment                          | Unique Record ID.                                |
| `student_id`      | `INT`        | **FK** (`students.uid`)                         | The Student.                                     |
| `course_id`       | `INT`        | **FK** (`courses.cid`)                          | The Course.                                      |
| **Constraint**    |              | **Unique Key**                                  | `(student_id, course_id)` prevents duplicates.   |

### Table: components
Defines the grading structure for a specific course.

| Column       | Type         | Constraints                                     | Description                                      |
| :----------- | :----------- | :---------------------------------------------- | :----------------------------------------------- |
| `cpid`       | `INT`        | **PK**, Auto-Increment                          | Component ID.                                    |
| `course_id`  | `INT`        | **FK** (`courses.cid`)                          | The Course this belongs to.                      |
| `name`       | `VARCHAR(100)`| Not Null                                        | Name (e.g., Midterm, Quiz 1).                    |
| `max_marks`  | `FLOAT`      | Not Null                                        | Maximum obtainable score.                        |
| `weightage`  | `FLOAT`      | Not Null                                        | Percentage weight in final grade.                |

### Table: scores
Actual grades obtained by students.

| Column         | Type         | Constraints                                     | Description                                      |
| :------------- | :----------- | :---------------------------------------------- | :----------------------------------------------- |
| `score_id`     | `INT`        | **PK**, Auto-Increment                          | Score Record ID.                                 |
| `student_id`   | `INT`        | **FK** (`students.uid`)                         | The Student.                                     |
| `component_id` | `INT`        | **FK** (`components.cpid`)                      | The Grading Component.                           |
| `score`        | `FLOAT`      | Not Null                                        | The marks obtained.                              |

### Table: timings
Weekly schedule for courses (One course can have multiple timings).

| Column        | Type         | Constraints                                     | Description                                      |
| :------------ | :----------- | :---------------------------------------------- | :----------------------------------------------- |
| `tid`         | `INT`        | **PK**, Auto-Increment                          | Timing ID.                                       |
| `course_id`   | `INT`        | **FK** (`courses.cid`)                          | The Course.                                      |
| `day_of_week` | `TINYINT`    | 1-7                                             | 1=Monday ... 7=Sunday.                           |
| `start_time`  | `TIME`       | Not Null                                        | Class start time.                                |
| `duration`    | `TIME`       | Not Null                                        | Duration (converted from minutes).               |

### Table: settings
System-wide configuration storage.

| Column          | Type         | Constraints                                     | Description                                      |
| :-------------- | :----------- | :---------------------------------------------- | :----------------------------------------------- |
| `setting_id`    | `INT`        | **PK**, Auto-Increment                          | Unique ID.                                       |
| `setting_key`   | `VARCHAR(100)`| **Unique**                                      | Key (e.g., `maintenance_mode`).                  |
| `setting_value` | `TEXT`       | Not Null                                        | Value (e.g., `true`).                            |

---

## SQL Views

These views are used by the application to generate reports by joining data across both databases using table qualification (e.g., `auth_db.users`).

**1. student_enrollments**
*   **Purpose:** Detailed roster for instructors/admins.
*   **Data Source:** Joins `erp.students` ↔ `auth_db.users` ↔ `erp.courses`.

**2. student_scores_view**
*   **Purpose:** Full grade report for students/transcripts.
*   **Data Source:** Joins `erp.students` ↔ `auth_db.users` ↔ `erp.scores` ↔ `erp.components`.