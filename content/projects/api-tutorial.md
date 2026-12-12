---
title: "Library API Tutorial"
date: 2026-12-01
description: "How to use the Laravel REST API: endpoints, authentication, and examples"
draft: false
---

This API manages a library catalog with Laravel and MySQL. It has **11 resource endpoints** under `/api`
(plus `POST /api/login` and `POST /api/logout`). Reading is public. Changing the catalog and recording
loans needs a Bearer token. The API started as a PHP API in Project 1 and now runs in Docker
(see the [deployment guide](/projects/docker-deployment/)).

## Changes from Project 1

| Project 1 (PHP) | Project 2 (Laravel) |
|---|---|
| `http://localhost:8080/...` | `http://localhost:8000/api/...` |
| Fixed token `secure_library_token` | A new token from `POST /api/login` (Sanctum), valid for one hour |
| Login with `username` and `password` | Login with `email` and `password` (`librarian@library.test`) |
| Only `POST` and `PUT /books` were protected | Also `PATCH`, `DELETE`, checkout, return, and loans |
| `GET /lookup` without `isbn` returned `400` | Returns `422` (Laravel validation) |
| `available` could be set by the client | `available` is calculated from `quantity` |
| Plain PHP and SQL | Routes, controllers, and Eloquent models |
| (not in Project 1) | New: `GET /loans` and `POST /books/{id}/return` |

## Endpoints

| # | Method | Endpoint | Auth |
|---|---|---|---|
| 1 | GET | `/api/books` | none |
| 2 | GET | `/api/books/{id}` | none |
| 3 | POST | `/api/books` | Bearer token |
| 4 | PUT | `/api/books/{id}` | Bearer token |
| 5 | PATCH | `/api/books/{id}` | Bearer token |
| 6 | DELETE | `/api/books/{id}` | Bearer token |
| 7 | GET | `/api/summary` | none |
| 8 | GET | `/api/lookup?isbn=` | none |
| 9 | POST | `/api/checkout/{id}` | Bearer token |
| 10 | GET | `/api/loans` | Bearer token |
| 11 | POST | `/api/books/{id}/return` | Bearer token |

## Database

- Table `books`: id, title, author, isbn (unique), available, quantity, created_at, updated_at.
- Table `loans`: id, book_id, user_id, borrower_name, checked_out_at, returned_at, created_at, updated_at.
- Table `users`: the librarian account used for login.

The tables are created by migrations and filled by seeders (3 books and 1 user).
Errors are always JSON: `401` for a missing or invalid token, `404` for an unknown id, `422` for invalid input.

## Authentication

Demo account: `librarian@library.test` / `password123`.

### POST /api/login

```bash
curl -X POST http://localhost:8000/api/login \
  -H "Content-Type: application/json" \
  -d '{"email":"librarian@library.test","password":"password123"}'
```

```json
{"message":"Login successful","token":"1|abc123...","token_type":"Bearer","expires_in":3600,"user":"Librarian"}
```

A wrong password returns `401`: `{"message":"Invalid email or password"}`.
A missing field returns `422` with an `errors` object.

Save the token and send it in the `Authorization` header of every protected request:

```bash
TOKEN=$(curl -s -X POST http://localhost:8000/api/login \
  -H "Content-Type: application/json" \
  -d '{"email":"librarian@library.test","password":"password123"}' \
  | sed -E 's/.*"token":"([^"]+)".*/\1/')
```

A missing or invalid token on a protected endpoint returns `401`:

```json
{"message":"Unauthenticated."}
```

### POST /api/logout (protected)

```bash
curl -X POST http://localhost:8000/api/logout -H "Authorization: Bearer $TOKEN"
```

```json
{"message":"Logged out"}
```

The token is deleted, so the next request with it returns `401`.

## 1. GET /api/books

```bash
curl http://localhost:8000/api/books
```

```json
{"success":true,"message":"Books retrieved successfully","total":3,"data":[
  {"id":1,"title":"The Hobbit","author":"J.R.R. Tolkien","isbn":"9780547928227","available":true,"quantity":5,"created_at":"2026-12-01T10:00:00.000000Z","updated_at":"2026-12-01T10:00:00.000000Z"}
]}
```

(`data` lists all books; one is shown here.)

## 2. GET /api/books/{id}

```bash
curl http://localhost:8000/api/books/1
```

```json
{"success":true,"message":"Book retrieved successfully","data":{"id":1,"title":"The Hobbit","author":"J.R.R. Tolkien","isbn":"9780547928227","available":true,"quantity":5,"created_at":"2026-12-01T10:00:00.000000Z","updated_at":"2026-12-01T10:00:00.000000Z"}}
```

An unknown id returns `404`.

## 3. POST /api/books (protected)

```bash
curl -X POST http://localhost:8000/api/books \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"title":"Dune","author":"Frank Herbert","isbn":"9780441172719","quantity":2}'
```

