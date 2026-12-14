
# Book Management REST API

## About
A simple REST API built using Node.js and Express.js
to manage books through CRUD operations.

## Technologies Used
- Node.js
- Express.js
- JavaScript
- Postman

## Features
- GET: Retrieve all books
- POST: Add a new book
- PUT: Update a book
- DELETE: Delete a book

## Installation

1. Clone the repository.
2. Install dependencies:

   npm install

3. Start the server:

   npm run dev

4. Open:

   http://localhost:3000/books

## API Endpoints

| Method | Endpoint | Description |
| GET | /books | Get all books |
| POST | /books | Add a book |
| PUT | /books/:id | Update a book |
| DELETE | /books/:id | Delete a book |

## Storage
Books are stored in an in-memory JavaScript array.
No database is required.
