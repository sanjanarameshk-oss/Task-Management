Task Management API

Project Overview

The Task Management API is a RESTful backend application developed using Node.js, Express.js, and MongoDB. It allows users to create, view, update, and delete tasks.

Technologies Used

- Node.js
- Express.js
- MongoDB
- Mongoose
- JavaScript
- Postman

Features

- Create new tasks
- Retrieve all tasks
- Update existing tasks
- Delete tasks
- MongoDB database connectivity
- REST API implementation

Project Structure

Task-Management-API/
│
├── config/
│   └── db.js
├── controllers/
├── middleware/
├── models/
├── routes/
│   └── taskRoutes.js
├── .env
├── .gitignore
├── package.json
└── server.js

Installation

1. Clone the repository:

git clone YOUR_GITHUB_REPOSITORY_URL

2. Open the project folder:

cd Task-Management-API

3. Install dependencies:

npm install

4. Configure the ".env" file:

PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/taskmanagement

5. Start the server:

npm run dev

API Endpoints

Method| Endpoint| Description
GET| /| Check API status
GET| /api/tasks| Get all tasks
POST| /api/tasks| Create a task
PUT| /api/tasks/:id| Update a task
DELETE| /api/tasks/:id| Delete a task

Local URLs

- Home: http://localhost:5000/
- Tasks: http://localhost:5000/api/tasks

API Testing

The API can be tested using Postman by sending GET, POST, PUT, and DELETE requests.

Author

Developed as a Task Management API project using Node.js, Express.js, and MongoDB.
