Skill-7: REST API - CRUD Operations using ResponseEntity
=========================================================

Student   : Y. AdithyaCharan
ID        : 2400080194
Section   : 01
GitHub    : https://github.com/Adithya-charan/FullStack-Skill-7

==================================================
AIM
==================================================
To implement a complete REST API with full CRUD
operations for a university course management system
using Spring Boot with proper HTTP status codes.

==================================================
WHAT IS THIS PROJECT?
==================================================
This project is a Spring Boot REST API that manages
university courses with these fields:
  - courseId
  - title
  - duration (in weeks)
  - fee

It has 3 layers:
  1. Course.java          --> Data model (POJO)
  2. CourseService.java   --> Business logic
  3. CourseController.java --> REST endpoints

5 courses are pre-loaded in memory using HashMap.
No database needed. Data resets when app restarts.

==================================================
KEY ANNOTATIONS
==================================================
@RestController   --> Marks class as REST controller
@RequestMapping   --> Base URL for all endpoints
@GetMapping       --> Handles GET requests
@PostMapping      --> Handles POST requests
@PutMapping       --> Handles PUT (update) requests
@DeleteMapping    --> Handles DELETE requests
@PathVariable     --> Reads value from URL path
@RequestBody      --> Reads JSON from request body
ResponseEntity    --> Returns data with HTTP status code

==================================================
PROJECT STRUCTURE
==================================================

FullStack-Skill-7
|
+-- src
|   |
|   +-- main
|       |
|       +-- java
|       |   |
|       |   +-- com.fsad.restcrud
|       |       |
|       |       +-- Course.java
|       |       |     (POJO: courseId, title, duration, fee)
|       |       |
|       |       +-- CourseService.java
|       |       |     (CRUD logic using HashMap)
|       |       |
|       |       +-- CourseController.java
|       |       |     (REST endpoints with ResponseEntity)
|       |       |
|       |       +-- CourseRestApiApplication.java
|       |             (Spring Boot main class)
|       |
|       +-- resources
|           |
|           +-- application.properties
|                 (server port = 8080)
|
+-- pom.xml       (Maven + Spring Boot Web dependency)
+-- README.md     (Project documentation)

==================================================
TECH STACK
==================================================

  Java           : 17
  Spring Boot    : 3.2.0
  Spring MVC     : 6.x
  Storage        : In-Memory HashMap
  Build Tool     : Maven 3.x
  Test Tool      : Postman

==================================================
ALL ENDPOINTS
==================================================

  GET    /courses                --> Get all courses
  GET    /courses/{id}           --> Get course by ID
  POST   /courses                --> Add new course
  PUT    /courses/{id}           --> Update course
  DELETE /courses/{id}           --> Delete course
  GET    /courses/search/{title} --> Search by title

HTTP Status Codes Used:
  200 OK          --> Success (GET, PUT, DELETE)
  201 CREATED     --> New course added (POST)
  400 BAD REQUEST --> Validation failed (empty title)
  404 NOT FOUND   --> Course ID does not exist

==================================================
EXPECTED POSTMAN OUTPUT
==================================================

--- POST /courses (Add Course - Success) ---
Request Body:
  {
    "courseId": 6,
    "title": "Machine Learning",
    "duration": 14,
    "fee": 22000.0
  }
Response 201:
  "Course added: Machine Learning"

--- POST /courses (Missing Title - Error) ---
Request Body:
  {
    "courseId": 7,
    "title": "",
    "duration": 8,
    "fee": 5000.0
  }
Response 400:
  "Title is required"

--- GET /courses (All Courses) ---
Response 200:
  [
    {"courseId":1, "title":"Java Full Stack",  "duration":12, "fee":15000.0},
    {"courseId":2, "title":"Spring Boot REST", "duration":8,  "fee":12000.0},
    {"courseId":3, "title":"React Frontend",   "duration":6,  "fee":9000.0 },
    {"courseId":4, "title":"Cloud Computing",  "duration":10, "fee":18000.0},
    {"courseId":5, "title":"Data Structures",  "duration":4,  "fee":6000.0 }
  ]

--- GET /courses/3 (Valid ID) ---
Response 200:
  {"courseId":3, "title":"React Frontend", "duration":6, "fee":9000.0}

--- GET /courses/99 (Invalid ID) ---
Response 404:
  "Course not found with id: 99"

--- PUT /courses/2 (Update Course) ---
Request Body:
  {
    "title": "Advanced Spring Boot",
    "duration": 10,
    "fee": 14000.0
  }
Response 200:
  "Course updated: Advanced Spring Boot"

--- DELETE /courses/5 (Delete Course) ---
Response 200:
  "Course deleted with id: 5"

--- DELETE /courses/99 (Invalid Delete) ---
Response 404:
  "Course not found with id: 99"

--- GET /courses/search/Spring (Search) ---
Response 200:
  [{"courseId":2, "title":"Advanced Spring Boot", "duration":10, "fee":14000.0}]

==================================================
HOW TO RUN
==================================================

Step 1 --> Open Eclipse
Step 2 --> File -> Import -> Maven -> Existing Maven Projects
Step 3 --> Browse to FullStack-Skill-7 folder -> Finish
Step 4 --> Right click project -> Run As -> Maven build...
Step 5 --> Enter goal: spring-boot:run -> Click Run
Step 6 --> App starts at http://localhost:8080
Step 7 --> Open Postman and test all endpoints

==================================================
TASKS COMPLETED
==================================================

Task 1  --> Course POJO (courseId, title, duration, fee)
Task 2  --> CourseService with HashMap CRUD operations
Task 3  --> CourseController with 6 REST endpoints
Task 4  --> ResponseEntity with 200, 201, 404, 400 codes
Task 5  --> Search endpoint /courses/search/{title}
Task 6  --> All 9 test cases verified in Postman
Task 7  --> Project pushed to GitHub

==================================================
GIT COMMANDS
==================================================

cd C:\Users\HP\Downloads\FullStack-Skill-7\FullStack-Skill-7

git init
git add .
git commit -m "Skill7: REST CRUD with ResponseEntity - CourseAPI"
git remote add origin https://Adithya-charan@github.com/Adithya-charan/FullStack-Skill-7.git
git branch -M main
git push -u origin main --force

Note: Enter Personal Access Token when asked for password

==================================================
