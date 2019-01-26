# Sample State

```js
{
  entities: {
    groups: {
      4: {
        id: 4,
        title: "Meditating Maniacs",
        description: "A group for fast-paced New Yorkers committed to inner peace."
        city: "New York City"
        organizerId: 1,
        memberIds: [1, 5, 61, 135],
        eventIds: [22, 31, 37],
        interestIds: [1, 6, 33, 58],
      },
    },
    users: {
      1: {
        id: 1,
        username: "sjohnson",
        email: "sjohnson@gmail.com",
        bio: "Just a city girl, born and raised ... in the city",
      },
      5: {
        id: 5,
        username: "clinteastwood",
        email: "clinteastwood@clinteastwood.com",
        bio: "I'm Clint Eastwood. How about that?" 
      },
      61: {
        id: 61,
        username: "Jessica",
        email: "jessica@gmail.com",
        bio: "I got "jessica@gmail.com"... Amazing, right? I like movies and yoga.",
      },
      135: {
        id: 135,
        username: "groupie-dude",
        email: "dude@yahoo.com",
        bio: "I just love being social! I'll totally join your group!" 
      },
    }
    events: {
      22: {
        id: 22,
        host_id: 1,
        group_id: 4,
        title: "Meditation Mondays" ,
        details: "Our weekly meeting at Sally's"
        address: "Sally Johnson Residence 632 E 14th St. New York, NY"
      },
      31: {
        id: 31,
        host_id: 1,
        group_id: 4,
        title: "Meditation Mondays" ,
        details: "Our weekly meeting at Sally's",
        address: "Sally Johnson Residence 632 E 14th St. New York, NY",
      },
      37: {
        id: 37,
        host_id: 5,
        group_id: 4,
        title: "Drinks at Clint's" ,
        details: "A special group party at my, Clint Eastwood's, house.",
        address: "TBA",
      },
    }
  },
    rsvps: {
      1: {
        user_id: 1,
        event_id: 37,
        rsvp: true
      },
      5: {
        user_id: 5,
        event_id: 22,
        rsvp: false
      },
      61: {
        user_id: 61,
        event_id: 22,
        rsvp: true
      },
      135: {
        user_id: 135,
        event_id: 22,
        rsvp: true
      },
      135: {
        user_id: 135,
        event_id: 31,
        rsvp: true
      },
      135: {
        user_id: 135,
        event_id: 37,
        rsvp: true
      },
    }
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 1 }
}
```