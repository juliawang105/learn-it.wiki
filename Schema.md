# `users`


| `column name`           | data     	| details                   	|
|-----------------	|----------	|---------------------------	|
| `id `             	| integer  	| not null, primary key     	|
| `email`           	| string   	| not null, indexed, unique 	|
| `first_name`          | string   	| 	                        |
| `last_name`           | string   	|                        	|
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
| `subject_id`  | integer 	| not null, foreign key         |
| `created_at`  | datetime 	| not null                  	|
| `updated_at`  | datetime 	| not null                  	|
* index on `name, unique: true` 
* decks can have creator_id reference users 
* subject_id references subjects 

# `cards` 


| column name   | data    	| details               	|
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

# `know_levels` 
| column name   | data    	| details               	|
|-------------	|---------	|-----------------------	|
| `id`          | integer 	| not null, primary key 	|
| `level`       | integer 	| not null	                |
| `created_at`  | datetime 	| not null                  	|
| `updated_at`  | datetime 	| not null                  	|

# `subjects` 

| column name | data    	| details               	|
|-------------	|---------	|-----------------------	|
| `id`          | integer 	| not null, primary key 	|
| `name`        | string  	| not null, indexed, unique     |
| `created_at`  | datetime 	| not null                  	|
| `updated_at`  | datetime 	| not null                  	|

# `tags` 

| column name | data    	| details               	|
|-------------	|---------	|-----------------------	|
| `id`          | integer 	| not null, primary key 	|
| `name`        | string  	| not null, indexed, unique     |
| `created_at`  | datetime 	| not null                  	|
| `updated_at`  | datetime 	| not null                  	|

# `saves`

| column name | data    	| details               	|
|-------------	|---------	|-----------------------	|
| `id`          | integer 	| not null, primary key 	|
| `deck_id`     | integer  	| not null                      |
| `learner_id`  | integer	| not null                      |
| `created_at`  | datetime 	| not null                  	|
| `updated_at`  | datetime 	| not null                  	|

* joins table 
* deck_id references decks 
* learner_id references users

# `levels`
| column name | data    	| details               	|
|-------------	|---------	|-----------------------	|
| `id`          | integer 	| not null, primary key 	|
| `card_id`     | integer  	| not null                      |
| `level_id`     | integer	| not null                      |
| `learner_id`  | integer	| not null                      |
| `created_at`  | datetime 	| not null                  	|
| `updated_at`  | datetime 	| not null                  	|

* joins table
* card_id references cards
* level_id references know_levels
* learner_id references users 

# `label_groups` 

| column name | data    	| details               	|
|-------------	|---------	|-----------------------	|
| `id`          | integer 	| not null, primary key 	|
| `deck_id`     | integer  	| not null                      |
| `tag_id`      | integer	| not null                      |
| `created_at`  | datetime 	| not null                  	|
| `updated_at`  | datetime 	| not null                  	|

* joins table 
* tag_id references tags 
* deck_id references decks 


