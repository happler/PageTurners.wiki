# Routes

## Frontend Routes
* #/
* #/login
* #/signup
* #/user/:id
* #/shelf/:id
* #/shelf/:id/status/:(reading, read, want_to_read )
* #/books
* #/books/:id

## Backend Routes
### Session
* POST /api/session
* DELETE /api/session

### User
* POST /api/user
* GET /api/user/:id

### Book
* GET /api/books/
* GET /api/book/:id
* POST /api/book/
* DELETE /api/book/:id
* PATCH /api/book/:id
* PUT /api/book/:id

### Bookshelf
* GET /api/bookshelf/
* GET /api/bookshelf/:id
* POST /api/bookshelf/
* DELETE /api/bookshelf/:id
* PATCH /api/bookshelf/:id
* PUT /api/bookshelf/:id

### Reviews

* POST /api/Review/
* DELETE /api/Review/:id
* PATCH /api/Review/:id
* PUT /api/Review/:id

