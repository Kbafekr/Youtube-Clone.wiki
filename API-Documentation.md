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

This is the homepage for all users. It displays all videos on the site, two navbars with sign-in, sign-out, and sign-up features.
Clicking on a video redirects to watch page

* `GET /videos`

## `/watch/:videoId`

This page displays a video and plays it. Users that are signed in can create, edit and delete comments.

* `GET /watch/:videoId`

* `GET /watch/:id/comments`
* `POST /watch/:id/comments`
* `PUT /watch/:id/comments/edit`
* `DELETE /images/:id/comments`

## `/upload`

This page displays a form in which a user can upload a video

* `GET /upload/:id`
* `POST /upload/`

## `/myChannel/:channelId`

This page displays a users information along with their videos. Users can edit their videos and their user information

* `GET /channel/:channelId`
* `PUT /channel/:channelId/edit`
* `GET /channel/:channelId/videos`
* `PUT /channel/:channelId/videos/:videoId/edit`
* `DELETE /channel/:channelId/videos/:videoId/delete`