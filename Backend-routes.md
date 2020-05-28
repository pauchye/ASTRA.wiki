HTML
GET / StaticPagesController#root
API Endpoints
users
GET /api/users - returns the user information of displayed chirps and for the User Search feature
POST /api/users - sign up
session
POST /api/session - log in
DELETE /api/session - log out
routes
GET /api/users/:user_id/routes - returns all user's routes
GET /api/routes/:id - shows a single route
POST /api/routes - creates a route
PATCH /api/routes/:id - edit a route
DELETE /api/routes/:id - remove a route
workouts
GET /api/workouts - returns all workouts filtered by user (algorithm as a bonus) and sorted by date 
GET /api/workouts/:id - shows a single workout
POST /api/workouts - creates a route
PATCH /api/workouts/:id - edit a route
DELETE /api/workouts/:id - remove a route