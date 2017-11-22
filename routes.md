# Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information for the Friend Search feature
+ `GET /api/users/:id` - returns user and friend information
+ `POST /api/users` - sign up
+ `PATCH /api/users/:id` - edit a user

### `friendships`
+ `POST /api/friendships` - creates a friendship (confirmed = false)
+ `PATCH /api/friendships/:id` - edit a friendship (confirmed = true)
+ `DELETE /api/friendships/:id` - remove a friendship

Note: friendships does not include a `GET` route because we will have these routes render the `api/users/show.json.jbuilder` view. See [Sample State](sample-state).

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `routes`
+ `GET /api/routes` - returns relevant routes (filtered by `data`/`params`)
+ `GET /api/routes/:id` - returns route
+ `POST /api/routes` - creates a route
+ `PATCH /api/routes/:id` - edit a route
+ `DELETE /api/routes/:id` - remove a route

### `workouts`
+ `GET /api/workouts` - returns relevant workouts (filtered by `data`/`params`)
+ `GET /api/workouts/:id` - returns workout and associated comments
+ `POST /api/workouts` - creates a workout
+ `PATCH /api/workouts/:id` - edit a workout
+ `DELETE /api/workouts/:id` - remove a workout

---

## Frontend Routes
+ `/login`
+ `/signup`
+ `/` - splash screen before login
+ `/dashboard` - own dashboard, homepage when logged in
+ `/feed` - own feed (includes comments and comment form)
+ `/my_profile` - user edit
+ `/user/:userId/dashboard` - other user's dashboard, default "show"
+ `/user/:userId/feed` - other user's feed
+ `/friends` - friends index
+ `/friends/find` - user search (to add friends)
+ `/workouts` - workout index
+ `/workout/:workoutId` - workout show (includes comments and comment form)
+ `/workout/create` - create a workout
+ `/workout/edit/:workoutId` - update a workout
+ `/routes` - route index
+ `/route/:routeId` - route show
+ `/route/create` - create a route
+ `/route/edit/:routeId` - update a route