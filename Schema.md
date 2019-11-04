# `users`


| `column name`           | data     	| details                   	|
|-----------------	|----------	|---------------------------	|
| `id `             	| integer  	| not null, primary key     	|
| `username`        	| string   	| not null, indexed, unique 	|
| `email`           	| string   	| not null, indexed, unique 	|
| `password_digest` 	| string   	| not null                  	|
| `session_token`   	| string   	| not null, indexed, unique 	|
| `created_at`      	| datetime 	| not null                  	|
| `updated_at`     	| datetime 	| not null                  	|
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

# `decks` 

| column name |  data   	| details               	|
|-------------	|---------	|-----------------------	|
| `id`          | integer 	| not null, primary key 	|
| `name`        | string  	| not null, indexed, unique     |
| `creator_id`  | integer 	| not null, foreign key         |
| `created_at`  | datetime 	| not null                  	|
| `updated_at`  | datetime 	| not null                  	|
* index on `name, unique: true` 
* decks can have creator_id reference users 
* joins table for learners and decks
* joins table for categories and decks

# `cards` 


| column name | data    	| details               	|
|-------------	|---------	|-----------------------	|
| `id`          | integer 	| not null, primary key 	|
| `question`    | string  	| not null, indexed             |
| `answer`     	| string  	| not null, indexed             |
| `deck_id`     | integer 	| not null, foreign key, indexed, unique|
| `created_at`  | datetime 	| not null                  	|
| `updated_at`  | datetime 	| not null                  	|
* deck_id references `decks` 
* index on `question`
* index on `answer`
* know_level joins table 

# `categories` 


| column name | data    	| details               	|
|-------------	|---------	|-----------------------	|
| `id`          | integer 	| not null, primary key 	|
| `name`        | string  	| not null, indexed, unique     |
| `created_at`      	| datetime 	| not null                  	|
| `updated_at`     	| datetime 	| not null                  	|

