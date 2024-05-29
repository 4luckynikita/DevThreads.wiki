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
* Creating Items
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
* Updating Items
  * As a user on an employee account, I want to be able to alter item details
    * When I'm on the `/items/:itemId` page
      * I see a normally hidden edit button that opens a form pre-filled with the item's details
        * Hitting submit, the form hides and the newly updated item is shown.
* Deleting Items
  * As a user on an employee account, I want to be able to delete old items
    * When I'm on the `/items/:itemId` page
      * I see a normally hidden delete button that brings up a prompt to confirm deletion
        * Pressing the confirm button deletes the item and redirects to the homepage
