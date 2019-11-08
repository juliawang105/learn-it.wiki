## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### users
* `GET /api/users` - returns user info
* `POST /api/users` - sign up 

### session
* `POST /api/session` - log in 
* `DELETE /api/session` - log out 

### decks
* `GET /api/decks` - all decks, decks index page 
* `GET /api/decks/:id` - specific deck's show page- displays all the cards in that deck
* `POST /api/decks` - create a deck
* `PATCH /api/decks/:id` - deck edit 
* `DELETE /api/decks/:id` - deck delete 

### cards
* `POST /api/decks/:deck_id/cards` - create a card specific to a deck
* `PATCH /api/cards/:id`  - edit a specific card  
* `DELETE /api/cards/:id` - delete a specific card 

### subjects
* `GET /api/subjects` - all subjects, subjects index page 
* `GET /api/subjects/:id` - specific deck's show page- displays all decks under that subject 

### tags
* `GET /api/tags` - display all tags


