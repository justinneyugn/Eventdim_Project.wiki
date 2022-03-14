```javascript
{
  entities: {
    events: {
      1: {
        id: 1,
        event: "Loud Festival",
        creatorId: 23,
      },
      2: {
        id: 2,
        event: "Sacramento Grilled Cheese Festival 2022",
        creatorId: 9,
      },
      3: {
        id: 3,
        event: "Muddy Princess Sacramento, CA",
        creatorId: 11,
      }
    },
    users: {
      9: {
        id: 9,
        email: "unclekelbo@gmail.com",       
      },
      23: {
        id: 23,
        email: "isshakira@yahoo.com",
      }
    },
    likes: {
        1: {
           id: 1, 
           userId: 9,
           eventId: 1
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect email/password combination"],
    eventForm: ["Event cannot be blank"],
  },
  session: { currentUserId: 23 }
}
```