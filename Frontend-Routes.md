# User-facing Routes
---
## `/login`
### Log-in Page
This page displays a log in form
 - `GET /login`
 - `POST /login`
---
## `/signup`
### Sign Up Page
Will display a signup form.
 - `GET /signup`
 - `POST /signup`

---
## `/`
### Landing Page
This page will display all the various collections, as well as a navigation bar with login/signup or logout buttons. Each collection has the option to be opened up and viewed to completion. Logged in users will have access to the "Personal Favorites" collection.
 - `GET /`
---
## `/user`
### User Profile Page
Will display user's profile which includes their bio and their collections.
 - `GET /user`
 ---
## `/movie/:id`
### Movie Description Page
Will display the movie entry (description, title, genre, director, and actors), as well as the reviews regarding the movie
 - `GET /movie/:id`
    - Will display the movie entry the user clicks on 
 - `POST /movie/:id/review/:id`
    - Will post comments about a movie
 - PUT `/movie/:id/review/:id`
    - Will edit comments about a movie
 - DELETE `/movie/:id/review/:id`
    - Will delete comment about a movie

## `/search`
### Search Page
Will display the input field as well as the search result.
- `GET /search`

## `/collections`
### Collections page
Will display all the available collections.
- `GET /collection/:id`
- `GET /collections`





