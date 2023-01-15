Welcome to my Launchpad 2022 TC (technical challenge) solution! 

Before I describe to you the API I have in mind, there are a couple of assumptions I will make: 
* Every request to the API will have a JWT attached to it to identify the customer that is currently using the Launch-Pizza website. **More specifically I will assume that the JWT attached to every request will contain an encrypted customerID**. I will not describe the sign-in and sign-up feature since the TC document does not specify if I have to handle authentication or if another API will handle it. 
* If an API endpoint involves the storing of a data in some database, I will not specify the method of cleanup of said data if it becomes outdated since doing so is, I assume, outside the scope of the TC challenge. 

Now that the assumptions are out of the way, I will describe the endpoints needed to fulfill the basic requirements of the TC:

`GET /menu`

This API endpoint will return the set menu of Launch-Pizza restaurant

Example input: 

`{
}`

`POST /menu/{menuItemID}`

`GET /orders/{customerID}/{orderID}`

`POST /orders/{customerID}`

`PUT /orders/{customerID}/{orderID}`

`GET /receipts/{customerID}/{orderID}`

`POST /receipts/customerID`





