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
| `learner_id`  | integer 	| foreign key           	|
| `creator_id`  | integer 	| not null, foreign key         |
| `tag_id`      | integer 	| not null, foreign key         |
| `created_at`  | datetime 	| not null                  	|
| `updated_at`  | datetime 	| not null                  	|
* index on `name, unique: true` 
* decks can have creators/learners. both ids reference users 
* tag_id references tags table

# `cards` 


| column name | data    	| details               	|
|-------------	|---------	|-----------------------	|
| `id`          | integer 	| not null, primary key 	|
| `question`    | string  	| not null, indexed             |
| `answer`     	| string  	| not null, indexed             |
| `know_level`  | integer  	| not null, range[1-5]          |
| `flipped`     | boolean  	| not null, default:false       |
| `deck_id`    | integer 	| not null, foreign key, indexed, unique|
| `created_at`  | datetime 	| not null                  	|
| `updated_at`  | datetime 	| not null                  	|
* deck_id references `decks` 
* index on `question`
* index on `answer`

# `categories` 


| column name | data    	| details               	|
|-------------	|---------	|-----------------------	|
| `id`          | integer 	| not null, primary key 	|
| `name`        | string  	| not null, indexed, unique     |
| `created_at`      	| datetime 	| not null                  	|
| `updated_at`     	| datetime 	| not null                  	|

