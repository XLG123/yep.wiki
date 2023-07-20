```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "User One",
        email: "user1@gmail.com",
      },
      2: {
        id: 2,
        username: "User Two",
        email: "user2@yahoo.com",
      }, 
      3: {
        id: 3,
        username: "User Three",
        email: "user3@edu.com",
      }
    },
    businesses: {
      1: {
        id: 1,
        name: "My_Food",
        city: "Queens",
        state: "New York",
        zipCode: "11120",
        priceRange: "$$",
        phoneNumber: "1-###-###-####",
        category: "Japanese",
        reviewRating: 3,
      }
    },
    reviews: {
      1: {
        id: 1,
        rating: 3,
        body: "delicious",
        userId: 25,
        businessId: 1,
      },
      2: {
        id: 2,
        rating: 5,
        body: "best pizza",
        userId: 1,
        businessId: 32
      }
    }
  },

  session: { currentUserId: 25 },

  ui: {
    loading: true/false,
    modal: true/false
  },

  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body cannot be blank"],
  }
}
```