The API for this application can be divided into two main parts: users, and items, and their interactions are characterized by the following.

# Users
### register new user
addr2 does not have to be filled, so any request that does not fill in the addr2 will the string nil

example request:

`endpoint?function=ADD_USER&fname=Jane&lname=Doe&email=janedoe@email.com&password=aslsdlsi3@&addr1=1 New England Tech Blvd&addr2=nil&city=Warwick&state=RI&zipcode=12345`

example response:

on unsuccessful registration a -1 for user id is returned


```javascript
{
  "user_id": 123
}
```

***


### login as user 
example request:

`endpoint?function=LOGIN&username=test&password=test`

example response:

```javascript
{
   "success":"true"
}
```

***

### update user settings 

***

### retrieve a list of users by name and zip code
example request:

`endpoint?function=FIND_USER&search=test&zipcode=12345`

example response: 
```javascript
[
  {
    "db_id": "1",
    "name": "Salt",
    "desc": "Lorem Ipsum",
    "price": "$4.99",
    "quantity": "5",
    "imPath": "s3/bucket/img.jpg"
  },
   {
    "db_id": "2",
    "name": "Sugar",
    "desc": "Lorem Ipsum",
    "price": "$4.99",
    "quantity": "5",
    "imPath": "s3/bucket/img.jpg"
  },
  ...
]
```

***


# Items
### insert item into inventory table
***
### update item inside inventory table
***
### delete item from inventory table
***
### retrieve a list of items by name and zipcode
***

# Purchasing
### insert list of items into an finalized order in the db
***

