## `users`

`GET /api/users/current` - Returns the currently logged in user  
`GET /api/users/:userId` - Returns a single user whose id matches :userId  
`POST /api/users/register` - Create a new user  
`POST /api/users/login` - Login a user  
`PATCH /api/users/:userId` - Update an existing user  
`DELETE /api/users/:userId` - Delete an existing user  

## `games`

`GET /api/games/` Return all existing games  
`GET /api/games/user/:userId` - Returns an existing user's games  
`GET /api/games/:id` - Returns an existing game  
`POST /api/games/` - Create a new game  
`DELETE /api/games/:id` - Delete an existing game  
`PATCH /api/games/:id` - Update an existing game  