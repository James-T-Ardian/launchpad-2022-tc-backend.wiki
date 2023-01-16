## Assumptions 
* Every request object will have a valid JWT attached to it to identify the customer that is currently using the Launch-Pizza website. **More specifically I will assume that the JWT attached to every request object will contain a valid encrypted** `customerID`. I will not describe the sign-in and sign-up feature as well as the method of encryption used for the `customerID` in the JWT since the TC document does not specify if I have to handle authentication or if an upstream service will handle it. 
* If an API endpoint involves the storing of a data in some database, I will not specify the method of cleanup of said data if it becomes outdated since doing so is, I assume, outside the scope of the TC challenge. 

## Middlewares 
There will be generic middlewares in the API that runs at the start of requests that will handle the likes of CORS, etc. But I will not describe them in detail as it will be outside the scope of the TC.

However, there is one custom middleware (custom as in that it will need to be created if we do implement the API in code) the API will need that I deem necessary to describe in this case. This custom middleware will run at the start of every request and it will decrypt the JWT attached to the request and subsequently decrypt the `customerID` attached to the JWT. The unencrypted `customerID` will then be attached to the request object under the name `unencryptedCustomerID`.

## Endpoints to fulfill basic requirements 

### `GET /menu`

Description: this API endpoint will return the set menu of Launch-Pizza restaurant, presumably stored in a local file in each API server or in a database somewhere.

Purpose: this endpoint is to be used to obtain the menu of Launch-Pizza to be given to the customer

Example output request body: 
```javascript
{ 
  "menu": [
    {
      "menuItemID": "123e4567-e89b-12d3-a456-426614174000", // string
      "name": "Better Than Mercante's", // string
      "price": 18.5, // float
      "description" : "this pizza has cheese" // string
    },
    {
      "menuItemID": "123e4567-e89b-12d3-a456-426614174001", // string
      "name": "Slightly Better Than Mercante's", // string
      "price": 17.5, // float
      "description" : "this pizza has a bit of cheese" // string
    }
  ]
}
```

### `GET /menu/{menuItemID}`

Description: this API endpoint will return the information of only the menu item whose id is equal to `menuItemID` (from path).

The API will return a 404 if:

* the menu item whose id is equal to `menuItemID` is nonexistent

Purpose: to be used by the controller that handles POST requests to /orders endpoint

Example output request body: 
```javascript
{ 
  {
    "menuItemID": "123e4567-e89b-12d3-a456-426614174000", // string
    "menuName": "Better Than Mercante's", // string
    "menuPrice": 18.5, // float
    "menuDescription" : "this pizza has cheese" // string
  }
}
```

### `GET /orders/{orderID}`

Description: this API endpoint will return the details of an order identified by `orderID` (from path) for the customer identified by `unencryptedCustomerID` (from request object). The data of the order will be obtained from a database somewhere.

The API will return a 403 if:
* `unencryptedCustomerID` is not in the request object

The API will return a 404 if: 
* the order with `orderID` is nonexistent 
* the order with `orderID` corresponds to a customer different than the one identified by `unencryptedCustomerID`
* the order's `orderFinishDateUTC` is set (which means the order has been finished) and the current date is more than 1 year in the future compared to `orderFinishDateUTC`

Purpose: to either track orders when the order is in progress or to act as receipts if the the order has finished

Example output request body: 
```javascript
{ 
  "orderID": "393e8989-abc1-12d5-bb67-4266141740123", // string
  "menuItemID": "123e4567-e89b-12d3-a456-426614174000", // string
  "menuName": "Better Than Mercante's" // string
  "menuPrice": 18.5, // float
  "orderCreationDateUTC": "Fri, 02 Feb 1996 03:04:05 GMT", // UTC time string
  "orderFinishDateUTC": "", // UTC time string or empty string if order has not finished yet
  "orderStatus": "ONGOING", // one of the following strings {"ONGOING", "FINISHED"}

}
```

### `POST /orders`

Description: this API endpoint is used to add orders for a customer identified by `unencryptedCustomerID` (from request object). A request body with `menuItemID` as one of it's fields is required. `menuItemID` from the request body will then be used to do a GET request to /menu/{menuItemID} endpoint to get information on the menu item ordered. Afterwards, it will use the menu item information obtained, alongside other information that can be acquired using code (like dates or a unique `orderID` for example), to construct an object of information about the order (similar to example output of a GET request to /orders/{orderID}) which will be stored in a database somewhere.  

The API will return a 400 if:
* `menuItemID` is missing from request body

The API will return a 403 if:
* `unencryptedCustomerID` is missing from request object

The API will return a 500 if:
* the GET request to /menu/{menuItemID} endpoint fails

Purpose: to allow a customer to place an order

Example input request body: 
```javascript
{ 
  "menuItemID": "123e4567-e89b-12d3-a456-426614174000" // string
}
```
Example output request body: 
```javascript
{ 
  "message": "order has been successfully created" // string
}
```

### `PATCH /orders/{orderID}`

Description: this API endpoint is used to change the information of an order identified by `orderID` (from path) for the customer identified by `unencryptedCustomerID` (from request object). A request body filled with patch operations following [JSON Patch format](https://en.wikipedia.org/wiki/JSON_Patch) is required. Only `orderStatus`, `menuName` and `menuPrice` fields in an order object (see example output of a GET request to /orders/{orderID}) can be changed and no new fields can be added. If `orderStatus` is changed from "ONGOING" to "FINISHED" then `orderFinishDateUTC` will be set automatically to the date when change is made. An order that has the field `orderStatus` with the value "FINISHED" will not be able to be patched. 

The API will return a 400 if:
* request body does not include patch operation(s) or one of the patch operations is invalid (trying to add a new field, trying to replace a field value to one of a different type, etc.)

The API will return a 403 if:
* `unencryptedCustomerID` is missing from request object
* one of the patch operation tries to change fields other than `orderStatus`, `menuName` and `menuPrice`
* order has `orderStatus` field equal to "FINISHED"

The API will return a 404 if: 
* the order with `orderID` is nonexistent 
* the order with `orderID` corresponds to a customer different than the one identified by `unencryptedCustomerID`

Purpose: To change order details before the order is finished or to set an order as officially finished

Example input request body: 
```javascript
{ 
  "operations": [
    { "op": "replace", "path": "/orderStatus", "value": "FINISHED" } \\ see https://en.wikipedia.org/wiki/JSON_Patch
  ]
}
```
Example output request body: 
```javascript
{ 
  "message": "order has been successfully patched" // string
}
```

## Error handling
If an API returns a 4xx or 5xx error then the example output request body will be:
```javascript
{ 
  "message": "some error message" // string
}
```


