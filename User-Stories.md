## 0: Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to enter my username, email, password, first name, last name, description, and image URL on a simple signup form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log In

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/landing` page:
    * I would like to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality.
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/landing` page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/landing` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged-in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the landing page.
      * So that I can easily log out to keep my information secure.

## 1: Items (CRUD - Full)
* Creating Items - **Login Required**
  * As a user on an employee account, I want to be able to add new items to the store
    * When I'm on the `/home` page:
      * A "New Item" button shows up on the navbar that leads to a form to add an item
        * So that I can easily add freshly released items
  * Once an item is added
    * I am redirected to the `/items/:itemId` page:
     * From here, I can see what the user sees when looking at this item
* Reading Items
  * As a user, I want to be able to see a list of all the items
    * When I'm on the `/home` page:
      * I see a clear and concise list of items for sale, in columns, sorted by type
* Updating Items - **Login Required**
  * As a user on an employee account, I want to be able to alter item details
    * When I'm on the `/items/:itemId` page
      * I see a normally hidden edit button that opens a form pre-filled with the item's details
        * Hitting submit, the form hides and the newly updated item is shown.
* Deleting Items - **Login Required**
  * As a user on an employee account, I want to be able to delete old items
    * When I'm on the `/items/:itemId` page
      * I see a normally hidden delete button that brings up a prompt to confirm deletion
        * Pressing the confirm button deletes the item and redirects to the homepage

## 2. Cart Items (CRUD - Full)
* _All users have a cart, which is a collection of Cart Items_
* Creating Cart Items - **Login Required**
  * As a user, I want to be able to add items to my cart
    * From the item's `/items/:itemId` page:
      * I am able to hit the "Add To Cart" button.
        * This creates a cart item that I can later check out in my cart for
* Reading Cart Items - **Login Required**
  * As a user, I want to see what items are in my cart (what Cart Items my user has)
    * As this will be part of the header, I can go to the footer from any page and click on the cart icon:
      * This will bring me to the `/cart` page. 
        * Here, I can view my Cart Items
* Updating Cart Items - **Login Required**
  * As a user, I want to add more than the default one of an item to my cart
    * From the `/cart` page:
      * I can hit the plus button on an individual item to raise it's quantity
* Deleting Cart Items - **Login Required**
  * As a user, I want the ability to remove items from my cart
    * From the `/cart` page:
      * I am able to press the X on the item to delete it from my cart.

# 3. Orders (CRUD - Full)
* Creating an order - **Login Required**
  * As a user, I want to be able to place an order on my cart of things
    * From the `/cart` page:
      * I can hit the "Place Order" button, therefore creating my new order
* Reading an order - **Login Required**
  * As a user, I want to be able to view my order(s)
    * From the `/orders` page:
      * I have a clear list of my orders sorted newest first
* Updating an order - **Login Required**
  * As a user, I want to be able to make alterations to my order
    * From the `/orders/:orderId` page:
      * As long as the order has not shipped yet, I can hit the "Edit Order" button.
        * This brings me to a cart-esque page where I can adjust what I ordered
* Deleting an order - **Login Required**
  * As a user, I want to be able to cancel an order that has not yet shipped
    * From the `/orders/:orderId` page:
     * I can hit the cancel order button.
       * This cancels and deletes my order, restocking unshipped items.

# 4. Stores (CRUD - Full)
* Creating a store - **Login Required**
  * As a user, I want to be able to become a distributor and open my own store
    * From the `/stores` page:
      * I am able to hit the "Create Store" button and fill out the provided form
* Reading Stores
  * As a user, I want to view a list of open stores
    * From the `/stores` page:
      * I am given a clear and concise list of all stores
* Updating a store - **Login Required**
  * As a user who owns the store, I want to be able to alter my store details
    * From the `/stores/:storeId` page:
      * I can adjust any store info I want, and hit the "Submit" button to save
* Deleting a store - **Login Required**
  * As a user who owns the store, I want to close up shop and delete my store
    * From the `/stores/:storeId` page:
      * I can press the "Delete Store" button, and confirm to delete my store off the site