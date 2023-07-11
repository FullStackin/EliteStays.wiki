# ~ Users ~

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

# ~ StrikeBnb ~

## Listing Management

### Create Property Listing

* User Story - As a host, I want to be able to create and manage property listings on the Airbnb platform.

* When I navigate to the `/create-listing` page:
  * I can fill out a detailed form with information about my property, including title, description, location, amenities, pricing, and availability.
    * So that I can provide potential guests with accurate and attractive property listings.

### Viewing Property Listings

* User Story - As a user, I want to be able to view property listings on the Airbnb platform.

* When I visit the `/listings` page:
  * I can see a list of the ten most recently posted property listings, including property details, photos, and pricing.
    * So that I can browse and discover available accommodations.

* When I access the `/listings/:id` page:
  * I can see the complete details of a specific property listing, including property description, amenities, location, availability, host details, and reviews.
    * So that I can make an informed decision about booking the property.

### Updating Property Listings
* User Story - As a host, I want to be able to update my property listings on the Airbnb platform.

* When I'm on the `/edit-listing/:id` page:
  * I can make changes to the property title, description, amenities, pricing, availability, and other relevant details.
    * So that I can keep my property listings up to date and accurately reflect any changes or improvements.

### Deleting Property Listings
* User Story - As a host, I want to be able to delete my property listings on the Airbnb platform.

* When I'm on the `/listings/:id` page:
  * I can click the "Delete" button to permanently delete the property listing I have posted.
    * So that I can easily remove listings that are no longer available or no longer fit my hosting preferences.

## Booking Management

### Booking a Property
* User Story - As a user, I want to be able to book a property on the Airbnb platform.

* When I'm on the `/listings/:id` page:
  * I can select desired dates, specify the number of guests, and proceed with the booking process.
    * So that I can secure the property for my stay and complete the reservation.

### Viewing Bookings
* User Story - As a host or user, I want to be able to view and manage my bookings on the Airbnb platform.

* When I access the `/bookings` page:
  * I can see a list of my current and upcoming bookings, including guest details, booking dates, and payment status.
    * So that I can keep track of reservations and make necessary arrangements for guest arrivals.

* When I'm on the `/bookings` page:
  * I can see a list of my past bookings, including property information, booking dates, and payment history.
    * So that I can refer to my previous bookings and review my experience with the properties.

### Modifying Bookings
* User Story - As a user, I want to be able to modify my existing bookings on the Airbnb platform.

* When I'm on the `/bookings/:id` page:
  * I can request changes to the booking dates, number of guests, or other relevant details.
    * So that I can accommodate any changes in my travel plans or preferences.

### Canceling Bookings
* User Story - As a user, I want to be able to cancel my bookings on the Airbnb platform.

* When I'm on the `/bookings/:id` page:
  * I can request to cancel a booking, considering the cancellation policy and potential refund.
    * So that I can easily manage my reservations and adjust my travel arrangements if needed.

## Review and Rating Management
### Leaving Reviews and Ratings
* User Story - As a user, I want to be able to leave reviews and ratings for properties and hosts on the Airbnb platform.

* When I'm on the `/bookings/:id/review` page:
  * I can write and submit a detailed review of my experience, including feedback on the property, host hospitality, cleanliness, and overall satisfaction.
    * So that I can share my experience with other users and help them make informed decisions.

### Viewing Reviews and Ratings
* User Story - As a user, I want to be able to view reviews and ratings for properties and hosts on the Airbnb platform.

* When I'm on the `/listings/:id` page or browsing search results:
  * I can see the average rating and read reviews left by previous guests for the property and host.
    * So that I can assess the quality and reputation of the property and host before making a booking decision.

### Updating Reviews
* User Story - As a user, I want to be able to update my reviews on the Airbnb platform.

* When I'm on the `/bookings/:id/review` page or accessing my profile's review history:
  * I can make changes to my existing review, providing updated feedback or adding additional comments.
    * So thatCertainly! Here's an aesthetically pleasing representation of the user stories for the 4 Full CRUD MVP features using Markdown:

## Listing Management

### Create Property Listing
* User Story - As a host, I want to be able to create and manage property listings on the Airbnb platform.

* When I navigate to the `/create-listing` page:
  * I can fill out a detailed form with information about my property, including title, description, location, amenities, pricing, and availability.
    * So that I can provide potential guests with accurate and attractive property listings.

### Viewing Property Listings
* User Story - As a user, I want to be able to view property listings on the Airbnb platform.

* When I visit the `/listings` page:
  * I can see a list of the ten most recently posted property listings, including property details, photos, and pricing.
    * So that I can browse and discover available accommodations.

