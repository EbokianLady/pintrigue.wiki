# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`
***
## API Endpoints

### users
* `POST /api/users` - create new user/Sign Up
* `GET /api/users/:id` -returns users information for profile page
* `PATCH /api/users/:id` -edit user profile
* `DELETE /api/users/:id` -delete user profile and their dependents

### board
* `GET /api/boards/:board_id` -returns a board
* `PATCH /api/boards/:board_id` -edit board
* `DELETE /api/boards/:board_id` -deletes a board and its dependents
* `GET /api/users/:user_id/boards` -return all boards for a singular user
* `POST /api/users/:user_id/boards` -creates a new board

### pins
* `GET /api/pins` -return all pins for discovery page
* `GET /api/pins/:pin_id` -returns a pin
* `PATCH /api/pins/:pin_id` -edit pin
* `DELETE /api/pins/:pin_id` -delete pin
* `GET /api/users/:user_id/pins` -return all pins from a single user
* `GET /api/boards/:board_id/pins` -return all pins from a board
* `POST /api/boards/:board_id/pins` -creates a new pin
