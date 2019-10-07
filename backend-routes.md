# Backend Routes

## HTML

* GET / StaticPagesController#root

## API Endpoints

### users

* GET /api/users - returns the user information of displayed song and for the User Search feature
* POST /api/users - sign up

### session

* POST /api/session - log in
* DELETE /api/session - log out

### songs

* GET /api/songs -  returns relevant songs (filtered by data/params)
* GET /api/songs/:id - returns song and its comments
* POST /api/songs - creates a song
* PATCH /api/songs/:id - edit a song
* DELETE /api/songs/:id - remove a song

### comments
* POST /api/songs/:id/comments - creates a comment
* DELETE /api/comments/:id - remove a comment
