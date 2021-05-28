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
Will display the movie entry (description, 
 - GET `/movie/:id`
    - Will display the movie entry the user clicks on 
 - POST `/movie/:id/review/:id`
    - Will post comments about a movie
 - PUT `/movie/:id/review/:id`
    - Will edit comments about a movie
 - DELETE `/movie/:id/review/:id`
    - Will delete comment about a movie





