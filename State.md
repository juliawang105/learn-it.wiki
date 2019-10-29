{

entities: {

    stacks: {
      1: {
        id: 1,
        name:'Harry Potter Spells',
        learnerId: 11,
        creatorId: 3
      },  
     20: {
        id: 20,
        name:'Harry Potter Houses',
        learnerId: 5,
        creatorId: 4
      },  
    },
    users: {
      11: {
        id: 11,
        username: "upto_nogood",
        createdStackIds: [1,5],        
      },
      5: {
        id: 5,
        username: "hogwarts_admin",
        createdStackIds: [3,20,75],        
      },
      
    },
    cards: {
      10: {
        question: 'What are the names of the 3 Unforgivable Curses?',
        answer: 'Avada Kedavra, Imperius, and Cruciatus',
        stack_id: 1,
      },
      11: {
        question: 'What are the names of the four Harry Potter Houses?',
        answer: 'Gryffindor, Hufflepuff, Ravenclaw, and Slytherin',
        stack_id: 20,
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