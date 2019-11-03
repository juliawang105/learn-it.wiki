```javascript
{
 entities: {

    stacks: {
      1: {
        id: 1,
        name:'The Giver',
        learnerId: 11,
        creatorId: 3
        cardDeck: [1,2,3,4,5,6,7,8,9,10],
        categories: [],
      },  

     20: {
        id: 20,
        name:'A Long Walk to Water',
        learnerId: 5,
        creatorId: 4
        cardDeck: [101,102,103,104,105,106,107],
        categories: [],
      },  
    },

    users: {
      11: {
        id: 11,
        username: "chris_says_he_is_cool",
        createdStackIds: [1,5],        
      },
      5: {
        id: 5,
        username: "hogwarts",
        createdStackIds: [3,20,75],        
      },
    },

    cards: {
      10: {
        question: 'What is Elsewhere?',
        answer: 'Elsewhere is what the Community tells the people where the elderly or the sick go. In fact, it means 
                 they are being killed.',
        stack_id: 1,
        flipped: true,
        know_level: 5,
      },

      11: {
        question: 'Where does A Long Walk to Water take place?',
        answer: 'South Sudan',
        stack_id: 20,
        flipped: false
        know_level: 2,
      },
    }
  },

  ui: {
    loading: true/false
  },

  errors: {
    login: ["Incorrect username/password combination"],
    cardForm: ["Card question/answer cannot be blank"],
  },

  session: { 
    currentUserId: 7 
  }
}
```