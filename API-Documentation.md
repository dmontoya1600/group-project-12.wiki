# API Routes
This web app uses the following API routes to dynamically update the page to create a 
uninterrupted page flow feel with interactive user interface for specific features.
***

### Movie Review Comments
- A logged in user can post, edit, or delete a comment on a movie entry
  - Routes: 
     - POST /movie/:id/review 
     - PUT /movie/:id/review
     - DELETE /movie/:id/review
---
### Movie Review Likes
- A logged in user can like or unlike a movie
  - Routes: 
    - POST /movie/:id/review 
    - DELETE /movie/:id/review
---
### Movie Review Average Rating
- A logged in user can leave a rating on a movie and the movie entry will display the average movie rating
  - Routes: 
    - POST /movie/:id/review 
    - PUT /movie/:id/review
---

