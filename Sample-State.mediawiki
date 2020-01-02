{
  entities: {
    comments: {
      1: {
        id: 1,
        body: "Terrific item",
        review: 1,
        authorId: 11, 
        productId: 1,
      },
      2: {
        id: 2,
        body: "Item came in as expected! wonderful!",
        review: 5,
        authorId: 25,
        productId: 1,
      },
      3: {
        id: 3,
        body: "Very fast shipping! Love the item so much!",
        review: 4,
        authorId: 11,
        productId: 1,
      }
    },
    users: {
      11: {
        id: 11,
        username: "etziess_lover",       
      },
      25: {
        id: 25,
        username: "ya_boi",
      }
    },
    Products: {
      10: {
        id: 25,
        name: "emerald ring",
        price: 549.00,
      },
      11: {
        id: 25,
        name: "macbook eagle decal",
        price: 19.99,
      },
      12: {
        id: 25,
        name: "feather key chain",
        price: 2.99,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
