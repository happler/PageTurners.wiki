# Sample State

```js
{
  entities: {
    books: {
      1: {
        id: 1,
        title: "Dune",
        author: 'Frank Herbert',
        synopsis: "people on a planet really like nutmeg"

      },
      2: {
        id: 2,
        title: "Seveneves",
        author: 'Neal Stephenson',
        synopsis: "the earth is probably gonna be destroyed"

      },
      3: {
        id: 3,
        title: "The City & The City",
        author: 'China Mieville',
        synopsis: "A murder happened, but which city was it in?"

      },

    },
    users: {
      27: {
        id: 27,
        username: "grim_challah",
        img_url: "https://images.101cookbooks.com/black_bread.jpg?w=680&auto=format"
      }
      156: {
        id: 156,
        username: "alkanesToast",
        bookshelves: [3, 5]
        img_url: "https://i3.cpcache.com/product/1376835169/alcohol_is_the_solution_flask.jpg?width=550&height=550&Filters=%5b%7b%22name%22%3a%22background%22%2c%22value%22%3a%22F2F2F2%22%2c%22sequence%22%3a2%7d%5d"
      },
    }
    Bookshelves:{
      3: {
        id: 3,
        owner_id: 156,
        title: 'vacation books',
        reading: [array_of_books]
        read: [array_of_books]
        will_read: [array_of_books]
      }
      5: {
        id: 5,
        owner_id: 156,
        title: 'related to work',
        reading: [array_of_books]
        read: [array_of_books]
        will_read: [array_of_books]
      }
    }
    Reviews:{
      3: {
        id: 3,
        author_id: 156,
        book_id: 3,
        title: "It just wasn't good",
        body: "It was actually quite bad",
        rating: 4
      }
      78: {
        id: 78,
        author_id: 156,
        book_id: 2,
        title: "This book is a great paperweight",
        body: "It is also quite a good read",
        rating: 2
      }
    }
  },
  ui: {
    login_modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    ReviewForm: ["reviews can't be blank"],
  },
  session: {
    currentUser: {
      id: 27,
      username: "grim_challah",
      img_url: "https://images.101cookbooks.com/black_bread.jpg?w=680&auto=format"
    }
  }
}
```