* When I access the `/listings/:id` page:
  * I can see the complete details of a specific property listing, including property description, amenities, location, availability, host details, and reviews.
    * So that I can make an informed decision about booking the property.

### Updating Property Listings
* User Story - As a host, I want to be able to update my property listings on the Airbnb platform.

* When I'm on the `/edit-listing/:id` page:
  * I can make changes to the property title, description, amenities, pricing, availability, and other relevant details.
    * So that I can keep my property listings up to date and accurately reflect any changes or improvements.

### Deleting Property Listings
* User Story - As a host, I want to be able to delete my property listings on the Airbnb platform.

* When I'm on the `/listings/:id` page:
  * I can click the "Delete" button to permanently delete the property listing I have posted.
    * So that I can easily remove listings that are no longer available or no longer fit my hosting preferences.

## Booking Management
### Booking a Property
* User Story - As a user, I want to be able to book a property on the Airbnb platform.

* When I'm on the `/listings/:id` page:
  * I can select desired dates, specify the number of guests, and proceed with the booking process.
    * So that I can secure the property for my stay and complete the reservation.
### Viewing Bookings

* User Story - As a host or user, I want to be able to view and manage my bookings on the Airbnb platform.

* When I access the `/bookings` page:
  * I can see a list of my current and upcoming bookings, including guest details, booking dates, and payment status.
    * So that I can keep track of reservations and make necessary arrangements for guest arrivals.

* When I'm on the `/bookings` page:
  * I can see a list of my past bookings, including property information, booking dates, and payment history.
    * So that I can refer to my previous bookings and review my experience with the properties.

### Modifying Bookings

* User Story - As a user, I want to be able to modify my existing bookings on the Airbnb platform.

* When I'm on the `/bookings/:id` page:
  * I can request changes to the booking dates, number of guests, or other relevant details.
    * So that I can accommodate any changes in my travel plans or preferences.

### Canceling Bookings

* User Story As a user, I want to be able to cancel my bookings on the Airbnb platform.

* When I'm on the `/bookings/:id` page:
  * I can request to cancel a booking, considering the cancellation policy and potential refund.
    * So that I can easily manage my reservations and adjust my travel arrangements if needed.

## Review and Rating Management

### Leaving Reviews and Ratings

* User Story - As a user, I want to be able to leave reviews and ratings for properties and hosts on the Airbnb platform.

* When I'm on the `/bookings/:id/review` page:
  * I can write and submit a detailed review of my experience, including feedback on the property, host hospitality, cleanliness, and overall satisfaction.
    * So that I can share my experience with other users and help them make informed decisions.

### Viewing Reviews and Ratings

* User Story - As a user, I want to be able to view reviews and ratings for properties and hosts on the Airbnb platform.

* When I'm on the `/listings/:id` page or browsing search results:
  * I can see the average rating and read reviews left by previous guests for the property and host.
    * So that I can assess the quality and reputation of the property and host before making a booking decision.

### Updating Reviews

* User Story - As a user, I want to be able to update my reviews on the Airbnb platform.

* When I'm on the `/bookings/:id/review` page or accessing my profile's review history:
  * I can make changes to my existing review, providing updated feedback or adding additional comments.
    * So that I can accurately reflect any changes in my opinion or experience.
### Deleting Reviews

* User Story - As a user, I want to be able to delete my reviews on the Airbnb platform.

* When I'm on the `/bookings/:id/review` page or accessing my profile's review history:
  * I can click the "Delete" button to permanently remove my review from the platform.
    * So that I can easily remove my review if I change my mind or no longer want it to be publicly visible.

## Messaging
### Sending Messages
* User Story - As a user, I want to be able to send messages to hosts or other users on the Airbnb platform.

* When I'm viewing a property listing or on the user's profile page:
  * I can compose and send a message, including inquiries about the property, booking requests, or general communication.
    * So that I can establish communication and seek clarifications or discuss details with hosts or other users.

### Viewing Messages

* User Story - As a user, I want to be able to view and manage my messages on the Airbnb platform.

* When I access the `/messages` page:
  * I can see a list of my conversations, displaying the latest messages and participants.
    * So that I can easily keep track of my communications and access previous conversations when needed.

### Replying to Messages

* User Story - As a user, I want to be able to reply to messages received on the Airbnb platform.

* When I'm on the `/messages/:id` page:
  * I can compose and send a reply to continue the conversation with the other user.
    * So that I can provide further information or respond to inquiries or requests in a timely manner.

### Deleting Messages

* User Story As a user, I want to be able to delete messages from my inbox on the Airbnb platform.

* When I'm on the `/messages/:id` page or browsing my conversation history:
  * I can click the "Delete" button to remove the message or conversation from my inbox.
    * So that I can declutter my message inbox and maintain a clean and organized communication environment.
