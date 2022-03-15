```javascript
{
  entities: {
    events: {
      1: {
        id: 1,
        title: "Loud Festival",
        details: "Loud Festival is a three-day event, held at Cesar Chavez Park. This inaugural year, the festival will be headlined by one of the most famous rappers in the game, Rick Ross. This was no small feat for a new, relatively small music festival",
        date: "04/24/2022",
        creatorId: 23,
      },
      2: {
        id: 2,
        title: "Sacramento Grilled Cheese Festival 2022",
        details: "The Sacramento Grilled Cheese Festival is a full weekend of events dedicated to the one food you never out grow.... GRILLED CHEESE! We've paired our grilled cheese with everything from craft beer to bounce houses so we've got something for everyone.",
        date: "05/15/2022",
        creatorId: 9,
      },
      3: {
        id: 3,
        title: "Muddy Princess Sacramento, CA",
        details: "Our event is for Princesses of all sizes, ages and fitness levels. We don’t focus on fastest times or competitions, we focus on fun so be prepared to run, walk, crawl, climb, slide, balance and laugh your way along our course for an amazing “girls dirty day out!”",
        date: "05/14/2022",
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