<img width="818" alt="Screenshot 2023-06-12 at 5 25 39 PM" src="https://github.com/tiadoherty/trello-clone/assets/122951341/feb0ec45-f6c4-419e-b3dc-64b6920ed178">


## Backend Routes

### Users
`GET /api/users`
* Returns the information for all users

`GET /api/users/:id`
* Returns the information for one user

### Sessions
`GET /api/auth`
* Returns the information for the logged in user

`POST /api/auth/signup`
* Signs a new user up

`POST /api/auth/login`
* Logs in a user

`DELETE /api/auth/`
* Logs out a user


### Boards
`GET /api/boards/current`
* Returns the information for the boards of the current user

`POST /api/boards/current`
* Creates a new board for the current user

`GET /api/boards/:id`
* Returns the information for one board

`PUT /api/boards/:id`
* Edits the information for one board

`DELETE /api/boards/:id`
* Deletes a board


### Cards

`GET /api/cards`
* Returns the information for the cards of a project

`POST /api/cards`
* Creates a new card for a project

`GET /api/cards/:id`
* Returns the information for one card

`PUT /api/cards/:id`
* Edits the information for one card

`DELETE /api/cards/:id`
* Deletes a card

