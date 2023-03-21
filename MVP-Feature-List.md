# MVP Feature List

Keeper is a business bookkeeping and team management online service that help business owners keep in one place all of their customers, services, estimates, invoices, employees and helpful stats on employees and overall company performance

## 1. New account creation, log in, log out, and guest/demo login
* Users can sign up, log in, and log out.
* Users can use a demo login to try the site as an admin user of a demo company.
* Users can't use any features without signing up or logging in
* Logged in users are directed to their home dashboard with their data
* Logged out users are directed to a splash page asking them to login again.

## 2.Company account
 * Crerating a new company is the only way for a user to sing up without a company invite
 * The Creator of a company account will be the only user in the company that can delete the company record
 * User invited by the company will have full access to company features (full CRUD for estimates,services,customers,invites) except deleting company record.
 *user can update company info, update services, invite new users to join the company account. only company owner can delete users from company

## 3.Services
 * All user can create and add new services to their perspective company account
 * All users can update and delete company services

## 4.customers
 * All user can add and create and update new customers for their company
 * All users can edit, update and delete customers

## 5.Estimates
 * All users can create new estimates
 * Estiamtes must use and belong to existing customers or will automatically create new customer on submit
 * All users can create ,delete, read and update company estimates


## 6.User Invites
 * All users can create an invitation for new users to join the company
 * User can see, update and delete or deactivate all invites
 * Non admin users can only sign up using an invitation code and their unique email address


# Future Features
## 7.Events
 * Admin user can create events for all other users in the company
 * Non admin users can see all of their events

# Bonus Features
## 8.Search
 * Admin user can use the search bar to search for all estimates/user/services/customers
 *Non admin users can use the search bar to search for all of their estimates, all company services and customers

## 9.Stats dashboard
 * Admin user will see all statistic of the company in cards containing charts and graphs.
 * Admin user can see all stats of all other users (number of estimates/sales, monthly sales, etc..)
 * Non admin users can see their own stats in cards of charts and graphs (Monthly sales, estimate to sale ratio, etc...)