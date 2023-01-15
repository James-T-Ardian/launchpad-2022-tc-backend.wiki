Welcome to my submission for the launchpad 2023 technical challenge backend edition! 

Before I start creating the API to fulfill the basic functionality as describe in the TC docs (https://docs.google.com/document/d/1K7A-u-_9dRi-Yhkkof6Rb-m5vtvje6CkLzfeHnAVCsI/edit), I will make the following general assumptions: 
* There is an authentication function in the server that runs at the start of each request to the server which, if the customer making the request is successfully authenticated, will attach an encrypted customer ID to the request. This assumption will also free me from explaining where customer IDs come from when I do decide to use it as part of an API endpoint's input. 
* If an API endpoint includes the acceptance and storing of a user data in a database somewhere, I do not need to describe the cleanup of said data when it becomes outdated since it is outside the scope of the basic functionality described in the TC.

Now that the general assumptions are out of the way, I will start creating the API. The API endpoints will be grouped under the basic functionality the endpoints fulfill: 

1. "Must allow any customer to order a pizza from a set menu"
2. "Track the order status of the pizza"
3. "Be able to see a receipt for their order for up to one year"



