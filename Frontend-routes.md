### Our components are organized as follows:

* Root
  * App
    * NavBar
    * Main

### The following routes, defined in App, will render components between in Main.

* `/`: Splash
* `/login`: SessionForm
* `/signup`: SessionForm
* `/dashboard`: 
  * ActivitiesIndex
    * ActivitiesIndexItem
  * UserPreview _(container with user's profile info)_
* `/users/:userId`: 
  * UserProfileComponent
    * UsersStats _(container for user's stats)_
    * ActivityPreview _(container for user's latest activity)_
    * UsersGraph _(container for user's graph)_
* `/routes`: 
  * RoutesIndex
    * RoutesIndexItem
* `/routes/new`:
    * NewRoutesForm (map, sidebar, header, footer)
* `/routes/:routeId/edit`:
    * EditRoutesForm (map, sidebar, header, footer)
* `/workouts`:
  * ActivitiesListIndex (with link to ActivityDetails)
  * Search container (mb bonus)
* `/workouts/workoutId`:
  * ActivityDetailsComponent
    * ActivityDetailsStats _(container for activity stats)_
    * ActivityMap _(container to show route if any)_
    * ActivityGraph _(container to show graph)_
* `/workouts/new`:
  * NewWorkoutForm
* `/workouts/workoutId/edit`:
  * EditWorkoutForm

