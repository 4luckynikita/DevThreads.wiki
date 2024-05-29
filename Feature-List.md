# DevThreads Feature List
As mentioned on the homepage, DevThreads is a mock site that sells clothing catered to stereotypical big city software engineers. DevThreads intends to be along the lines of other clothing brand websites, featuring apparel, a cart, a way to place and the ability to track these orders, as well as in-person locations. DevThreads is a one stop shop for any pants, flannels, dress shoes, or suits one might want to present their fullstack project while looking stylish!

## Users (CRUD - not for credit)
* Users are able to view the site without an account
* Users can create an account to start placing orders
* Users can log into any account they created to see its related info
* Users can edit their account details if need be
* Users can delete their account if they no longer want it
* (Extra) A demo user is provided to test functionality
* (Extra) A demo employee user is provided with elevated management privleges

## Cart Items (CRUD - Full)
* All signed in users are given a cart for storing Cart Items
* Users are able to add items to their cart in any quantity (Creating CartItems)
* Users are able to adjust quantity of each item in their cart
* Users can clear individual items/delete their whole cart if need be

## Orders (CRUD - Full)
* Users are able to place/create an order through the cart
* Users have a Orders page to view their orders and which items are in their order
* Users are able to alter orders that haven't yet shipped
* Users can cancel orders that haven't yet shipped

## Reviews (CRUD - Full)
* Users are able to create reviews for any items they have ordered
* Users can view reviews left by users under all items
* Users can edit their existing reviews if change is needed
* Users can delete their own reviews if necessary

## Stores (CRUD - Full)
* Users can view a list of distributors to see who's local to them
* Users can become distributors and create stores
* Store owning users can update location details
* Store owning users can close up shop and delete their store

## Bonus Goals
* All image/file hosting done on AWS
* The site has a dropdown to filter by item type for easier finding