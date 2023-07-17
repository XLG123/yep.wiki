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
        zip_code: "11120",
        price_range: "$$",
        phone_number: "1-###-###-####",
        category: "Japanese",
        review_rating: 3,
      }
    },
    reviews: {
      1: {
        id: 1,
        rating: 3,
        body: "delicious",
        user_id: 25,
        business_id: 1,
      },
      2: {
        id: 2,
        rating: 5,
        body: "best pizza",
        user_id: 1,
        business_id: 32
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