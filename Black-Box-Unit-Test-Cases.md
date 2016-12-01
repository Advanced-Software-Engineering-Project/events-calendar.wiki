## Signup

### Show signup (front-end)
As a user, I want to see the sign up page when I got to the Events Calendar URL, `localhost:5000`. If I am in the 'Log In' tab, I can click on the 'Sign up' tab to go to the sign up page. 
### Signup success (front/back-end)
As a user, if I sign up successfully, I will see the events page. 
Upon a successful sign up, server returns `201`.
### Signup bad email (front/back-end)
As a user, if I sign up with an email without the format `xxxx@xxxx.xxx`, the page will notify me that it is a bad email. 
Server returns `400` for bad sign up.
### Signup exists (front/back-end)
As a user, if I sign up using an email with an existing account, the page will notify me that the account with the associated email already exists.
Server returns `409`.
### Signup passwords do not match (front-end)
As a user, the text in the "Password" and "confirm password" fields must match when I sign up for a new account. If the text in the two fields do not match, the page will notify me that the passwords do not match.
### Signup no password (front-end)
As a user, I have to set a password when I click the 'Sign Up' button. If no password is int he 'Password' field, the page will notify me that I have to input a password. 
### Signup no name (front-end)
As a user, I have to sign up with my name when I click the 'Sign Up' button. If no first and/or last names are in the 'First Name' and 'Last Name' fields, the page will notify me that I have to input my name.
### Signup no email (front-end)
As a user, I have to input my email address when I click the 'Sign Up' button. If no email is in the 'Email' field, the page will notify me that I have to input my email.

## Login
### Show Login (front-end)
As a user, when I click on the 'Log In' tab in the home page, I should see the 'Log In' form. 
### Login Success (front/back-end)
As a user, if I log in successfully, I will see the events page. To log in successfully, I have to input the email associated to an existing account and the password associated to that account in the 'Email' and 'Password' fields.
Server returns `200`.
Upon a successful log in, back-end will display `200`.
### No email (front-end)
As a user, if there is no email in the 'Email' field when I click on the 'Log In' button, the page will display an error. 
### No password (front-end)
As a user, if there is no password in the 'Password' field when I click on the 'Log In' button, the page will display an error. 
### Invalid combination (front/back-end)
As a user, I have to input the correct email with the associated password in order to log in. If the email and password combination is incorrect, the page will display an error. 
Server returns `401 unauthorized`.

## Logout
### Logout (back-end) 
As a user, I can log out by clicking the 'Log out' button in the navigation bar under the 'Account' Dropdown menu. When I log out, I will be directed to the Sign up/login page.
Server returns `200`.

## Favorites
### Set favorites (front/back-end)
As a user, I can favorite events by pressing on the heart on the bottom right corner of each event. When the event is favorited, the heart associated to that event will be a red filled heart. 
Server returns `201`.
### Unset favorites (front/back-end)
As a user, I can un-favorite events by pressing on the heart on the bottom right corner of each event. When the event is favorited, the heart associated to that event will be an empty heart. 
Server returns `200`.
### Show favorites (front/back-end)
As a user, I can see which events I favorited on the Events Calendar page. The events I favorited will have red hearts while the others will have empty hearts. 
Server returns favorites and `200`.
### Set a pre-set favorite (back-end)
As a user, if I set a pre-set favorite again, the server returns `409`
### Unset a not-favorited item (back-end)
As a user, if I unfavorite a not-favorited event, the server returns `404`

Edge case: 
* If I do not have any favorited events, all of the events will have empty hearts. 
* I can favorite/unfavorite the first event on the page
* I can favorite/unfavorite the last event on the page

##Rating
###Show rating
###Rate
###Duplicate Rate

##Events
### Show events 
As a user, when I go to the Events Calendar page, I should see events on campus. 
Server returns events and `200`.

Edge cases: 
* When there is one upcoming event, the page should show one event.
* When there are no upcoming events, the page should not show any event.

Additional things to check for:
* Each event has a title, date, time, organization, url (front-end)
* Each event has a group, id, group_id (back-end)


