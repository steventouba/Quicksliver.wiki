# Backend Routes 

## HTML
***
*`GET/` `StaticPagesController#root`

## API Endpoints
***
### `users`
* `GET /api/users` - returns user name and avatar for user search feature
* `GET /api/users/:id` - returns user information for displayed channel
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - sign in
* `DELETE /api/session` - log out
### `channels`
* `GET /api/channels` - returns channel information for navbar 
* `GET /api/channels/:id` - returns channel information and messages for chat
* `POST /api/channels` - creates a channel
* `DELETE /api/channels/:id`- remove a channel 
### `messages`
* `POST /api/messages` - creates a new message during live chat 
* `DELETE /api/messages/:id` - removes a message 
* `PATCH /api/messages/:id`- edits a message 