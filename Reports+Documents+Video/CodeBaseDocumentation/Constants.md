# Package: `Constants`

The `Constants` package defines enumerations (Enums) used throughout the application to ensure type safety, code readability, and consistent mapping between the Java application and the Database values.

## 1. `UserRole.java` (Enum)
**Role:** Defines the specific roles a user can hold within the ERP system. This is central to the Role-Based Access Control (RBAC) logic.

### Enum Constants:
*   **`ADMIN`** (Database Value: `0`): Full system access.
*   **`INSTRUCTOR`** (Database Value: `1`): Access to course management and grading.
*   **`STUDENT`** (Database Value: `2`): Access to enrollment and transcript viewing.

### Key Functions:
*   **`getIndex()`**: Returns the integer representation of the role for storage in the database `user_type` column.
*   **`fromIndex(int idx)`**: A static helper method that converts an integer from the database back into a `UserRole` enum object.

---

## 2. `DayOfWeek.java` (Enum)
**Role:** Represents the days of the week for scheduling Course Timings.

### Enum Constants:
*   **`MONDAY`** through **`SUNDAY`**.

### Key Properties:
*   **Index:** An integer (1-7) used to store the day in the database.
*   **Short Name:** A string (e.g., "MON", "TUE") used for displaying schedules in the UI (Tables/Timetables).

### Key Functions:
*   **`getIndex()`**: Returns the database integer value.
*   **`getShortName()`**: Returns the abbreviated string for UI display.
*   **`fromIndex(int idx)`**: A static helper method that converts a database integer back into a `DayOfWeek` enum object.