# Required MVP Features
* User authorization, login, signup, login demo user
* Add/update/delete truck reviews
* add/update/delete reservations
* Display trucks, locations, contact info

## Bonus
* Create a separate 'all trucks' page instead of displaying them all on the home page (to de-clutter).
* Google maps integration for truck location
* Photo uploads for reviews and truck branding


***

# Initial Page Plan
## Navigation
* (Logged Out) - Displays branding, search bar, 'log in' and 'sign up' buttons.
* (Logged In) - Displays branding, search bar, 'my profile' and 'log out' buttons.

## Home Page
* (Logged Out) - Displays list of all food trucks sorted by category, plus most popular list at top. Also includes a prominent search bar allowing customers to find food trucks by location and date.
* (Logged In) - Adds an additional 'Favorites' section, adds 'Recommended for You' section to general layout.

## Truck Page
* (Logged Out) - Displays truck branding, menu, reviews, location map with general dates, and health/dietary standards.
* (Logged In) - Adds the ability to leave a review, mark as Favorite, and vote for a change in the truck's next location.

## User Page
* (Logged In Only) - Displays user info and favorite trucks. Allows the editing of a user's health standard and dietary preferences, as well as their other info. Users can access their favorite trucks' pages from here, or remove them from the Favorites list. If a user is designated as a Food Truck owner, they will have the ability to create a new truck in the database from this page.

## Signup Page
* (Logged Out Only) - Allows the creation of a new user, will include a demo user button to make the process easy. 

## SignIn Page
* (Logged Out Only) - Allows a pre-existing user to sign-in.

## Logout Page
* (Logged In Only) - allows a user to securely log out of their account.