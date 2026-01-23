1/22/26
Members Present: Micah, Danie, Tanner

New Business:
* Database Schema Created
* Jobs assigned to be completed by Tuesday

Below is the database schema we created to help with diagramming:
• User - Purpose: Authentication & account-level preferences 
  • user_id (PK)
  • name
  • role (admin, student)
  • email (unique)
  • password_hash
  • password_salt
  • user_creation_date
  • last_login_time
  • notification_preferences

• Student - Purpose: Student-specific profile details (Separated from User for clarity and scalability) 
  • student_id (PK)
  • user_id (FK, unique)
  • school_name
  • student_type (high_school, college)
  • major (nullable — college only)
  • school_district (nullable — high school only)
  • graduation_year
  • State

• Course - Purpose: Academic classes for planning and tracking 
  • course_id (PK)
  • user_id (FK)
  • title
  • term
  • meeting_time
  • instructor_name
  • color_label

• Assignment - Purpose: Course-related graded work 
  • assignment_id (PK)
  • course_id (FK)
  • user_id (FK)
  • title
  • description
  • due_time
  • status
  • priority
  • estimated_minutes
  • grade
  • updated_time

• Task - Purpose: General to-do items (academic or personal) 
  • task_id (PK)
  • user_id (FK)
  • title
  • notes
  • due_time (nullable)
  • status
  • priority
  • estimated_minutes
  • completed (boolean)

• Reminder - Purpose: Notifications for important items 
  • reminder_id (PK)
  • user_id (FK)
  • target_type (assignment, task, event)
  • target_id
  • remind_at

• StudySession - Purpose: Time tracking & focused work (non-Pomodoro and Pomodoro-compatible) 
  • session_id (PK)
  • user_id (FK)
  • course_id (FK, nullable)
  • start_time
  • end_time
  • planned_minutes
  • actual_minutes
  • Notes

