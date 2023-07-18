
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
      1: {
        id: 1,
        name: "Hill'Science Diet Dry Dog food",
        category: "Dog Food",
        price: 30,
        rating: 4.6,
        details: "Great dog food!",
        flavorOptions: ["Chicken", "Beef", "Lamb"],
        sizeOptions: [15, 25, 40],
        colorOptions: ""
      },
      2: {
        id: 2,
        name: "Iams Cat Food",
        category: "Cat Food",
        price: 27,
        rating: 3.8,
        details: "Great cat food!",
        flavorOptions: ["Chicken", "Tuna"],
        sizeOptions: [10, 20, 30],
        colorOptions: ""
      },
   },
  cart: {
     id: 1,
     userId: 1,
     items: ["Mouse cat toy", "Feather toy", "Cat collar", "Cat litter"],
     totalCost: 35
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