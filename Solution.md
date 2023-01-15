## Assumptions 
* Every request object have a JWT attached to it to identify the customer that is currently using the Launch-Pizza website. **More specifically I will assume that the JWT attached to every request object will contain an encrypted** `customerID`. I will not describe the sign-in and sign-up feature as well as the method of encryption used for the `customerID` in the JWT since the TC document does not specify if I have to handle authentication or if an upstream service will handle it. 
* If an API endpoint involves the storing of a data in some database, I will not specify the method of cleanup of said data if it becomes outdated since doing so is, I assume, outside the scope of the TC challenge. 

## Middlewares 
There will be generic middlewares in the API that runs at the start of requests that will handle the likes of CORS, etc. But I will not describe them in detail as it will be outside the scope of the TC.

However there is one custom middleware (custom as in that it will need to be created if we do implement the API in code) the API will need that I deem necessary to describe in this case. This custom middleware will run at the start of every request and it will decrypt the JWT attached to the request and subsequently decrypt the `customerID` attached to the JWT. This unencrypted `customerID` will then be attached to the request object under the name `unencryptedCustomerID`. If the JWT does not contain this encrypted `customerID` then the middleware will throw a 403 error and stop the request from advancing further. 

## Endpoints to fulfill basic requirements 

`GET /menu`

This API endpoint will return the set menu of Launch-Pizza restaurant, presumably stored in a local file in each API server or in a database somewhere. It requires no input in the request body. 

Example output: 
```javascript
{ 
  "menu": [
    {
      "menuItemID": 123 
      "name": "Better Than Mercante's"
      "price": 18.5
      "description" : "this pizza has cheese"
    }
  ]
}
```

`GET /orders/{orderID}`

This API endpoint will return the status of an order identified by `orderID` (from path) for the customer identified by `unencryptedCustomerID` (from request object). The data of the status of the order will be obtained from a database somewhere. If the order with `orderID` is nonexistent, if the customer with `unencryptedCustomerID` is nonexistent or if the order corresponds to a customer different than the one identified by `unencryptedCustomerID`, then the API will return a 404 error. This API endpoint requires no input from the request body. 

Example output: 
```javascript
{ 
  "orderID": 123
  "menuItemID": 123
  "status": "IN PROGRESS" 
}
```


`POST /orders`


`PUT /orders/{orderID}`



`GET /receipts/{customerID}/{orderID}`



`POST /receipts/customerID`







