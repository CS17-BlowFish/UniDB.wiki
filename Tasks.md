# Tasks

(date: 11/06/2018)


Each person please choose a task to do. Please notify others in our
Facebook group which task is yours.

To do these tasks, read the notes on [Control Flow](https://github.com/CS17-BlowFish/UniDB/wiki/Control-Flow) and [Database](https://github.com/CS17-BlowFish/UniDB/wiki/Database-Structure-&-Commands), as well
the files `db.cpp` and `io.cpp` to use them properly:

* To get the input of the users, use the IO class in the `io.cpp` file.
* To query the database, use the functions in the `db.cpp` file.

I have created the `.h` files and the declarations of the functions. You just need to implement the functions you choose in the `.cpp` files.

If you need to create additional functions, create them in the global scope in the `.cpp` file and add the declaration to the corresponding `.h` file.

You do NOT need to compile your code. When we finish all the pieces, we will
compile and debug later. Try to code and commit to Github when you are done,
so that I and other members can review your code.

If you need further explanation for your task, please ask me ASAP through Facebook.


## Task 1: (assigned to Tien)
* AdminSession::ChangePassword()
* FacultySession::ChangePassword()
* StudentSession::ChangePassword()
* AdminSession::AddUserActivity()
* AdminSession::DeleteUserActivity()


## Task 2: (assigned to Trai)
* IO class
* AdminSession::HomeScreen(), AdminSession::HomeHelper()
* FacultySession::HomeScreen(), FacultySession::HomeHelper()
* StudentSession::HomeScreen(), StudentSession::HomeHelper()

*Note that the `HomeHelper()` function is called inside the `HomeScreen()`
function*.


## Task 3: (assigned to Ho)
* FacultySession::OpenCourseActivity()
* FacultySession::SummarizeScoreActivity()


## Task 4:
* FacultySession::ModifyScoreActivity()
* StudentSession::CourseRegisterActivity()


## Task 5
* StudentSession::CourseDeregisterActivity()
* StudentSession::ViewProfileActivity()