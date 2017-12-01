Extra (pending Time):
Gender on sign up form
saving workouts with route creation
restricting routes to maximum of 10 per page.
create workout link from route show
get user's location, add location search
map tools disappear when full screened
create links on other users' show pages

Refactor:
Route Index routes should be filtered in container
Route Index should only make 1 ajax request that returns user info as well (see workouts)
refactor all pages before workout index to only make 1 ajax
Paths should be exact?

CSS Polish:
Check responsiveness min/max width for all pages

Thu 11/23 Notes:
Goal: Finish front end auth completely
Tasks: 
- Add CSS to signup/login pages
- Add placeholder profile picture of logged-in user and dropdown with logout button
- Render error message in correct locations
- Add Demo login
- Create splash page

Summary:
Finished almost everything with a couple small bugs.

Fri 11/24 Notes:
Goal: Finish routes
Tasks:
- Create show page using polyline data stored in backend
- Create index page filtered by specific user (will later be part of Dashboard)
- Add ability to edit by sending data to create route form (use a partial)
- Add delete button
- Complete error handling
- Add CSS to mimic actual site as much as possible

Summary:
Did not finish as much as hoped. Still need about 1 day to finish routes.
Need to implement static images on index page, editing routes, error handling, loading screen.

Sat 11/25 Notes:
Goal: Finish minor features of routes to consider it 100% complete
Tasks:
- Allow editing of created routes
- Get static thumbnail images to show on index page
- Review any possible errors on create/edit page
- Add dropdown to Routes nav button (with All Routes, Create Route, My Routes)
- Hide edit/delete buttons if current user is not the creator
- have separate index page for own/public/specific user's routes
- default descriptions if left blank

Bonus (if time permits):
- create sub-nav menu for routes page
- markers on show page map (done)

Bugs:
- demo login doesn't go to homepage
- logout does not send user to login page if they are on a non-protected path <-- container can use ownProps.history.push
- deleting route redirects to all routes instead of user homepage 
- clicking all routes then my routes does not show only own routes <-- nasty bug from timing of componentWillReceiveProps

Summary: Finished routes (with a few bonuses left), continue onto dashboard/workouts

Sun 11/26 Notes:
Goal: Create workout front/back end loop. Have dashboard that shows recent workouts/routes and links to the full index pages.

Bugs: 
- route and distance need to load when available (done)
- create validate for total duration (done)

Mon 11/27 Notes:
Goal: Finish workout index page for specific user (no global workouts index), finish Friending backend logic and Friend index page to make/accept requests.