This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

# Applications
- A logged-in user may post, update and delete any job in the board they selected.
  - POST `/api/applications/post/` --- POST a job
  - PUT `/api/applications/edit/`  --- UPDATE a job
  - DELETE `/api/applications/delete/` --- DELETE a job


# Boards
- A logged-in user may read, create, update and delete boards.
  - GET `/api/boards/` --- READ the boards
  - PUT `/api/boards/<int:id>` --- UPDATE a board
  - POST `/api/boards/post/` --- POST a board
  - DELETE `/api/boards/<int:id>` --- DELETE a board


# Jobs
- A logged-in user may read and clear one job or all jobs.
  - GET `/api/jobs` --- READ all jobs
  - GET `/api/boards/<int:id>/jobs` --- READ all jobs under the board
  - DELETE `/api/boards/<int:id>/jobs` --- DELETE all jobs