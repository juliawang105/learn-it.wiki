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
* `GET /api/decks` - all decks 
* `GET /api/decks/:id` - deck show 
* `POST /api/decks` - deck create 
* `PATCH /api/decks/:id` - deck edit 
* `DELETE /api/decks/:id` - deck delete 

### cards
* `POST /api/decks/:deck_id/cards` 
* `PATCH /api/cards/:id`  
* `DELETE /api/cards/:id` 

### categories
* `GET /api/categories`

