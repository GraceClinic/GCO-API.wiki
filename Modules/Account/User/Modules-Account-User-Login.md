# Account_User_Login API
This resource endpoint provides information concerning the authenticated user.  As such, it is for authenticated users only.  The proper "token" must be included as the value of the header parameter "Authentication" (see [[User_Login|Account-User-Login]]).

## INDEX
NOT ALLOWED
    
***

## GET
NOT ALLOWED 

***

## POST
Execute login per Request Body JSON object
>- **Url:**
/account/User_Login
>- **Request Body:**  
  {
    <br>"model":\<JSON Representation of Account_User model\><br>
  }
>- **Method:** POST
>- **Response Body:** [[Single Model Response|API#single-model-response]] of the updated Email_Model or [[Error Message Response|API#message-mesponse]]

***

## DELETE
>- **Url:** /account/Item_Email/:id
>- **Parameter:**  
  id - Primary key for the model to delete
>- **Method:** DELETE
>- **Return:** [[Message Response|API#message-mesponse]] of 'Success' or  an [[Error Message Response|API#message-mesponse]]
