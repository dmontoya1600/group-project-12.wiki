### Users
| Column Name   | Data Type |    Details          |
|---------------|-----------|---------------------|
|       id      | Integer   | PK, Not Null        |
|      email    | String    | Not Null, Unique    |
|   username    | String    | Not Null, Unique    |
|   movie_id    | Integer   | FK                  |
| collection_id | Integer   | FK                  |
| review_id     | Integer   | FK                  |

# Reviews 
- id
- rating
- movieId
- userId

# Movies
- id
- title
- genre
- actors (array)(starring actors)
- director
- AverageRating
- Description 
- collectionId

# Collections
- id
- favoritesId

# Favorites
- id
- movieId
- userId