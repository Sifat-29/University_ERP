# Package: `Users`

The `Users` package contains the data models (entities) representing the different actors within the University ERP system. It implements an object-oriented hierarchy where specific roles (Admin, Student, Instructor) inherit shared functionality (authentication, identity) from a base abstract class.

## Class: `User` (Abstract)
**Role:** The base class for all user types. It handles core identity management and security logic, specifically password hashing and authentication verification using BCrypt.

### Key Functions & Constructors:
*   **`User(String username, String password)`**:
    *   **Context:** Used when registering a **new** user.
    *   **Logic:** Takes a plaintext password, generates a salt, and stores the **BCrypt hash** immediately. It sets the initial status to `0` (Active).
*   **`User(int uid, String username, String passwordHash, int status)`**:
    *   **Context:** Used when loading an **existing** user from the database.
    *   **Logic:** Populates the object with data already stored in the DB. Does *not* re-hash the password string passed to it (as it expects an already hashed string).
*   **`checkPassword(String password)`**:
    *   **Logic:** Uses `BCrypt.checkpw()` to compare a plaintext password input against the stored `passwordHash`. Returns `true` if they match.
*   **`setPasswordHash(String password)`**:
    *   **Logic:** Hashes a plaintext password and updates the stored hash.
*   **Getters/Setters**: Standard accessors for UID, Username, Status, and LastLogin.

---

## Class: `Student`
**Extends:** `User`
**Role:** Represents a student entity, containing academic details and enrollment data.

### Key Functions & Constructors:
*   **`Student(String username, String password, String roll, String program, String year)`**:
    *   **Context:** Registration of a new student.
    *   **Logic:** Validates that roll number, program, and year are not null/empty before initializing.
*   **`Student(int id, String username, String passwordHash, int status, String roll, String program, String year, List<Course> courses, Map<Component, Integer> scores)`**:
    *   **Context:** Reconstruction of an existing student from the Database.
    *   **Logic:** Loads the student's academic profile, including their enrolled `courses` list and their grade `scores`.
*   **Getters/Setters**: Accessors for Roll Number, Program, Year, Course List, and Score Map.

---

## Class: `Instructor`
**Extends:** `User`
**Role:** Represents a faculty member entity, containing departmental information and teaching assignments.

### Key Functions & Constructors:
*   **`Instructor(String username, String password, String department)`**:
    *   **Context:** Registration of a new instructor.
    *   **Logic:** Validates that the department is not null/empty.
*   **`Instructor(int id, String username, String passwordHash, int status, String department, List<Course> courses)`**:
    *   **Context:** Reconstruction of an existing instructor from the Database.
    *   **Logic:** Loads the instructor's profile and the list of `courses` they are currently teaching.
*   **Getters/Setters**: Accessors for Department and the list of Courses taught.

---

## Class: `Admin`
**Extends:** `User`
**Role:** Represents a system administrator with elevated privileges. While it currently shares the exact structure of a `User`, it is distinct in type to allow for role-based access control (RBAC) in the Service layer.

### Key Functions & Constructors:
*   **`Admin(String username, String password)`**:
    *   **Context:** Creating a new admin account.
*   **`Admin(int id, String username, String passwordHash, int status)`**:
    *   **Context:** Loading an admin from the Database.