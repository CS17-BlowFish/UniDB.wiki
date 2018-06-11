# Control Flow

- [Control Flow](#control-flow)
  * [How to let the user choose the next activity](#how-to-let-the-user-choose-the-next-activity)
  * [Login Screen](#login-screen)
  * [Admin](#admin)
    + [Admin Home Screen](#admin-home-screen)
    + [Activity 1: Add User](#activity-1-add-user)
    + [Activity 2: Delete User](#activity-2-delete-user)
    + [Activity 3: Change Password](#activity-3-change-password)
  * [Faculty](#faculty)
    + [Faculty Home Screen](#faculty-home-screen)
    + [Activity 1: Open new course](#activity-1-open-new-course)
    + [Activity 2: Summarize scores of a courses](#activity-2-summarize-scores-of-a-courses)
    + [Activity 3: Modify scores of a courses](#activity-3-modify-scores-of-a-courses)
    + [Activity 4: Change Password](#activity-4-change-password)
  * [Student](#student)
    + [Student Home Screen](#student-home-screen)
    + [Activity 1: View Profile](#activity-1-view-profile)
      - [Sub-Activity 1.1. View GPA](#sub-activity-11-view-gpa)
      - [Sub-Activity 1.2. View registered courses](#sub-activity-12-view-registered-courses)
      - [Sub-Activity 1.3. View registered courses this semester](#sub-activity-13-view-registered-courses-this-semester)
    + [Activity 2: Register for a course](#activity-2-register-for-a-course)
    + [Activity 3: Deregister a course](#activity-3-deregister-a-course)
    + [Activity 4: Change Password](#activity-4-change-password-1)


## How to let the user choose the next activity
For each screen, let the user choose the next action by listing all possible activities, each with a number and let the user input a **number** to choose. (1, 2, 3, etc.)


## Login Screen
1. Clear the screen.
2. Let the user input the `user_id` and `password`.
3. Check if the `user_id` - `password` pair exists in the `user` table.
```
IN user SELECT user_id, password, user_type WHERE (user_id == <user id>) AND (password == <password>)
```
*Replace things in the <> with the input.*

4. Verify if the `user_id` - `password` pair exists:
* If YES, create a new session with the `user_id` and the `user_type` and
run the session. This session maybe the AdminSession, FacultySession or StudentSession, according to the `user_type`.
* If NO, relaunch the login screen and notify the user.


## Admin
### Admin Home Screen
The Admin Home Screen provides 3 options:
1. Add User
2. Delete User
3. Change Password


### Activity 1: Add User
Steps:
* Let the admin input `user_type`. A `user_id` and the `password` will be given by the program accordingly.
*If the `user_type` is invalid, notify then exit the activity.*
* According to the `user_type`, let the user input other informations.
* Get the id of the user. The id will also be the password.
* Insert the new user into the `user` table with the query:
```
IN user INSERT (user_id = <user id>) AND (password = <password>) AND (user_type = <user type>) 
```
* Insert the new user into the `student` or `faculty` table (depends on `user_type`) with the query:
```
IN <table_name> INSERT ... AND ... ...
```

### Activity 2: Delete User
*There should only be one way to delete a user: delete by `user_id`.*

Step:
* Let the admin choose the type of user to delete.
* Let the admin choose the way to delete (by user id, by name, by phone number, by address)

If it is searching by id, do "exact search" (==). If the id is of a faculty member, search in the
`faculty` table. If the id is of a student, search in the `student` table.
```
IN faculty SELECT * WHERE (faculty_id == <id>)
```

If it is searching by name or phone number or address, check if the keyword is a substring of the name by using the `CONTAINS` keyword:
```
IN faculty SELECT * WHERE (faculty_name CONTAINS <keyword>)
```
* After searching, show the result on the screen (data from the `faculty` or `student` table).
* Let the admin input the `user_id` to delete.
* Delete the user from the `user` table. (other tables will be taken care of later :) )
```
IN user REMOVE WHERE user_id = <user_id>
```


### Activity 3: Change Password
Let the admin input the password. Then call the query:
```
IN user SET (password = <password>) WHERE (user_id == <user id>)
```


## Faculty
### Faculty Home Screen
The Faculty Home Screen provides 4 options:
1. Open new course
2. Summarize scores of a courses
3. Modify scores of a courses
4. Change Password

### Activity 1: Open new course
Steps:
* Check if the faculty has reached the maximum number of courses this semester (5 courses)
```
IN course SELECT course_id WHERE (semester_id == <semester id>)
```
*If the limit has been reached, notify and exit activity*
* Let the faculty input the course information.
* Insert the course into the `course` table.
```
IN course INSERT (... = ...) AND (... = ...) AND (... = ...)
```
 
### Activity 2: Summarize scores of a courses
Steps:
* Search all courses of the faculty.
```
IN course SELECT * WHERE (faculty_id == <faculty id>)
```
* Let the faculty choose the course **by id** and show scores.
```
IN score SELECT * WHERE (course_id == <course id>)
```

### Activity 3: Modify scores of a courses
* Search all courses of the faculty.
```
IN course SELECT * WHERE (faculty_id == <faculty id>)
```
* Let the faculty choose the course **by id** and show scores.
```
IN score SELECT * WHERE (course_id == <course id>)
```
* Let the faculty input the student id and the modified score.
```
IN score SET (score = ) WHERE (course_id == <course id>) AND (student_id = <student id>)
```

### Activity 4: Change Password
Let the faculty input the password. Then call the query:
```
IN user SET (password = <password>) WHERE (user_id == <user id>)
```


## Student
### Student Home Screen
The Student Home Screen provides 4 options:
1. View Profile
2. Register for a course
3. Deregister a course
4. Change Password

### Activity 1: View Profile
The View Profile screen provides 3 options:
1. View GPA
2. View registered courses
3. View registered course this semester

#### Sub-Activity 1.1. View GPA
Steps:
* Query all of the scores of the student.
```
IN score SELECT * WHERE (student_id == <student id>)
```
* Calculate the GPA. Note that **we need to left the negative scores out**.

#### Sub-Activity 1.2. View registered courses
Steps:
* Query all of the course ids (all semesters) that the student registered.
```
IN score SELECT * WHERE (student_id == <student id>)
```
* Query all of the course ids (all semesters) that the student registered.
```
IN score SELECT course_id WHERE (student_id == <student id>)
```
* For each `course_id`, find the course in the `course` table.
```
IN course SELECT * WHERE (course_id == <course id>)
```

#### Sub-Activity 1.3. View registered courses this semester
Steps:
* Query all of the course ids (all semesters) that the student registered.
```
IN score SELECT course_id WHERE (student_id == <student id>)
```
* For each `course_id`, select only the courses of this semester.
```
IN course SELECT * WHERE (course_id == <course id>) AND (semester_id = <semester_id>)
```


### Activity 2: Register for a course

Steps:
* Check if the number of courses this semester of the student has exceeded 20 or not.
```
IN score SELECT course_id WHERE (semester_id = <semester_id>) AND (student_id == <student id>)
```
* View available courses this semester:
```
IN course SELECT * WHERE (semester_id == <semester id>)
```
* Choose the course by `course_id`.
* Check if the student has already register for the chosen course (use the `score` table).
```
IN score SELECT student_id WHERE (course_id == <course_id>) AND (student_id == <student_id>)
```
*If the student has registered already, notify and exit the activity*.
* Insert a new row into the `score` table, with default score `-1`.
```
IN score INSERT (course_id = <course_id>) AND (student_id = <student_id) AND (score = -1)
```


### Activity 3: Deregister a course
Steps:
* View registered courses off this semester (similar to sub-activity 1.2)
* Let the student input the `course_id` to deregister.
* Check if the score is negative 
*If the score is positive, then the student is **not allowed** to deregister. Exit the activity.*
* Call the query:
```
IN score REMOVE WHERE (student_id == <student id>) AND (course_id == <course id>)
```


### Activity 4: Change Password
Let the student input the password. Then call the query:
```
IN user SET (password = <password>) WHERE (user_id == <user id>)
```
