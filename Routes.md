#routes
##HTML 
- `GET /StaticPagesController#root `
##ApiEndpoints

###users
`GET /api/users` - returns the user information of all users belonging to the workspace (id, username, img_url)
`POST /api/users` - sign up

###session
`POST /api/session` - log in
`DELETE /api/session` - log out

###conversations
`GET /api/conversations` - returns all channels, and the conversations that the current_user is subscribed to

###channels
`GET /api/channels/:id` returns channel and all associated messages
`POST /api/channels` create a new channel
`PATCH /api/channels/:id` updates a channel

###dm_conversations
`GET /api/dm_convos/:id` returns conversation and all associated messages
`POST /api/dm_convos` creates a new dm_conversation and returns that new conversation. If a conversation already exists between these users, will be equivalent to a `GET` request to `/api/dm_convos/` with the appropriate :id 

###messages
`POST /api/messages` creates and sends out a message to socketed users.

##Frontend Routes
- `/` homepage / splash-screen
- `/login` - login form
- `/signup` - sign up form
- `/messages` - takes user to #general channel
- `/messages/:id` - shows user dm_conversation and its messages
- `/messages/channels/:id - shows user channel with :id and its messages