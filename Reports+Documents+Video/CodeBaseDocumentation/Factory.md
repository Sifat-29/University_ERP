# Package: `Factory`

The `Factory` package implements the **Factory Design Pattern** to centralize the creation of user objects. It decouples the logic of instantiating specific user types (`Student`, `Instructor`, `Admin`) from the rest of the application, ensuring consistent object initialization.

## Class: `UserFactory`
**Role:** Provides static methods to create instances of `User` subclasses. It distinguishes between creating **new** users (for registration) and reconstructing **existing** users (from the database).

### Key Functions:

#### 1. General User Creation
*   **`createExistingUser(int uid, ..., int userType)`**:
    *   **Usage:** Used by `UserDAO` when the specific type of user is known via the `user_type` column, but the full profile data (courses, grades) is not yet required or available.
    *   **Behavior:** Returns a "lightweight" object of the correct subclass (`Student`, `Instructor`, or `Admin`) with empty collections for their specific data fields.

#### 2. Student Factory Methods
*   **`createNewStudent(...)`**:
    *   **Usage:** Called during student registration.
    *   **Behavior:** Instantiates a `Student` using the "New User" constructor, which triggers **password hashing**.
*   **`createCompleteStudent(...)`**:
    *   **Usage:** Called by `StudentDAO`.
    *   **Behavior:** Reconstructs a full `Student` object using data fetched from both `auth_db` and `erp` database, including enrolled courses and scores.

#### 3. Instructor Factory Methods
*   **`createNewInstructor(...)`**:
    *   **Usage:** Called during instructor registration.
    *   **Behavior:** Instantiates an `Instructor` using the "New User" constructor (hashes password).
*   **`createCompleteInstructor(...)`**:
    *   **Usage:** Called by `InstructorDAO`.
    *   **Behavior:** Reconstructs a full `Instructor` object, including the list of courses they teach.

#### 4. Admin Factory Methods
*   **`createNewAdmin(...)`**:
    *   **Usage:** Called during admin registration.
    *   **Behavior:** Instantiates an `Admin` with a newly hashed password.
*   **`createCompleteAdmin(...)`**:
    *   **Usage:** Called by `AdminDAO`.
    *   **Behavior:** Reconstructs an existing `Admin` object with their stored credentials.