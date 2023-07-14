
```js

{
  entities: {
    reviews: {
      1: {
        id: 1,
        body: "Bad product",
        authorId: 1,
        productId: 1,
      },
      2: {
        id: 2,
        body: "Great product!",
        authorId: 2,
        productId: 1,
      },
      3: {
        id: 3,
        body: "Smells funny",
        authorId: 1,
        productId: 2,
      }
    },
    users: {
      1: {
        id: 1,
         name: "Jane Doe",
        email: "jane@gmail.com",  
      },
      2: {
        id: 2,
        name: "John Doe",
        email: "john@gmail.com",
      }
    },
  },
  products: {
   },
  cart: {
   },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body cannot be blank"],
  },
  session: { currentUserId: 1 }
}

```