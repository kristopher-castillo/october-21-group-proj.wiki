# API Routes
Returns JSON and will be used by frontend routes for accessing database from the backend

## User
* Creates a user
  * `POST /api/users`

* Returns all users
  * `GET /api/users`

* Gets specific user
  * `GET /api/users/<int:id>`

## Projects
* Creates a project
  * ` POST /api/projects`

* Get all projects
  * `GET /api/projects`

* Get specific projects
  * `GET /api/projects/<int:id>`

* Edit specific project
  * `PUT /api/projects/<int:id>`

* Delete specific project
  * `DELETE /api/projects/<int:id>`

## Categories
* Get all categories
  * `GET /api/categories`

* Create category
  * `POST /api/categories`

* Edit specific Category
  * `PUT /api/categories/<int:id>`

* Delete specific category
  * `DELETE /api/categories/<int:id>`

## Pledges
* Get specific pledges
  * `GET /api/pledges/<int:id>`

* Create pledges
  * `POST /api/pledges`

* Get all pledges
  * `GET /api/pledges`