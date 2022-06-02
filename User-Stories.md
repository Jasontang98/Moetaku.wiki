## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.
### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the log-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.
###  Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent articles.
      * So that I can easily log out to keep my information secure.

## Articles
### Create Articles
* As a logged in user, I want to be able to post new Articles.
  * When I'm on the `/articles` page:
    * I can write and submit a new article.
      * Share my thoughts on games and gaming related subjects.
### Viewing Articles
* As a logged in or logged out user, I want to be able to view a selection of articles by most recent date.
  * When I'm on the `/articles` page:
    * I can view the most liked posted article.
* As a logged in or logged out user, I want to be able to view a specific articles and its associated comments and likes.
  * When I'm on the `/articles/:id` page:
    * I can view the content of the article, as well as the associated comments and likes.
      * So that I can read and interact with others who have read the article and share my thoughts and opinions.
### Updating Articles
* As a logged in user, I want to be able to edit my articles by clicking an Edit button associated with the article anywhere that article appears.
  * When I'm on the `/articles`, `/articles:id`, or `/users/:username/articles` pages:
    * I can click "Edit" to make permanent changes to articles I have posted.
      * So that I can fix any errors I make in my articles.
### Deleting articles
* As a logged in user, I want to be able to delete my articles by clicking a Delete button associated with the articles anywhere that article appears.
  * When I'm on the `/articles`, `/articles:id`, or `/users/:username/articles` pages:
    * I can click "Delete" to permanently delete a article I have posted.
      * So that when I realize my article is fake news I can easily remove it.
## Likes
### Like articles

### Like comments

### Unlike articles

### Unlike comments

## Comments
### View a comment

### Write a comment

### Update a comment

### Delete a comment

## Bookmarks
as a logged in user add a story to my bookmark list

as a logged in user remove a story to my bookmark list

## Topics/categories
as a log in user add one or more topics/categories to my article

as a log in user remove one or more topics/categories to my article