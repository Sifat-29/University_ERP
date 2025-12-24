# Package: `Frontend`

The `Frontend` package contains the User Interface (UI) layer of the application, built using **Java Swing**. It follows a modified Model-View-Controller (MVC) pattern where `AppController` acts as the central controller managing views (Panels/Dashboards) and communicating with the backend via the `ServiceManager`.

## 1. `Main.java`
**Role:** The entry point of the application.

### Key Functions:
*   **`main(String[] args)`**:
    *   Initializes the Look and Feel (Theme).
    *   Calls `DatabaseSeeder.run()` to ensure the database has a default admin user if it's empty.
    *   Launches the `AppController` on the Swing Event Dispatch Thread (EDT) to ensure thread safety.

---

## 2. `AppController.java`
**Role:** The core controller class that orchestrates the entire UI flow. It manages the main application window (`JFrame`) and transitions between different screens (Login, Student Dashboard, Instructor Dashboard, Admin Dashboard).

### Key Components:
*   **`CardLayout`**: Used to swap between different panels (screens) within the single main window, creating a smooth "single-page application" feel.
*   **`loginSuccess(User, Role)`**: Called by the Login panel upon successful authentication. It determines which dashboard to create and display based on the user's role.
*   **`logout()`**: Clears the session in `AuthService` and returns the user to the Login screen.
*   **`BackgroundTask`**: An internal helper class extending `SwingWorker`. It executes long-running tasks (database queries) on a background thread to prevent the UI from freezing, while showing a loading indicator.

---

## 3. `ThemeSetup.java`
**Role:** Configuration class for the application's visual appearance.

### Key Functions:
*   **`setup()`**:
    *   Attempts to apply the **FlatLaf** (Flat Light Look and Feel) library for a modern UI.
    *   Falls back to the standard "Nimbus" look and feel if FlatLaf is not found.
    *   Sets global UI properties like button rounding, focus width, and table line visibility.

---

## 4. Dashboard Panels (Inner Classes in `AppController`)

### **`LoginPanel`**
*   Provides fields for username and password.
*   Calls `AuthService.login()` asynchronously.
*   Handles error messages (e.g., "Invalid credentials", "Account Locked").

### **`BaseDashboard` (Abstract)**
*   A template class extended by all role-specific dashboards.
*   **Sidebar:** Contains navigation buttons and the "Change Password" button.
*   **Maintenance Banner:** Automatically checks `MaintenanceService` and displays a red warning banner if the system is in maintenance mode.
*   **Logout:** Provides a consistent logout button in the header.

### **`StudentDashboard`**
*   **Catalog:** View available courses, filter by search terms, and enroll (with validation).
*   **My Courses:** View enrolled courses and drop them (respecting deadlines).
*   **Timetable:** View class schedules.
*   **Grades:** View grades and download an official transcript (CSV).

### **`InstructorDashboard`**
*   **My Classes:** View assigned courses and student rosters.
*   **Gradebook:**
    *   An editable table for entering marks for specific grading components (Quiz, Midterm, etc.).
    *   **Compute Grades:** A dialog to set custom thresholds (e.g., A >= 90) and automatically calculate final letter grades based on weighted averages.
    *   **Stats:** View class averages, min/max scores, and export performance reports.

### **`AdminDashboard`**
*   **Manage Users:**
    *   Add new Students, Instructors, or Admins.
    *   Delete users (with safety checks).
    *   **Unlock Accounts:** Unlock users who have been locked out due to too many failed login attempts.
*   **Manage Courses:**
    *   Create new courses with complex structures (Timings, Grading Components).
    *   Edit existing course details.
*   **Security:**
    *   View and Approve/Reject pending password change requests from users.
*   **Backup/Restore:**
    *   Interface to backup the entire database to a SQL file or restore from one.
*   **Settings:** Toggle "Maintenance Mode" to restrict non-admin write access.