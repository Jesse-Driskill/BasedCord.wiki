# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information displayed in the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `posts`
+ `GET /api/messages` - returns relevant messages (filtered by `data`/`params`)
+ `GET /api/messages/:id` - returns a message 
+ `POST /api/messages` - creates a message
+ `PATCH /api/message/:id` - edit a message
+ `DELETE /api/messages/:id` - remove a message

### `reactions`
+ `POST /api/reactions` - reacts to a message
+ `DELETE /api/reactions/:id` - unreacts a message


Note: likes and comments do not include a `GET` route because we will have these routes render the `api/chirps/show.json.jbuilder` view. See [Sample State](sample-state). 