## Nav Bar
A navbar is displayed across all pages of the app, and contains links to:
* `GET /`
* `GET /login`
* `GET /signup`
* `GET /articles`

## `/`
This page displays a login and signup button along with some recent articles.
* GET `/`

## `/login`
This page displays a login form.
* `GET /login`
* `POST /login`

## `/signup`
This page displays a signup form.
* `GET /signup`
* `POST /signup`

## `/articles`
This page displays the websites articles ordered by chronological order.
* `GET /articles`
* `POST /articles/:id`
* `PUT /articles/:id/edit`
* `DELETE /articles/:id`
* `POST /articles/:id/comments`
* `PUT /articles/:id/comments`
* `Delete /articles/:id/comments`

## `/articles/:id/comments`
This page displays the article and a list of comments will appear
* `GET /comments`
* `POST /comments/:id`
* `PUT /comments/:id`
* `DELETE /comments/:id`

## `/articles/:id/likes`
This page displays the article and a list of comments will appear
* `GET /articles`
* `POST /articles/:id/like`
* `PUT /articles/:id/like`
* `DELETE /articles/:id/like`

## `/tags`
* `GET /tags/:tagname`

## `/bookmarks`
* `GET /bookmarks`