# User-facing routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/`

This page will display for sign-out/logged-out users with links to sign-in and log-in.

* `GET /`
* `GET /signup`
* `GET /login`

## `/explore`

This page is where logged-in users are redirected. It displays the most recent Images and their Likes, as well as a navigation bar with login/signup or logout buttons.  Logged in users can Like and comment on the Image on this page.

* `GET /explore`
* `POST /images/:id/likes`
* `DELETE /images/:id/likes`

## `/images/upload`

This page displays a form with which a logged in user can upload a new Image, as well as a navigation bar with login/signup or logout buttons.

* `POST /images/upload`

## `/images/:id`

This page displays individual Images with associated Comments and Likes, as well as a navigation bar with login/signup or logout buttons.  If the logged in user owns the Image, this page also displays an update and delete button.  Logged in users can Like the Image on this page, and can post Comments.  The logged in owners of those Likes and Comments can update or delete them.

* `GET /images/:id`
* `DELETE /images/:id`

* `POST /images/:id/likes`
* `DELETE /images/:id/likes`

* `GET /images/:id/comments`
* `POST /images/:id/comments`
* `PUT /images/:id/comments/edit`
* `DELETE /images/:id/comments`

## `/images/:id/edit`

This page will display a form with the selected images current information allowing the user to update that information. When successfully submitted it will redirect the user to the images details page.

* `PUT /images/:id/edit`