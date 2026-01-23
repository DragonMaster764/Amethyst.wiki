1/22/26
Members Present: Micah, Danie, Tanner

New Business:
* Database Schema Created
* Jobs assigned to be completed by Tuesday

Below is the database schema we created to help with diagramming:
### User Table
• User - Purpose: Authentication & account-level preferences 
  o user_id (PK)
  o name
  o role (admin, student)
  o email (unique)
  o password_hash
  o password_salt
  o user_creation_date
  o last_login_time
  o notification_preferences

### Student Table
• Student - Purpose: Student-specific profile details (Separated from User for clarity and scalability) 
  o student_id (PK)
  o user_id (FK, unique)
  o school_name
  o student_type (high_school, college)
  o major (nullable — college only)
  o school_district (nullable — high school only)
  o graduation_year
  o State

### Course Table
• Course - Purpose: Academic classes for planning and tracking 
  o course_id (PK)
  o user_id (FK)
  o title
  o term
  o meeting_time
  o instructor_name
  o color_label

### Assignment Table
• Assignment - Purpose: Course-related graded work 
  o assignment_id (PK)
  o course_id (FK)
  o user_id (FK)
  o title
  o description
  o due_time
  o status
  o priority
  o estimated_minutes
  o grade
  o updated_time

### Task Table
• Task - Purpose: General to-do items (academic or personal) 
  o task_id (PK)
  o user_id (FK)
  o title
  o notes
  o due_time (nullable)
  o status
  o priority
  o estimated_minutes
  o completed (boolean)

### Reminder Table
• Reminder - Purpose: Notifications for important items 
  o reminder_id (PK)
  o user_id (FK)
  o target_type (assignment, task, event)
  o target_id
  o remind_at

### StudySession Table
• StudySession - Purpose: Time tracking & focused work (non-Pomodoro and Pomodoro-compatible) 
  o session_id (PK)
  o user_id (FK)
  o course_id (FK, nullable)
  o start_time
  o end_time
  o planned_minutes
  o actual_minutes
  o Notes
