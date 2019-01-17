# Backend Routes

### `Users`
+ `POST /api/users` - sign up

### `Session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `Groups`
+ `GET /api/groups` - lists groups based on search criteria/params
+ `GET /api/groups/:id` - shows a group
+ `POST /api/groups` - creates a group
+ `PATCH /api/groups/:id` - edits a groups
+ `DELETE /api/groups/:id` - deletes a group

### `Memberships`
+ `POST /api/memberships` - creates a new membership / user joins a group
+ `DELETE /api/memberships/:id` - end user's membership

### `Events`
+ `GET /api/events/:id` - shows an event
+ `POST /api/events` - creates an event
+ `PATCH /api/events/:id` - edits an event
+ `DELETE /api/events/:id` - deletes an event