# Package: `Service`

The `Service` package acts as the business logic layer of the ERP application. It bridges the gap between the User Interface (Frontend) and the Data Access Object layer (DAO). It enforces rules, handles transactions, manages session state, and ensures data integrity before committing changes to the database.

## Class: `ServiceManager` (Singleton)
**Role:** The central point of access for all services in the application. It ensures that services are initialized in the correct order and dependencies (like `AuthService` needed by `MaintenanceService`) are injected properly.

### Key Functions:
*   **`getInstance()`**: Returns the single instance of the `ServiceManager`. This is the entry point for the UI to access any backend logic.
*   **`getAuthService()`, `getCourseService()`, etc.**: Getters for specific service instances.
*   **`resetServices()`**: Clears the instance, useful for testing or full application resets.

---

## Class: `AuthService`
**Role:** Manages user authentication, authorization, session state, and security-related features like password changes and account lockouts.

### Key Functions:
*   **`login(String username, String password)`**:
    *   Authenticates a user against the `auth_db`.
    *   Checks for account suspension or lockout (5 failed attempts).
    *   Increments failed attempts on failure; resets them on success.
    *   Loads the complete user profile (Student/Instructor/Admin) upon success.
*   **`registerStudent(...)`, `registerInstructor(...)`, `registerAdmin(...)`**:
    *   Validates inputs (unique username, valid roll number, password length).
    *   Calls the respective DAO to create the user in both `auth_db` and `erp` database.
*   **`requestPasswordChange(String newPassword)`**:
    *   Allows a logged-in user to submit a request to change their password. The request is stored in the DB for Admin approval.
*   **`handlePasswordRequest(..., boolean approve)`**:
    *   Admin-only function to approve or reject a password change request.
*   **`unlockUser(int uid)`**:
    *   Admin-only function to unlock an account that was locked due to excessive failed login attempts.

---

## Class: `CourseService`
**Role:** Manages the academic catalog, including course creation, student enrollment, and course dropping logic.

### Key Functions:
*   **`enrollStudent(int studentId, int courseId)`**:
    *   **Validation Chain:**
        1.  Checks **Maintenance Mode** (writes are blocked if active).
        2.  Checks if the student and course exist.
        3.  Checks if already enrolled.
        4.  Checks seat availability.
        5.  Checks if the student has exceeded the credit limit (24 credits).
        6.  Checks if the student has exceeded the course limit (8 courses).
        7.  Checks for **Time Table Conflicts** (overlapping schedules).
    *   If all pass, calls `EnrollmentDAO` to register the student.
*   **`createCourse(...)`**:
    *   Admin/Instructor function to create a new course with specific timings and grading components.
    *   Validates input data and ensures weightage sums to 100% (handled in UI/Service coordination).
*   **`dropCourse(...)`**:
    *   Allows a student to withdraw from a course, provided the drop deadline hasn't passed (logic handled in coordination with `CourseUtil` in frontend).
*   **`checkScheduleConflict(...)`**:
    *   Compares the timings of a new course against the student's existing schedule to prevent overlaps.

---

## Class: `GradeService`
**Role:** Handles the assignment of grades, calculation of GPAs, and generation of transcripts.

### Key Functions:
*   **`assignGrade(...)`**:
    *   Allows an instructor to record a score for a specific component (e.g., Midterm).
    *   Validates that the score is within the valid range (0 to Max Marks).
    *   Blocks operation if **Maintenance Mode** is active.
*   **`calculateGPA(int studentId)`**:
    *   Computes the student's Cumulative Grade Point Average (CGPA).
    *   Iterates through all enrolled courses, calculates the weighted average score, converts it to a Grade Point (4.0 scale), and computes the credit-weighted average.
*   **`generateTranscript(int studentId)`**:
    *   Compiles a complete academic record for a student, including personal details, list of courses taken, grades received, and final CGPA.
*   **`getGradingProgress(...)`**:
    *   Returns statistics on how many students have been graded for a specific course component.

---

## Class: `MaintenanceService`
**Role:** Controls the system-wide "Maintenance Mode," which restricts write access to the database for non-admin users.

### Key Functions:
*   **`setMaintenanceMode(boolean enabled)`**:
    *   Toggles the global setting in the database.
    *   Logs who toggled it and when.
*   **`isMaintenanceModeActive()`**:
    *   Checks the current state of the system. Used by other services to gate functionality.
*   **`validateWriteOperation(User user, String operation)`**:
    *   A helper used by `CourseService` and `GradeService`.
    *   If Maintenance Mode is ON, it returns a failure result unless the user is an Admin, effectively making the system Read-Only for students and instructors.

---

## Class: `ExportService`
**Role:** Handles the logic for exporting data to external file formats (CSV).

### Key Functions:
*   **`exportTranscriptToCSV(...)`**:
    *   Fetches transcript data via `GradeService`.
    *   Formats the data into a structured CSV file (Student Info header, Course Grades table, Summary footer).
    *   Writes the file to the specified local path.
*   **`exportCourseGradesToCSV(...)`**:
    *   For instructors: Exports a grid of Student vs. Component scores for a specific course into a CSV file for offline record-keeping.