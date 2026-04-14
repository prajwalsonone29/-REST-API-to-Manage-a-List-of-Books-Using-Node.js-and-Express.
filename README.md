# Book API

A simple Node.js and Express REST API for managing a list of books in memory.

## Endpoints

- `GET /books` - list all books
- `POST /books` - add a new book
- `PUT /books/:id` - update a book by ID
- `DELETE /books/:id` - delete a book by ID

## Installation

```bash
cd /Users/prajwalsonone/Desktop/New/Day3
npm install
```

## Run

```bash
npm start
```

The server listens on `http://localhost:3000` by default.

## Example Requests

### GET all books

```bash
curl http://localhost:3000/books
```

### POST a new book

```bash
curl -X POST http://localhost:3000/books \
  -H "Content-Type: application/json" \
  -d '{"title": "New Book", "author": "Some Author"}'
```

### PUT update a book

```bash
curl -X PUT http://localhost:3000/books/1 \
  -H "Content-Type: application/json" \
  -d '{"title": "Updated Title", "author": "Updated Author"}'
```

### DELETE a book

```bash
curl -X DELETE http://localhost:3000/books/1
```
