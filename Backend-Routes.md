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
* `GET /api/decks` 
* `GET /api/decks/:id`
* `POST /api/decks` 
* `PATCH /api/decks/:id` 
* `DELETE /api/decks/:id` 

### cards
* `GET /api/decks/:deckId/cards` 
* `GET /api/decks/:deckId/cards/:id` 
* `POST /api/decks/:deckId/cards` 
* `PATCH /api/decks/:deckId/cards/:id`  
* `DELETE /api/decks/:deckId/cards/:id` 

### categories
* `GET /api/categories`

