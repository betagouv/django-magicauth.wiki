# Welcome to the django-magicauth wiki!

This wiki should outline the features and expected behaviors of magicauth.
The goal is for other teams to create language/framework specific modules that implements the magicauth methology.

Magicauth is available for Django.

Magicauth is our attempt to create a passwordless authentification library.

## User experience (1FA) 
### Nominal case
* The user enters their email address in the login page
* They receive an email with a link
* They click the link
* They are redirected to the app's dashboard while authenticated.

### Error case : Invalid email
* The user enters their email address in the login page
* **The email does not corresponds to a knows user's**
* The user sees an error message

### Error case : Time-out on the token
* The user enters their email address in the login page
* They receive an email with a link
* ** They click the link X minutes after the link expiration date**
* The user sees an error message

## User experience (1FA) 
### Nominal case
* The user enters their email address and an OTP in the login page
* They receive an email with a link
* They click the link
* They are redirected to the app's dashboard while authenticated.

