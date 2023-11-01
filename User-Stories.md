# Users Stories
## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website using a sign up form.
> * When I'm on the/signup page:
> > * I would like to be able to enter my first name, last name, email, username, and preferred password on a clearly laid out form.
> > * I would like the website to log me in upon successful completion of the sign-up form.
> > > * So that I can seamlessly access the site's functionality
* When I enter invalid data on the sign-up form:
> * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
> * So that I can try again without needing to refill forms I entered valid data into.

### Log In
* As a registered and unauthorized artist, I want to be able to log in to the website via a log-in form.
> * When I'm on the /login page:
> > * I would like to be able to enter my email and password on a clearly laid out form.
> > * I would like the website to log me in upon successful completion of the log-in form.
> > > * So that I can seamlessly access the site's functionality
* When I enter invalid data on the log-in form:
> * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
> > * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized artist, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
> * When I'm on either the /signup or /login pages:
> > * I can click on a Demo User button to log me in and allow me access as a normal artist.
> > > * So that I can test the site's features and functionality without needing to stop and enter credentials.

## 1. Photocards
### Create Photocard Listing
* As a logged in user, I want to be able to post new photocard listing.
> > * When I'm on the /create-card page:
> > I can submit a new photocard.
> > > * So that I can share my listing for other interested in buying.

### Update Photocard Listing
* As a logged in user, I want to be able to make edits to my listing by clicking the Edit button
> * When I'm on the /users/:id/manage page:
> > * I can make updates to my listing

### View Photocard Listing
* As a logged in or logged out user, I want to view my photocard listing.
> * When I am on the /cards page:
> > * I can view the listing
> > > * So that I can see which card is for sale.
> > > * So that I can see more details about the card being sold.

### Delete Photocard Listing
* As a log in seller, I want to be able to delete my listing by clicking a Delete Button associated with the photocard being sold.
> * When I am on the /users/:id/manage page:
> > * I can click "Delete" to permanently delete a listing I have posted.

## 2. Reviews
### Read Reviews
* As a log in buyer, I want to be read all reviews for a card.
> > * When I'm on the /cards page:
> > > * I can see the post recent review posted for the card listed.
> > > > * So I can ensure the seller is trusted and the card is good quality.

### Create Reviews
* As a log in buyer, I want to post a review on a card purchase.
> * When I'm on the /cards page:
> > * I should be able to click on "Post Review" button.
> > * I can write and share experience about the card and/or seller.

### Updated Reviews
* As a log in buyer, I want to be able to make edits to my review.
> * When I'm on the /card/:id page:
> > * I can click the "Edit" button to make changes to my reviews that was posted.
> > > * So that if I made an error and/or changed my mind I can make edits.

### Delete Reviews
* As a log in buyer, I want to be able to delete my review by clicking a Delete Button associated with the review.
> * When I am on /cards/:id page:
> > * I can click on "Delete" to permanently delete my review.