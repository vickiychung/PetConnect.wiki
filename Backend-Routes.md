## API Endpoints

### `users`
* `GET /api/users` - returns all users
* `GET /api/users/current` - returns current user
* `GET /api/users/:id` - returns an user
* `POST /api/users/register` - signs up an user
* `POST /api/users/login` - logs in an user

### `pets`
* `GET /api/pets` - returns all pets
* `GET /api/pets/user/:user_id` - returns all pets of an user
* `GET /api/pets/:id` - returns a pet
* `POST /api/pets/register` - registers a pet
* `PATCH /api/pets/:id` - updates a pet
* `DELETE /api/pets/:id` - deletes a pet

### `shelters`
* `GET /api/shelters` - returns all shelters
* `GET /api/shelters/:id` - returns a shelter
* `POST /api/shelters/register` - registers a shelter

### `requests`
* `GET /api/requests/:id` - returns all connection requests for a pet
* `POST /api/requests` - creates a connection request
* `PATCH /api/requests` - accepts/declines and delete a connection request
* `DELETE /api/requests` - deletes a connection request

### `connections`
* `GET /api/connections/:id` - returns all connections of a pet
* `GET /api/connections` - returns all connections
* `POST /api/connections` - creates a connection
* `DELETE /api/connections/:id` - deletes a connection