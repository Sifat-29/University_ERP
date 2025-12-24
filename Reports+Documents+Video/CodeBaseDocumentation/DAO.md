# Package: `DAO` (Data Access Object)

The `DAO` package is responsible for all direct database interactions. It abstracts the complexity of SQL queries from the rest of the application.

## 1. `AdminDAO.java`
**Role:** Manages database operations specific to Admin users.

### Key Functions:
*   **`addAdmin(Admin admin)`**:
    *   **Logic:** Calls `UserDAO.addUser()` to insert the admin into the `auth_db.users` table with the `ADMIN` role.
    *   **Why:** Admins do not have a separate profile table in the ERP database (unlike students/instructors), so they only exist in the Auth DB.
*   **`getAllAdmins()`**:
    *   **Logic:** Queries `auth_db.users` for all records where `user_type = ADMIN`.
*   **`deleteAdmin(int uid)`**:
    *   **Logic:** Removes the admin record from the `auth_db`.

---

## 2. `BackupDAO.java`
**Role:** Handles the system-wide Backup and Restore functionality by interfacing with the operating system's command line.

### Key Functions:
*   **`performBackup(String savePath)`**:
    *   **Logic:** Constructs a `mysqldump` command to export **both** `auth_db` and `erp` databases into a single `.sql` file.
    *   **Process:** Uses Java's `ProcessBuilder` to execute the command safely.
*   **`performRestore(String sourcePath)`**:
    *   **Logic:** Constructs a `mysql` command to import a `.sql` file back into the database server.
    *   **Process:** Reads the file stream and pipes it into the `mysql` process's standard input.

---

## 3. `ComponentDAO.java`
**Role:** Manages the grading components (e.g., "Midterm", "Final", "Quiz") associated with a course.

### Key Functions:
*   **`addComponent(int courseId, Component c)`**:
    *   **Logic:** Inserts a new component definition into `erp.components` linked to a specific course ID.
*   **`getComponentsByCourse(int courseId)`**:
    *   **Logic:** Retrieves all grading components for a given course. Used by the Instructor Dashboard to build the Gradebook columns.
*   **`deleteComponent(int cpid)`**:
    *   **Logic:** Removes a component. Database constraints automatically cascade this delete to remove associated student scores.

---

## 4. `CourseDAO.java`
**Role:** Manages Course definitions and their schedules.

### Key Functions:
*   **`addCourse(Course c)`**:
    *   **Logic:** Transactional operation. First inserts the course into `erp.courses`. If successful, it iterates through the `Timings` list and inserts schedule details into `erp.timings`.
*   **`updateCourse(Course c)`**:
    *   **Logic:** Updates core course details (credits, name, instructor). Note that updating timings usually requires a delete-insert strategy handled by the Service layer.
*   **`getAvailableSeats(int cid)`**:
    *   **Logic:** Calculates `Total Seats - Count(Enrollments)` dynamically to prevent over-enrollment.

---

## 5. `DatabaseConnection.java`
**Role:** Manages the connection pools for the Dual-Database architecture.

### Key Functions:
*   **`getAuthConnection()`**: Returns a connection to `auth_db` (Credentials/Users).
*   **`getErpConnection()`**: Returns a connection to `erp` (Academic Data).
*   **Configuration:** Contains the JDBC URL, Username, and Password constants.

---

## 6. `EnrollmentDAO.java`
**Role:** Manages the link between Students and Courses.

### Key Functions:
*   **`enrollStudent(int studentId, int courseId)`**:
    *   **Logic:** Inserts a record into `erp.enrollments`. Fails if the unique constraint (student+course) is violated.
*   **`dropEnrollment(...)`**:
    *   **Logic:** Removes the record from `erp.enrollments`.
*   **`isEnrolled(...)`**:
    *   **Logic:** Checks if a specific student-course pair exists. Used for validation before enrollment.

---

## 7. `InstructorDAO.java`
**Role:** A "Hybrid" DAO that manages Instructor entities across both databases.

### Key Functions:
*   **`addInstructor(Instructor i)`**:
    *   **Logic:**
        1.  Calls `UserDAO` to insert login credentials into `auth_db`.
        2.  Takes the generated `UID` and inserts profile details (Department) into `erp.instructors`.
*   **`getAllInstructors()`**:
    *   **Logic:** Fetches all rows from `erp.instructors`. For each row, it queries `auth_db` to get the username and status.

---

## 8. `PasswordRequestDAO.java`
**Role:** Manages the "Forgot/Change Password" workflow.

### Key Functions:
*   **`createRequest(int uid, String newHash)`**:
    *   **Logic:** Stores a request in `auth_db.password_requests` containing the user ID and the *new* hashed password they want.
*   **`getAllRequests()`**:
    *   **Logic:** Returns a list of pending requests for the Admin to review.
*   **`deleteRequest(int reqId)`**:
    *   **Logic:** Removes the request after it has been approved or rejected.

---

## 9. `ScoreDAO.java`
**Role:** Manages student grades.

### Key Functions:
*   **`setScore(...)`**:
    *   **Logic:** "Upsert" logic. Checks if a score exists for (Student + Component). If yes, updates it; otherwise, inserts a new record.
*   **`calculateFinalGrade(...)`**:
    *   **Logic:** SQL Aggregation. Calculates `SUM((score / max_marks) * weightage)` for a specific student in a course to determine their final percentage.

---

## 10. `SettingsDAO.java`
**Role:** Manages system-wide configuration (Key-Value pairs).

### Key Functions:
*   **`getSetting(String key)`**: Retrieves a value (e.g., is "Maintenance Mode" true or false?).
*   **`setSetting(String key, String value)`**: Updates or creates a configuration entry.

---

## 11. `StudentDAO.java`
**Role:** A "Hybrid" DAO managing Student entities.

### Key Functions:
*   **`addStudent(Student s)`**:
    *   **Logic:** Similar to InstructorDAO. Creates Auth record first, then ERP profile record.
*   **`getStudentById(int uid)`**:
    *   **Logic:** Joins data from `auth_db` (username) and `erp` (roll number, year) to reconstruct a full `Student` object.
*   **`getEnrolledCourses(int uid)`**:
    *   **Logic:** Helper to fetch the list of `Course` objects a student is taking.

---

## 12. `UserDAO.java`
**Role:** The core security DAO dealing strictly with `auth_db`.

### Key Functions:
*   **`authenticateUser(String username, String password)`**:
    *   **Logic:** Fetches the stored hash for the username. Uses `BCrypt` to verify the input password matches the hash.
*   **Lockout Logic**:
    *   **`incrementFailedAttempts(int uid)`**: Adds +1 to the failure counter.
    *   **`lockAccount(int uid)`**: Sets `status = 2` (Locked) if attempts > 5.
    *   **`unlockAccount(int uid)`**: Admin function to reset status to 0 and attempts to 0.
*   **`updatePasswordHash(...)`**: Updates the password hash directly (used when Admin approves a reset request).