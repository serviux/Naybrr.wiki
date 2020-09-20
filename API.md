The API for this application can be divided into two main parts: users, and items, and their interactions are characterized by the following.

# Users
### register new user
addr2 does not have to be filled, so any request that does not fill in the addr2 will the string nil

example request:

https://naybrr.herokuapp.com/new?function=new_user&username=JDoe&email=janedoe@email.com&password=aslsdlsi3@&line1=1%20New%20England%20Tech%20Blvd&line2=&city=Warwick&state=RI&zip=12345

example response:

on unsuccessful registration a -1 for accountid is returned


```javascript
{
  "accountid": 123
}
```

***


### login as user 
example request:

https://naybrr.herokuapp.com/login?function=login&username=test&password=1234

example response:

on unsuccessful login a -1 for accountid is returned

```javascript
{
   "accountid": 123
}
```

***

### update user settings 

https://naybrr.herokuapp.com/update?function=update_user&usernameJDoe&email=janedoe@email.com&password=aslsdlsi3@&line1=1%20New%20England%20Tech%20Blvd&line2=&city=Warwick&state=RI&zip=12345

```javascript
{
    "success":"true"
}
```

***

### retrieve a list of users by name and zip code
example request:

https://naybrr.herokuapp.com/find?function=find&search=jdoe&zip=12345&accountId=16

```javascript
[
  {
    "accountid": 123,
    "username": "test"
  },
  {
    "accountid": 1234,
    "username": "user1"
  },
  {
    "accountid": 232,
    "username": "test1"
  },
  {
    "accountid": 213,
    "username": "josh"
  }
]
```
***


### find user info
https://naybrr.herokuapp.com/info?function=user_info&accountId=3


```javascript
[
  {
    "username": "test",
    "accountid": 1,
    "line1": "3 Main Street",
    "line2": "Apt 1",
    "city": "Providence",
    "state": "RI"
    "zip": "04050"
  }
]
```


***

### retrieve a list of users by zip code
example request:

https://naybrr.herokuapp.com/nearby?function=find_user&zip=12345

```javascript
[
  {
    "accountid": 123,
    "username": "test"
  },
  {
    "accountid": 1234,
    "username": "user1"
  },
  {
    "accountid": 232,
    "username": "test1"
  },
  {
    "accountid": 213,
    "username": "josh"
  }
]
```


***


### find user inventory
https://naybrr.herokuapp.com/neighbor?function=neighbor&accountId=3


```javascript
[
  {
    "itemid": "1",
    "itemname": "Salt",
    "description": "Lorem Ipsum",
    "price": "$4.99",
    "quantity": "5",
    "imagepath": "s3/bucket/img.jpg"
  },
   {
    "itemid": "2",
    "itemname": "Sugar",
    "description": "Lorem Ipsum",
    "price": "$4.99",
    "quantity": "5",
    "imagePath": "s3/bucket/img.jpg"
  },
  ...
]
```

# Items
### insert item into inventory table

example request: 


https://naybrr.herokuapp.com/newItem?function=add_item&accountId=3&itemName=Candy&Price=5.50&quantity=4&imgPath=s3:/img&description=chocolate%20candy

example response
```javascript
{
    "itemid":123
    "accountid":1
}
```
***
### update item inside inventory table

example request:

https://naybrr.herokuapp.com/updateItem?function=update_item&itemId=9&accountId=3&itemName=Salt&Price=4.99&quantity=7&imgPath=s3:/img&description=lorem%20ipsum

```javascript

{
    "success":"true"
}
```

***
### delete item from inventory table
example request:

https://naybrr.herokuapp.com/delete?function=delete_item&itemId=1

example response

```javascript
{
  "success":"true"
}
```
***

### find singular item
example request:

https://naybrr.herokuapp.com/item?function=find_item&itemId=4

example response:


```javascript
  {
    "itemid": "1",
    "itemname": "Salt",
    "description": "Lorem Ipsum",
    "price": "$4.99",
    "quantity": "5",
    "imagepath": "s3/bucket/img.jpg"
  }
```
***
### find zipcode by account
example request:

https://naybrr.herokuapp.com/zipcode?function=find_zip&accountId=6

example response:


```javascript
  {
    "zip": "02201"
  }
```
***

### retrieve a list of items by name and zipcode

https://naybrr.herokuapp.com/search?function=search_item&accountId=6&search=sugar&zip=02201

example response: 

```javascript
[
  {
    "itemid": "1",
    "itemname": "Salt",
    "description": "Lorem Ipsum",
    "price": "$4.99",
    "quantity": "5",
    "imagepath": "s3/bucket/img.jpg"
  },
   {
    "itemid": "2",
    "itemname": "Sugar",
    "description": "Lorem Ipsum",
    "price": "$4.99",
    "quantity": "5",
    "imagePath": "s3/bucket/img.jpg"
  },
  ...
]
```
***

# Purchasing
### insert item into an order for purchase.
***


https://naybrr.herokuapp.com/order?function=order_item&itemId=9&accountId=3&quantity=1

```javascript
  {
    "orderid": 2,
    "accountid": "16" (Seller account)
    "quantity": "1"
  }
```
### Checking order info.
***


https://naybrr.herokuapp.com/status?function=order_info&orderId=6

```javascript
  {
    "orderid": 8,
    "itemid": "9"
    "itemname": "Salt"
    "quantity": 1,
    "price": 2.50,
    "accountid": 2, (this is the seller account)
    "dateordered": 2020-09-18
  }
```