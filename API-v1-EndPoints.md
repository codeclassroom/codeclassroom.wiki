# Welcome to the codeclassroom wiki!

## All endpoints inherit from the root url **`/api`**.

### Sign Up for Professor
EndPoint : `/signup/professor`

Data : 
```json
"username":"",
"email":"",
"password":"",
"institution":"",
```

### Sign Up for Student
EndPoint : `/signup/student`

Data : 
```json
"username":"",
"email":"",
"password":"",
"institution":"",
"course":"",
"roll_no":""
```
### Login
EndPoint : `/login`

Data : 
```json
"username":"",
"email":"",
"password":"",
```

### Logout
EndPoint : `/logout`

Data : 
```json

```

## Create Classroom
EndPoint : `/classroom/create`

Data : 
```json
"title":"",
"professor":"",
"students":""
```

## View all classrooms
EndPoint : `/classrooms/`

## View details of a particular classroom
EndPoint : `/classroom/<int:class_id>/`

## Create Assignment
EndPoint : `/assignment/create`

Data : 
```json
"title":"",
"deadline":"",
"language":""
```

## View Assignments within a class
EndPoint : `/classroom/<int:class_id>/assignments`

## Create Question
EndPoint : `/question/create`

Data : 
```json
"title":"",
"description":"",
"sample_input":"",
"sample_output":"",
"marks":"",
"draft":,
"assignment":
```

## View Questions within a Assignment
EndPoint : `/assignments/<int:assg_id>/questions/`

## Run Code/Programs
EndPoint : `/coderunner`

Data : 
```json
"code":"",
"description":"",
```
