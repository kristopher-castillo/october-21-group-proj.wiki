# User-facing Routes

## Log in page
A logged in user will get redirected to the home page. 
This page displays a log in form.
* `/login`

## Sign up page
* `/sign-up`

## Home Page
All users will see a featured project and recommended projects.
* `/`

## Account Page
A logged in user will see their own projects and projects that they've backed.
* `/users/<int:user_id>`

## Projects
All users will see a project's title, image, description, funding goal, and current pledge amount. Logged in users will be able to pledge to projects.
* `/projects/<int:project_id>`

Logged in users can create new projects.
* `/projects/new`

Logged in users can edit their own project.
* `projects/<int:project_id>/edit`

## Categories
All users will be able to view a list of categories, clicking on a category will navigate to a page with a list of projects that fit the selected category.
* `/categories`
* `/categories/<int:category_id>`

## Search
All users can search for projects or categories.
* `/search`
