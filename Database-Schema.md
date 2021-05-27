## Users
| Column Name   | Data Type |    Details          |
|---------------|-----------|---------------------|
|       id      | Integer   | PK, Not Null        |
|      email    | String    | Not Null, Unique    |
|   username    | String    | Not Null, Unique    |
|   movie_id    | Integer   | FK                  |
| collection_id | Integer   | FK                  |
| review_id     | Integer   | FK                  |
- movie_id references movies table
- collection_id references collections table
- review_id references reviews table

***

## Reviews
| column name 	| data type 	| details      	|
|-------------	|-----------	|--------------	|
| id          	| serial    	| PK, NOT NULL 	|
| rating      	| integer   	|              	|
| comment     	| array     	| NOT NULL     	|
| userId      	| serial    	| FK, NOT NULL 	|
- userId references Users table
***
### Movies
| column name | data type    | details      |
|-------------|--------------|--------------|
| id          | serial       | PK, Not Null |
| title       | string       | Not Null     |
| genre       | string       | Not Null     |
| actors      | array        | Not Null     |
| director    | array        | Not Null     |
| reviews     | array        |              |
| avg_rating  | decimal(1,2) |              |
| description | text         | Not Null     |
| favoritesId | serial       | FK           |
- favoritesId references favorites table
***
### Collections 
| Column Name | Data Type | Details      |
|-------------|-----------|--------------|
| id          | Integer   | PK, Not Null |
| favorited   | Boolean   |              |
| wishlist    | Array     |              |

***
### Favorites
| column name | data type | details      |
|-------------|-----------|--------------|
| id          | serial    | PK, Not Null |
| movie_ids   | array     |              |
| user_id     | serial    | Not Null     |
- user_id references Users table