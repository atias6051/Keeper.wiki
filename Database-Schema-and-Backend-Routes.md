![image](https://user-images.githubusercontent.com/25631795/226453875-93034a58-d5e6-4950-b668-d074ec53b0be.png)

#### For phase 1 on the project tables Event and Invites will not be implemented

# Backend Routes
## Users
`GET /api/users/`
 * Returns the information for all users
`GET /api/users/:id`
 * Returns the information for one user

## Session
`GET /api/auth`
 * Returns the information of the logged in user

`POST /api/auth/signup`
 * Signs up a new user

`POST /api/auth/login`
 * Logs in a user

`DELETE /api/auth`
 * Logs out a user

## Company
`POST /api/company/`
* Creates a new company

`GET /api/company/:id`
 * Gets the information of a company by id

`PUT /api/company/:id`
 * Updates company #id info

`DELETE /api/company/:id`
* Deletes a company by id

## Services
`GET api/company/:id/services`
 * Gets all services of a company

`POST api/company/:id/services`
 * Creates new company service

`GET api/company/:id/services/:id`
 * Gets information of a specific service by id

`DELETE api/company/:id/services/:id`
 * Deletes a service by id

## Customers
`GET api/company/:id/customers`
 * Gets all customers of a company

`POST api/company/:id/customers`
 * Creates new company customer

`GET api/company/:id/customers/:id`
 * Gets information of a specific customer by id

`DELETE api/company/:id/customers/:id`
 * Deletes a customer by id

## Estiamtes
`GET api/company/:id/estimates`
 * Gets all estimates of a company or only users owned estimates for non admin users

`POST api/company/:id/estimates`
 * Creates new estimate

`DELETE api/company/:id/estimates/:id`
 * Deletes an estimate by id

`PUT api/company/:id/estimates/:id`
 * Updates an existing estimate by id
