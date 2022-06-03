## Users
### Sign Up
* As an unregistered user, I want to be able to sign up for the website so I can log in as an authorized user of the website.

   Acceptance Criteria:
   * There should be a form on the `/signup` page that allows me to enter a username, email, and password.
   * The sign-up form should display any errors upon submission if any form validations fail.
   * User should be logged into the website after completion of the sign-up form. 

### Log in
* As a registered user, I want to be able to log in to the website with my username so I can access the entire website's functionality.

   Acceptance Criteria:
   * There should be a form on the `/login` page that allows me to enter username and password.
   * The log in form should display any errors upon submission if any form validations fail.
   * User should be logged into the website after correct completion of the log in form. 

### Demo User
* As an unregistered user, I want to be able to log in as a guest so I can access the entire website's functionality.

   Acceptance Criteria:
   * There should be a `Demo User` button on the `/signup` and `/login` page.
   * The demo user should have access to all the website's features without needing any further credentials.

### Log out
* As a logged in user, I want to be able to log out on any page of the site so I can keep my information secure.

   Acceptance Criteria:
   * There should be a `Logout` button on the nav bar whenever the user is logged in. 
   * The user should be redirected to the home page upon logout.

## Articles
### Create
* As a logged in user, I want to be able to write and submit a new article so I can share my ideas on specific gaming related topics.

   Acceptance Criteria:
   * There should be a `Create` button on the nav bar whenever the user is logged in.
   * There should be a form that allows a user to enter a title and a body.
   * The form should display any errors upon submission if any form validations fail.
   * The user should be redirected to the specific article page upon submission.

### View
* As a logged in or logged out user, I want to be able to view a list of articles so I can easily browse the most recent activity on the website.
* As a logged in user, I want to be able to view a list of articles from users I've followed so I can easily browse a curated feed of articles.

### Edit
* As a logged in user, I want to be able to edit any articles I've written so I can make permanent changes to the article anywhere it appears.

### Delete
* As a logged in user, I want to be able to delete any articles I've written so I can permanently remove them from the website.

## Comments
### Create
* As a logged in user, I want to be able to write and submit comments on a specific article so I can share my opinion.

### View
* As a logged in or logged out user, I want to be able to view all associated comments on a specific article so I can browse user feedback.

### Edit
* As a logged in user, I want to be able to edit any comments I've written so I can make permanent changes to the comment  regarding the specific article.

### Delete
* As a logged in user, I want to be able to delete any comments I've written so I can permanently remove them from the website.

## Likes
### View
* As a logged in or logged out user, I want to be able to see how many likes an article has so I can be informed of how an article is rated.
* As a logged in or logged out user, I want to be able to see how many likes a comment has so I can be informed of how a comment is rated.

### Add/Remove
* As a logged in user, I want to be able to add and remove a like on a specific article so I can signal approval.
* As a logged in user, I want to be able to add and remove a like on a specific comment so I can signal approval.


## Tags
### Add/Remove
* As a logged in user, I want to be able to add and remove different tags to articles I've written so they can be grouped into different categories and more accessible on the website.

## Bookmarks
### Add/Remove
* As a logged in user, I want to be able to add or remove articles to a bookmarked list so I can easily refer back to specific articles or ones I haven't finished reading.