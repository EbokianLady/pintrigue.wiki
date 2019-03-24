# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`
***
## API Endpoints

### users
* `POST /api/users` - create user : Sign Up
* `GET /api/users/:id` - returns user and their dependents : Profile Page
* `PATCH /api/users/:id` - edit user : Edit Profile
* `DELETE /api/users/:id` - delete user and their dependents

### session
* `POST /api/session` - create session : Log In
* `DELETE /api/session` - delete session : Log Out

### board
* `GET /api/boards/:board_id` - returns a board
* `PATCH /api/boards/:board_id` - edit board
* `DELETE /api/boards/:board_id` - delete board and its dependents
* `GET /api/users/:user_id/boards` - return all boards from a user : User Profile Boards
* `POST /api/users/:user_id/boards` - create board

### pins
* `GET /api/pins` -returns all pins : Discovery Page
* `GET /api/pins/:pin_id` - returns a pin
* `PATCH /api/pins/:pin_id` - edit pin
* `DELETE /api/pins/:pin_id` - delete pin
* `GET /api/users/:user_id/pins` - returns all pins from a user : User Profile Pins
* `GET /api/boards/:board_id/pins` - returns all pins from a board
* `POST /api/boards/:board_id/pins` - create pin
