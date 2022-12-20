Welcome to the Robinhood-Clone wiki!
# User Stories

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

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Wishlists

### Create a Wishlist for Stocks

* As a logged-in user, I want to be able to create a wishlist of stocks.
  * When I'm on the `/home` page:
    * I can create a new wishlist by giving it a title.
      * So that I can keep track of stocks of interest.

### Viewing Stocks in Wishlist
* As a logged-in user, I want to be able to view my list and also be able to click the wishlist that redirects you to the '/lists/:list_id page where you can get more details of that wishlist.
  * When I'm on the `/stocks/home` page:
    * I can view the stocks by clicking on the Wishlists.
      * So that I can see the graphs, prices, and names of the stocks I saved.
* When I'm on the `/lists/:list_id` page:
    * I can view the stocks in that specific wishlist and see all my lists on the side.
      * So that I can see the graphs, prices, and names of the stocks I saved.


* As a logged in user, I want to be able to click on the stocks in my wishlist to be then directed to the stock-specific page '/stocks/:stock_symbol' where I can easily get more information on that stock.

### Updating FauxTweets

* As a logged in user, I want to be able to edit my Wishlists by clicking an Edit button associated with any wishlist to change the name.


### Deleting FauxTweets

* As a logged in user, I want to be able to delete my wishlists and specific stocks in that wishlist by clicking a Delete button associated with them on the '/list/:list_id' page and also on the '/home' page.
  * When I'm on the `/home` page:
    * I can click "Delete" in the wishlist dropdown menu to permanently delete a Wishlist I have made.
      * So that when I do not want a specific list anymore I can remove it.
## Wishlists

### Create a Wishlist for Stocks

* As a logged-in user, I want to be able to create a wishlist of stocks.
  * When I'm on the `/home` page:
    * I can create a new wishlist by giving it a title.
      * So that I can keep track of stocks of interest.

### Viewing Stocks in Wishlist
* As a logged-in user, I want to be able to view my list and also be able to click the wishlist that redirects you to the '/lists/:list_id page where you can get more details of that wishlist.
  * When I'm on the `/stocks/home` page:
    * I can view the stocks by clicking on the Wishlists.
      * So that I can see the graphs, prices, and names of the stocks I saved.
* When I'm on the `/lists/:list_id` page:
    * I can view the stocks in that specific wishlist and see all my lists on the side.
      * So that I can see the graphs, prices, and names of the stocks I saved.


* As a logged in user, I want to be able to click on the stocks in my wishlist to be then directed to the stock-specific page '/stocks/:stock_symbol' where I can easily get more information on that stock.

### Updating FauxTweets

* As a logged in user, I want to be able to edit my Wishlists by clicking an Edit button associated with any wishlist to change the name.


### Deleting FauxTweets

* As a logged in user, I want to be able to delete my wishlists and specific stocks in that wishlist by clicking a Delete button associated with them on the '/list/:list_id' page and also on the '/home' page.
  * When I'm on the `/home` page:
    * I can click "Delete" in the wishlist dropdown menu to permanently delete a Wishlist I have made.
      * So that when I do not want a specific list anymore I can remove it.