## Nav Bar
A navbar is displayed across all pages of the app, and contains links to:
* `GET /login`
* `GET /signup`

## `/login`
This page displays a login form.
* `GET /login`
* `POST /login`

## `/signup`
This page displays a signup form.
* `GET /signup`
* `POST /signup`

## `/`
This page displays a login and signup button along with some recent articles. 

## `/articles`
This page displays the websites articles ordered by chronological order.
* `GET /articles`
* `POST /articles/:id`
* `PUT /articles/:id`
* `DELETE /articles/:id`

## `/articles/:id/comments`
This page displays the article and a list of comments will appear
* `GET /comments`
* `POST /comments/:id`
* `PUT /comments/:id`
* `DELETE /comments/:id`

## `/tags`

* `GET /tags/:tagname`

## `/bookmarks`
* `GET /bookmarks`