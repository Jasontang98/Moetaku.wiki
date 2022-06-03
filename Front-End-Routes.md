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
This page displays the 
Logged in users can edit or delete articles that belong to them. Also, they can comment on and like articles that do not belong to them.
* `GET /`
* `POST /articles/:id`
* `DELETE /articles/:id`
* `PUT /articles/:id`