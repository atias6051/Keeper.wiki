# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to have the option to either sign up and create a new company or sign up to join an existing company.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my personal user information (first/last name, email, password, and phone number) and information about my company (name, phone, address, city, state,logo_url)
    * I would like for the website to log me in after completing the sign-up form.
      * So that I can seamlessly access my company dashboard (the creator of the company account will be the admin and have more access than other users)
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

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in. Demo user will have access to an admin account with a demo company.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * logged off and unregistered users will only have access to signup/login pages

### User dashboard
 * As a logged in admin user i want to see the company dashboard `/dashboard/`.
  * I want to have access to all company customers, users, services, estimates and invoices
 * As a logged in non admin user i want to see the personal user dashboard `/dashboard/`.
  * I want to have access to all customers, all services and only the current users estimates and invoices

### Creating and Deleting services
* As a logged in user  i want to be able to create new services
* As a logged in user i want to be able to update and delete services

### Adding new customer, updating and deleting
 * All users can create/add new customers
 * All users can edit/update existing customers
 * All users can delete customers

### User invites
* All logged in user can invite new users to join the company
* All logged in users can deactivate and delete invites
* Only company creator can remove/delete users from company

