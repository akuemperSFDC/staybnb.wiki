# Users 
## Sign Up 
> * As a new visitor/ unauthorized user, I want to be able to sign-up for the new website.
>> * When I am on the /login page:
>>> * I want to enter my email, username, password, and submit my information.
>>> * I would like to be able to be logged in successfully and a new profile created.
>> * When I do not enter information in any of the areas:
>>> * I would like the website to inform me of any validations that I missed.
>>>> * I would like to try again without needing to refill out the form.

## Log In 
> * As a returning user, I want to be able to log in to the website via a log-in form.
>> * When I am on the /login page:
>>> * I want to be able to enter my email and password on the form.
>>> * I would like to be able to be logged in successfully to access the website.
>> * When I enter invalid credentials on the log-in form:
>>> * I would like to be notified of the website’s validation that I failed and repopulate my information on the form.
>>>> * I would like to try again without needing to refill out the form.

## Demo User
> * As a new visitor / unauthorized user, I would like to see a button on the signup and login pages that allows me to view the site as a guest.
>> * When I’m on either the signup or log-in pages.
>>> * I can click on a demo button to log in as if I made an account.
>>> * I will have all the functionality of a user that signed up.

## Log Out
> * As a logged-in user, I want to log out via a logout button on the navigation bar.
>> * While on any page on the site
>>> * I can log out and be redirected to the splash page. 

# Viewing the homepage
> * As a logged in user, I want to see a simple, clean homepage with a search bar
>> * The search bar will have 4 inputs
>>> * Location
>>> * Check-in date
>>> * Check out date
>>> * Number of guests
>> * After searching
>>> * Present a list of all properties that meet search criteria 
>>> * Show a map of properties, with pins representing the general area of the property

# Create a listing
> * As a logged in user, I want to be able to create a new listing
>> * When creating the listing
>>> * I will be prompted with a form that has multiple required input fields, specifying information about the property I am trying to host
>> * After creating a listing
>>> * I will be able to edit all the fields of my listing
>>> * I will be able to delete my listing, but will be prompted to confirm my deletion

# Booking a reservation
> * As a logged in user,  I want to be able to reserve a listing for a specified range of dates
>> * When booking
>>> * Available dates should show on a calendar
>>> * Unavailable dates should be blocked on the calendar
>>> * Dates can be selected via an input box or by selecting the check-in date and check-out date, a range is generated for me
>> * After successful booking
>>> * Booking should show up in my 'reservation' tab
>>> * I should be able to edit my reservation and/or delete the reservation if I go to my 'reservations' tab

# Writing a review
> * As a logged in user, I want to be able to write a review of my stay at the specified property
>> * When writing a review
>>> * I should only be able to write a review if I have stayed at the property
>>> * I will also be able to select a rating (shown with stars) between 1 and 5, to rate my overall experience
>>> * If I am currently staying at the property I cannot write a review
>>> * If I have never stayed at the property I cannot write a review
>> * After writing a review
>>> * I should see the review at the top of the review stack on the page listing
>>> * I should see icons next to my review (and only my review) that allow me to either edit the review or delete the review