Status `201`:

```json
{"success":true,"message":"Book created successfully","data":{"title":"Dune","author":"Frank Herbert","isbn":"9780441172719","quantity":2,"available":true,"updated_at":"2026-12-01T10:05:00.000000Z","created_at":"2026-12-01T10:05:00.000000Z","id":4}}
```

Invalid input (for example a missing `title`) returns `422`:

```json
{"message":"The title field is required.","errors":{"title":["The title field is required."]}}
```

## 4. PUT /api/books/{id} (protected)

`PUT` replaces the whole book, so `title`, `author`, and `quantity` are required. A missing `isbn` becomes `null`.

```bash
curl -X PUT http://localhost:8000/api/books/4 \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"title":"Dune (Revised)","author":"Frank Herbert","isbn":"9780441172719","quantity":3}'
```

```json
{"success":true,"message":"Book fully replaced","data":{"id":4,"title":"Dune (Revised)","author":"Frank Herbert","isbn":"9780441172719","available":true,"quantity":3,"created_at":"2026-12-01T10:05:00.000000Z","updated_at":"2026-12-01T10:06:00.000000Z"}}
```

## 5. PATCH /api/books/{id} (protected)

`PATCH` changes only the fields you send. An empty body returns `422`.

```bash
curl -X PATCH http://localhost:8000/api/books/4 \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"quantity":10}'
```

```json
{"success":true,"message":"Book updated successfully","data":{"id":4,"title":"Dune (Revised)","author":"Frank Herbert","isbn":"9780441172719","available":true,"quantity":10,"created_at":"2026-12-01T10:05:00.000000Z","updated_at":"2026-12-01T10:07:00.000000Z"}}
```

## 6. DELETE /api/books/{id} (protected)

```bash
curl -X DELETE http://localhost:8000/api/books/4 -H "Authorization: Bearer $TOKEN"
```

```json
{"success":true,"message":"Book deleted successfully"}
```

The loans of that book are deleted with it. Without a valid token the server returns `401` and nothing is deleted.

## 7. GET /api/summary

```bash
curl http://localhost:8000/api/summary
```

```json
{"total_books":3,"total_inventory":12,"active_loans":0}
```

## 8. GET /api/lookup?isbn=

```bash
curl "http://localhost:8000/api/lookup?isbn=9780547928227"
```

```json
{"success":true,"data":{"id":1,"title":"The Hobbit","author":"J.R.R. Tolkien","isbn":"9780547928227","available":true,"quantity":5,"created_at":"2026-12-01T10:00:00.000000Z","updated_at":"2026-12-01T10:00:00.000000Z"}}
```

An unknown ISBN returns `404`: `{"message":"Book not found"}`. A missing `isbn` returns `422`.

## 9. POST /api/checkout/{id} (protected)

Lowers the quantity by one and records a loan. `borrower_name` is optional.

```bash
curl -X POST http://localhost:8000/api/checkout/1 \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"borrower_name":"Test Reader"}'
```

Status `201`:

```json
{"success":true,"message":"Checkout complete.","data":{"id":1,"book_id":1,"user_id":1,"borrower_name":"Test Reader","checked_out_at":"2026-12-01T10:10:00.000000Z","returned_at":null,"book":{"id":1,"title":"The Hobbit","quantity":4}}}
```

(The nested `book` shows all its fields; shortened here.) When no copy is left the server returns `400`:

```json
{"message":"Book out of stock"}
```

## 10. GET /api/loans (protected)

Add `?active=1` to list only the books that are still out.

```bash
curl http://localhost:8000/api/loans -H "Authorization: Bearer $TOKEN"
```

```json
{"success":true,"message":"Loans retrieved successfully","total":1,"data":[{"id":1,"book_id":1,"user_id":1,"borrower_name":"Test Reader","checked_out_at":"2026-12-01T10:10:00.000000Z","returned_at":null,"book":{"id":1,"title":"The Hobbit","quantity":4}}]}
```

## 11. POST /api/books/{id}/return (protected)

Closes the oldest open loan of the book and raises its quantity by one.

```bash
curl -X POST http://localhost:8000/api/books/1/return -H "Authorization: Bearer $TOKEN"
```

```json
{"success":true,"message":"Book returned.","data":{"id":1,"book_id":1,"user_id":1,"borrower_name":"Test Reader","checked_out_at":"2026-12-01T10:10:00.000000Z","returned_at":"2026-12-01T10:20:00.000000Z","book":{"id":1,"title":"The Hobbit","quantity":5}}}
```

If the book has no open loan the server returns `400`: `{"message":"No active loan for this book"}`.

## Testing

- `code/test_curl.sh`: command line tests for all endpoints. Every protected endpoint is tested with a valid, a missing, and an invalid token.
- `http://localhost:8000/test_client.html`: browser test client that runs the same checks.
