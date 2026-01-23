1/22/26
Members Present: Micah, Danie, Tanner

New Business:
* Database Schema Created
* Jobs assigned to be completed by Tuesday
> Micah: UML Diagram / Intro <br>
> Tanner: Functional Requirements <br>
> Danie: Functional Requirements / UML / Intro <br>

Below is the database schema we created to help with diagramming:

---

# Database Schema

## 1. User
**Purpose:** Authentication & account-level preferences

| Field | Details |
| :--- | :--- |
| `user_id` | **PK** |
| `name` | |
| `role` | (admin, student) |
| `email` | (unique) |
| `password_hash` | |
| `password_salt` | |
| `user_creation_date` | |
| `last_login_time` | |
| `notification_preferences` | |

---

## 2. Student
**Purpose:** Student-specific profile details (Separated from User for clarity and scalability)

| Field | Details |
| :--- | :--- |
| `student_id` | **PK** |
| `user_id` | **FK** (unique) |
| `school_name` | |
| `student_type` | (high_school, college) |
| `major` | (nullable — college only) |
| `school_district` | (nullable — high school only) |
| `graduation_year` | |
| `State` | |

---

## 3. Course
**Purpose:** Academic classes for planning and tracking

| Field | Details |
| :--- | :--- |
| `course_id` | **PK** |
| `user_id` | **FK** |
| `title` | |
| `term` | |
| `meeting_time` | |
| `instructor_name` | |
| `color_label` | |

---

## 4. Assignment
**Purpose:** Course-related graded work

| Field | Details |
| :--- | :--- |
| `assignment_id` | **PK** |
| `course_id` | **FK** |
| `user_id` | **FK** |
| `title` | |
| `description` | |
| `due_time` | |
| `status` | |
| `priority` | |
| `estimated_minutes` | |
| `grade` | |
| `updated_time` | |

---

## 5. Task
**Purpose:** General to-do items (academic or personal)

| Field | Details |
| :--- | :--- |
| `task_id` | **PK** |
| `user_id` | **FK** |
| `title` | |
| `notes` | |
| `due_time` | (nullable) |
| `status` | |
| `priority` | |
| `estimated_minutes` | |
| `completed` | (boolean) |

---

## 6. Reminder
**Purpose:** Notifications for important items

| Field | Details |
| :--- | :--- |
| `reminder_id` | **PK** |
| `user_id` | **FK** |
| `target_type` | (assignment, task, event) |
| `target_id` | |
| `remind_at` | |

---

## 7. StudySession
**Purpose:** Time tracking & focused work (non-Pomodoro and Pomodoro-compatible)

| Field | Details |
| :--- | :--- |
| `session_id` | **PK** |
| `user_id` | **FK** |
| `course_id` | **FK** (nullable) |
| `start_time` | |
| `end_time` | |
| `planned_minutes` | |
| `actual_minutes` | |
| `Notes` | |
