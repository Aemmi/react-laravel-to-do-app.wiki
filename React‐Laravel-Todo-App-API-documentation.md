# API Documentation for my react-laravel todo app
**Author:** Emmanuel Ayeh

### Base URL
The base URL for all API endpoints is: https://127.0.0.1/api

### Authentication
To access protected routes, you need to authenticate using a token obtained by logging in or registering.

### Register a New User
Endpoint: /auth/register
Method: POST
Description: Register a new user.
Request Body:
name (string, required): User's name.
email (string, required): User's email.
password (string, required): User's password.

### Example Request:
http

`POST /api/auth/register`
`{`
    `"name": "John Doe",`
    `"email": "john.doe@example.com",`
    `"password": "securepassword"`
`}`

### Response:
status (string): "success" or "error."
message (string): A message describing the result.

### Log In
Endpoint: /auth/login
Method: POST
Description: Log in an existing user.
Request Body:
email (string, required): User's email.
password (string, required): User's password.

### Example Request:
http

`POST /api/auth/login`
`{`
    `"email": "john.doe@example.com",`
    `"password": "securepassword"`
`}`

### Response:
status (string): "success" or "error."
message (string): A message describing the result.
data (object): Contains user information and authentication token.

### Log Out
Endpoint: /todos/logout
Method: POST
Description: Log out the authenticated user.
Authorization Header: Bearer <token>

### Example Request:
http

`POST /api/todos/logout`
`Authorization: Bearer <your-auth-token>`
### Response:
status (string): "success" or "error."
message (string): A message describing the result.

### Todos
Get All Todos
Endpoint: /todos
Method: GET
Description: Retrieve a list of all todos.
Authorization Header: Bearer <token>

### Response:
status (string): "success" or "error."
data (array of objects): Contains todo items.
Get a Specific Todo
Endpoint: /todos/{id}
Method: GET
Description: Retrieve a specific todo by its ID.
Authorization Header: Bearer <token>

### Response:
status (string): "success" or "error."
data (object): Contains the todo item.

### Create a New Todo
Endpoint: /todos
Method: POST
Description: Create a new todo.
Authorization Header: Bearer <token>
### Request Body:
title (string, required): Title of the todo.
description (string): Description of the todo.

### Example Request:
http

`POST /api/todos`
`Authorization: Bearer <your-auth-token>`
`{`
    `"title": "Buy groceries",`
    `"description": "Milk, eggs, bread"`
`}`

### Response:
status (string): "success" or "error."
data (object): Contains the newly created todo item.

Update a Todo
Endpoint: /todos/{id}
Method: PUT
Description: Update a specific todo by its ID.
Authorization Header: Bearer <token>
Request Body:
title (string): New title of the todo.
description (string): New description of the todo.

### Example Request:
http
PUT /api/todos/1
Authorization: Bearer <your-auth-token>
`{`
    `"title": "Buy groceries and cleaning supplies"`
`}`

### Response:
status (string): "success" or "error."
data (object): Contains the updated todo item.

### Delete a Todo
Endpoint: /todos/{id}
Method: DELETE
Description: Delete a specific todo by its ID.
Authorization Header: Bearer <token>

### Response:
status (string): "success" or "error."
Reorder Todos
Endpoint: /todos/reorder
Method: POST
Description: Reorder todos as needed.
Authorization Header: Bearer <token>

### Request Body:
Include the new order of todo items.

### Example Request:
http

POST /api/todos/reorder
Authorization: Bearer <your-auth-token>
`{`
    `"order": [2, 1, 3]`
`}`

### Response:
status (string): "success" or "error."

### Errors
In case of any errors, you will receive an "error" status and a corresponding error message in the response.

Please make sure to include the Authorization header with the bearer token for protected routes.