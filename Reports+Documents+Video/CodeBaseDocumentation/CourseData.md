# Package: `CourseData`

The `CourseData` package defines the core data models related to the academic curriculum. It encapsulates the details of courses, their scheduling, and their grading structure. These classes are primarily used by the Service and DAO layers to pass course-related information throughout the application.

## 1. `Course.java`
Represents a specific offering of a subject (e.g., "Introduction to Programming" Section A).

### Key Responsibilities:
*   **Course Metadata:** Stores Code (e.g., CSE101), Name, Description, Credits, and Section.
*   **Capacity Management:** Tracks the total `seats` available for the course.
*   **Relationships:**
    *   **Instructor:** Stores the `instructorID` linking to the faculty teaching the course.
    *   **Timetable:** Contains a list of `Timings` objects defining when classes meet.
    *   **Grading:** Contains a list of `Component` objects defining how students are graded.

### Constructors:
1.  **New Course Constructor:** Used when creating a course. It initializes the ID to -1 (indicating it's not yet in the DB) and validates all inputs (e.g., credits must be > 0).
2.  **Existing Course Constructor:** Used when loading a course from the database. It populates the ID and all associated lists (components, timings).

---

## 2. `Component.java`
Represents a specific grading criterion for a course (e.g., "Midterm Exam", "Assignment 1").

### Key Responsibilities:
*   **Grading Structure:** Defines the `name`, `maxMarks` (e.g., 50 points), and `weightage` (e.g., 30% of the final grade).
*   **Validation:** Ensures that weightage and max marks are positive values.

### Constructors:
1.  **New Component:** Validates input and sets ID to -1.
2.  **Existing Component:** Reconstructs the object with its database ID.

---

## 3. `Timings.java`
Represents a single class session in the weekly schedule.

### Key Responsibilities:
*   **Scheduling:** Stores the `DayOfWeek` (Enum), `startTime` (LocalTime), and `duration` (Duration) of the class.
*   **Conflict Checking:** Used by the `CourseService` to detect if a student's new course overlaps with an existing one.

### Constructors:
1.  **Standard Constructor:** Initializes the day, start time, and duration. Note that `DayOfWeek` is a custom Enum from the `Constants` package.