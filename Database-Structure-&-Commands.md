# Database Structure & Commands

**I have uploaded the new version of the database in the repo, in the folder `uni-db/data`.**

## 1. Tables
### 1.1. `course`

| Field         | Data Type     | Length       | Description                   | Primary Key |
|---------------|---------------|--------------|-------------------------------|-------------|
| `course_id`   | `std::string` | 6 characters | 6 digits, auto-increment      | [x]         |
| `course_code` | `std::string` | 4 characters | 2 letters + 2 digits          | [ ]         |
| `course_name` | `std::string` |              |                               | [ ]         |
| `faculty_id`  | `std::string` | 5 characters | 'S' + 4 digits                | [ ]         |
| `semester_id` | `std::string` | 3 characters | 3 digits                      | [ ]         |
| `registered`  | int           |              | less than or equal to `slots` | [ ]         |
| `slots`       | int           |              |                               | [ ]         |


### 1.2. `faculty`

| Field                  | Data Type     | Length       | Description                    | Primary Key |
|------------------------|---------------|--------------|--------------------------------|-------------|
| `faculty_id`           | `std::string` | 5 characters | 'S' + 4 digits, auto-increment | [x]         |
| `faculty_name`         | `std::string` |              | uppercase                      | [ ]         |
| `faculty_dateofbirth`  | `std::string` |              |                                | [ ]         |
| `faculty_phonenumber`  | `std::string` |              |                                | [ ]         |
| `faculty_placeofbirth` | `std::string` |              |                                | [ ]         |


### 1.3. `score`

| Field        | Data Type     | Length       | Description                                                 | Primary Key |
|--------------|---------------|--------------|-------------------------------------------------------------|-------------|
| `course_id`  | `std::string` | 6 characters | 6 digits                                                    | [ ]         |
| `student_id` | `std::string` | 7 characters | 7 digits                                                    | [ ]         |
| `score`      | double        |              | -1 = score not available, but registered for course already | [ ]         |


### 1.4. `student`

| Field                  | Data Type     | Length       | Description              | Primary Key |
|------------------------|---------------|--------------|--------------------------|-------------|
| `student_id`           | `std::string` | 7 characters | 7 digits, auto-increment | [x]         |
| `student_name`         | `std::string` |              | uppercase                | [ ]         |
| `student_dateofbirth`  | `std::string` |              |                          | [ ]         |
| `student_placeofbirth` | `std::string` |              |                          | [ ]         |


### 1.5. `user`

| Field       | Data Type     | Length       | Description                     | Primary Key |
|-------------|---------------|--------------|---------------------------------|-------------|
| `user_id`   | `std::string` | 7 characters | 7 digits, auto-increment        | [ ]         |
| `password`  | `std::string` |              | uppercase                       | [ ]         |
| `user_type` | `std::string` |              | `admin`, `faculty` or `student` | [ ]         |


## 2. Relationship

![](https://i.imgur.com/XHoCJXi.png)


## 3. Query Commands

Our code will use these command to query the database. We will also write the code to process these command. (and no, we do NOT use SQL :) I just take some idea from the SQL syntax).

### 3.1. Select Data
```
IN <table name> SELECT <field1>, <field2>, ... WHERE (<condition1>) AND (<condition2>) AND ...
```

If you want to select all fields of the table, replace the `<field1>, <field2>` part with a single `*`.
```
IN <table name> SELECT * WHERE (<condition1>) AND (<condition2>) AND ...
```

If you want to select all table, omit the conditions.
```
IN <table name> SELECT <field1>, <field2>, ...
```


### 3.2. Insert Data
```
IN <table name> INSERT (<field1> = value1) AND (<field2> = value2) AND ... 
``` 
To query in the code:
```cpp
std::string query = "IN <table name> INSERT (<field1> = value1) AND (<field2> = value2) AND ... ";
InsertQuery(query);
```

### 3.3. Delete Data
```
IN <table name> REMOVE WHERE (<conditions1>) AND (<condition2>) AND ...
```
To query in the code:
```cpp
std::string query = "IN <table name> REMOVE WHERE (<conditions1>) AND (<condition2>) AND ... ";
DeleteQuery(query);
```

### 3.4. Set (Change) the value of a field in a row
```
IN <table name> SET (<field> = <value>) WHERE (<conditions1>) AND (<condition2>) AND ... 
```
To query in the code:
```cpp
std::string query = "IN <table name> SET (<field> = <value>) WHERE (<conditions1>) AND (<condition2>) AND ... ";
SetQuery(query);
```