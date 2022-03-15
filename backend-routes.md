# Backend Routes

## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed events 
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `events`
* `GET /api/events` - returns relevant events (filtered by `data/params`)
* `GET /api/events/:id` - returns events
* `POST /api/events` - creates events
* `PATCH /api/events/:id` - edit an event
* `DELETE /api/events/:id` - remove an event

### `likes`
* `POST /api/likes` - like an event
* `DELETE /api/likes/:id` - unlike an event

