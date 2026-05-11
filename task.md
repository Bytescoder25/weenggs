Interview Test: Node.js Developer
Instructions:
● Duration: 4 hours
● Scoring: Each task will be scored based on correctness, efficiency, and code quality.
Important: Read the Entire Document First:
Before beginning the test, carefully read through the entire document. If you have any
questions or need clarification on any task, please ask before starting the test.
Nest.js API Development
● Objective: Create a robust Nest.js API with CRUD operations for a "Tasks" entity.
● Set up a new Nest.js project.
● Create a Task module with fields: id, title, description, status, and completed_at.
● Implement a Nest.js service for the Task entity.
● Create controllers with routes for:
○ GET /tasks: Get all tasks with pagination support.
○ GET /tasks/:id: Get a specific task by ID.
○ POST /tasks: Create a new task with request data validation.
○ PATCH /tasks/:id: Update a task with request data validation.
○ DELETE /tasks/:id: Delete a task. (Soft deleted)
Nest.js Authentication Module
● Objective: Integrate a Nest.js module for user authentication.
● Create a Nest.js module named AuthModule.
● Implement a service for user authentication with dummy data.
● Integrate authentication middleware to protect the /tasks endpoints.
● Create a new endpoint /auth/login for user login.
SQL Database Integration
● Objective: Connect the Nest.js application to a SQL database for persistent storage.
● Choose a SQL database PostgreSQL, MySQL.
● Set up a database and table for the Task entity.
● Update the Nest.js API to use the SQL database for CRUD operations.
● Ensure error handling for database interactions.
TypeScript Usage
● Objective: Ensure that the codebase is fully written in TypeScript.
● Utilize TypeScript features like interfaces, types, and type checking.
API Documentation:
● Objective: Generate API documentation for the developed Nest.js API.
● Use a documentation tool such as Swagger or Nest.js Swagger to generate API
documentation.
● Document the API endpoints, request/response formats, and any additional relevant
information.
Testing:
● Objective: Implement unit tests for the Nest.js application.
● Write unit tests for the CRUD operations, authentication, and request data validation
using a testing library of your choice (e.g., Jest).
● Ensure a good coverage of test cases.
Additional Flexibility Point:
If you find any task challenging to implement in Nest.js but can successfully
implement it in Express.js with TypeScript, you can choose to demonstrate the task in
Express.js.