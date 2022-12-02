```js
{
  entities: {
    users: {
      42: {
        id: 42,
        name: "Sally M.",
        email: "em2627@hotmail.com",
        img_url: "",
        review_ids: [1]
      },
      2: {
        id: 2,
        name: "Franklin P.",
        email: "cyberbob@aol.com",
        img_url: "https://i.makeagif.com/media/7-27-2015/LVRs4-.gif",
        review_ids: [2]
      }
    },
    businesses: {
      109: {
        id: 109,
        name: "Kosher Bagel Hole",
        image_url: "",
        owner_id: 42,
      },
      2: {
        id: 2,
        name: "Kennedy Fried Chicken",
        img_url: "https://media-cdn.tripadvisor.com/media/photo-s/0e/b7/d6/35/the-location.jpg",
        owner_id: nil,
        review_ids: [2]
      },
      22: {
        id: 22,
        name: "John's Discount Tires",
        phone: "555-312-2132",
        owner_id: 3,
        review_ids: [1]
      }
    },
    reviews: {
        1: {
           id: 1, 
           user_id: 2,
           business_id: 22,
           rating: 5,
           body: "I got used tires for a great price."
        },
        2: {
           id: 2, 
           user_id: 42,
           business_id: 2,
           rating: 4,
           body: "Delicious cheese fries are tasty."
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect email/password combination"],
    reviewForm: ["Review body cannot be blank"]
  },
  session: { currentUserId: 33 }
}
```