## API Endpoints

### `users`
* `GET /api/users/current` - returns current user
* `POST /api/users/register` - signs up an user
* `POST /api/users/login` - logs in an user

### `pets`
* `GET /api/pets` - returns all pets
* `GET /api/pets/user/:user_id` - returns all pets of an user
* `GET /api/pets/:id` - returns a pet
* `POST /api/pets/register` - registers a pet