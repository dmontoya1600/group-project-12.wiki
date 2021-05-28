# User-facing Routes
---
### Log-in Page
- /login
  - Get /login
    - Will display log-in page for users
---
### Sign Up Page
- /signup
  - GET /signup
    - Will display a sign up page 
  - POST /signup
    - Will send form for a new user to database
---
### Landing Page
- /
  - GET /
    - Will display lists of movies default sorted by genre 
---
### User Profile Page
- /user
  - GET /user
    - Will display the user's profile
  - POST /user/collections
    - Will display the user's collections (if they have any)
  - DELETE /user/collections
    - Will delete a movie from a collection
---
### Movie Description Page
- /movie/:id
  - GET /movie/:id
    - Will display the movie entry the user clicks on 
  - POST /movie/:id/review
    - Will post comments about a movie
  - PUT /movie/:id/review
    - Will edit comments about a movie
  - DELETE /movie/:id/review
    - Will delete comment about a movie





