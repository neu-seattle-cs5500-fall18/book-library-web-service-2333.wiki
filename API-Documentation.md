# Book
- id (int, unique)
- name (String)
- author (String)
- publish_year (String)
- rent_info (User, None if not rent)

`GET /books?book_id={book_id}  `

`POST /books`
`{`
  `'title': book_title,`
`}`

`PUT /books?book_id={book_id}`

`DELETE /books?book_id={book_id}  `
`(The owner_id will be obtained from the stored logged in user in backend)`

# User
- id (int, unique)
- username (String)
- books (Set\<Book\>)

# Library

- url: `\books`
  - GET: check all books in the library
  - POST: create a new book into the library

GET /books?owner_id={user_id}

- url: `\books\book_id`
  - GET: check the book's information
  - PUT: modify the book's information
  - DELETE: delete the book from the library

# Rent and Return

- url: `books\book_id\user_id`
  - POST: rent a book
  - DELETE: return a book

# Search

| function | Method | url |
|:--------:|:------:|:---:|
|find all books for an author| GET | `books?author={author}` |
|find all books a user rent| GET | `books?user={user}` |
|find all books containing a search word| GET | `books?word={word}` |