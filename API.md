The API for this application can be divided into two main parts: users, and items, and their interactions are characterized by the following.

# Users
### register new user
`endpoint?function=ADD_USER&fname=Jane&lname=Doe&email=janedoe@email.com&password=aslsdlsi3@&`


### login as user 
example request:

`endpoint?function=LOGIN&username=test&password=test`

example response:

`{
   "success":"true"
 }`

* update user settings 
* retrieve a list of users by name and zip code

# Items
* insert item into inventory table
* update item inside inventory table
* delete item from inventory table
* retrieve a list of items by name and zipcode

# Purchasing
* insert list of items into an finalized order in the db

