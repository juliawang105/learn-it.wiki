```javascript
{
 entities: {

      decks: {
        1: {
          id: 1,
          name:'The Giver',
          creatorId: 3
        },  

       20: {
          id: 20,
          name:'A Long Walk to Water',
          creatorId: 4
        },  
      },

      users: {
        11: {
          id: 11,
          username: "chris_says_he_is_cool",        
        },

        5: {
          id: 5,
          username: "hogwarts",       
        },
      },

      cards: {
        10: {
          id: 10,
          question: 'What is Elsewhere?',
          answer: 'Elsewhere is what the Community tells the people where the elderly or the sick go. In fact, it 
                   means they are being killed.',
          flipped: true,
        },

        11: {
          id: 11,
          question: 'Where does A Long Walk to Water take place?',
          answer: 'South Sudan',
          flipped: false
        },
      },
    
     know_levels: {
        1: {
           id: 1,
           level: 1
        },
        2: {
           id: 2,
           level: 2
        },
      },
    
     categories: {
         1: {
          id: 1,
          name: Literature
         },

         2: {
          id: 2,
          name: Biology
         },
      },
    
     decksAndLearners: {
         1: {
          id: 1,
          deckId: 4,
          learnerId: 5
        },

         10: {
          id: 10,
          deckId: 10,
          learnerId: 5
        },

         21: {
          id: 21,
          deckId: 4,
          learnerId: 19
        },
     },

     cardKnowLevels: {
       1: {
          id: 1,
          cardId: 4,
          knowId: 3,
          learnerId: 5
        },

       20: {
          id: 20,
          cardId: 17,
          knowId: 4,
          learnerId: 20
        },
     },

     decksAndCategories: {
        11: {
          id: 11,
          deckId: 4,
          categoryId: 9,
        },
     },
  }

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