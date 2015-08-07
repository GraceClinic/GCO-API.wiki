# Account Item_Email API
This resource endpoint provides information concerning the authenticated user.  The endpoint is a proxy for manipulation of the [[Account Email Model|Modules-Account-Item-Email#properties]] maintained by the backend.  As such, it is for authenticated users only.  The proper "token" must be included as the value of the header parameter *Authorization* (see [[User_Login API|Modules-Account-User-Login]]).  The Account User API implements following HTTP actions:

>1. [[GET|Modules-Account-Item-Email#get]]
>  * **Get Specific Email**
>1. [[INDEX|Modules-Account-Item-Email#index]]
>  * **Get Email List**
>1. [[POST|Modules-Account-Item-Email#post]]
>  * **Save Email Record**
>1. [[DELETE|Modules-Account-Item-Email#delete]]
>  * **Delete Email Record**
>1. PUT
>  * Forbidden, update operation handled by POST action

As as software object, the Account Item_Email model definition follows:

>* [[Properties|Modules-Account-Item-Email#properties]] 
>  * physical attributes of the model
>* Methods 
>  * this model does not support any methods

## GET
The `GET` action follows the [[GET and DELETE Conventions|Home#get-and-delete-conventions]]). This request will result in the specific email object requested if it belongs to the current authenticated user, otherwise the *Error Response* results.
 
|  | Get Specific Email |
| :---: | :--- |
| **URL**              | `/account/Item_Email/:id` |
| **Method**           | GET |
| **Scope**            | [[Member|Architecture#authentication]] |
| **Request Headers**  | **Authorization:** \<valid token string\> |
| **URL Parameters**   | **Optional:**  `id=[integer]` - the primary key for the Account Item_Email model 
| **Success Response** | [[Single Model Response|Common-Conventions#single-model-response]] containing array of [[Account Item_Email properties|Modules-Account-Item-Email#properties]] | 
| **Error Response**   | **Code:** 401<br>**Content:**`{"message": "401 Not Authorized","error": 1}`  |
  
The possible message objects returned in the [[Single Model Response|Common-Conventions#single-model-response]] follows:

* **TODO:  List messages objects for frontend knowledge and usage**

### GET Example 1
**GET Action from authenticated API consumer**

*Request:*

    GET https://www.gracecliniconline.com/account/Item_Email/3
    
*Response:*

    {
        "model": {
          "id": 3,
          "idUser": 3,
          "State": "Active",
          "ModifyDate": "2014-10-08 11:36:32",
          "CreateDate": "2014-10-08 11:36:32",
          "CreatedBy": 3,
          "ModifiedBy": 3,
          "Address": "jtest@ghs.com",
          "IsActivated": 1,
          "IsLogin": 1,
          "ReceiveAlerts": 1
        },
        "error": 0
    }
    
### GET Example 2
**GET Action for email object not owned by user**

*Request:*

    GET https://www.gracecliniconline.com/account/Item_Email/54
    
*Response:*

    {
      "message": "401 Not Authorized",
      "error": 1
    }
    
## INDEX
The `INDEX` action follows the [[GET and DELETE Conventions|Home#get-and-delete-conventions]]).  This request will result in a list of email objects for the authenticated user dictated by the token in the header's Authorization parameter.

|  | Get Email List |
| :---: | :--- |
| **URL**              | `/account/Item_Email` |
| **Method**           | GET |
| **Scope**            | [[Member|Architecture#authentication]] |
| **Request Headers**  | **Authorization:** \<valid token string\> |
| **Success Response** | [[Multiple Model Response|Common-Conventions#multiple-model-response]] containing array of [[Account Item_Email properties|Modules-Account-Item-Email#properties]] | 
| **Error Response**   | **Code:** 401<br>**Content:**`{"message": "401 Not Authorized","error": 1}`  |
 
### INDEX Example 1
**INDEX Action from authenticated API consumer**

*Request:*

    GET https://www.gracecliniconline.com/account/Item_Email
    
*Response:*

    {
      "models": [
        {
          "id": 1,
          "idUser": 3,
          "State": "Active",
          "ModifyDate": "2014-10-07 9:13:02",
          "CreateDate": "2014-10-07 9:13:02",
          "CreatedBy": 3,
          "ModifiedBy": 3,
          "Address": "jtest@google.com",
          "IsActivated": 1,
          "IsLogin": 0,
          "ReceiveAlerts": 0
        },
        {
          "id": 3,
          "idUser": 3,
          "State": "Active",
          "ModifyDate": "2014-10-08 11:36:32",
          "CreateDate": "2014-10-08 11:36:32",
          "CreatedBy": 3,
          "ModifiedBy": 3,
          "Address": "jtest@ghs.com",
          "IsActivated": 1,
          "IsLogin": 1,
          "ReceiveAlerts": 1
        }
      ],
      "error": 0
    }
    
***

### POST
Implemented per [[POST and PUT Conventions|Home#post-and-put-conventions]]

|                      | Save Email Record |
| :---:                | :--- |
| **URL**              | `/account/Item_Email/:id` 
| **Method**           | POST |
| **URL Parameters**   | **Optional:**  `id=[integer]` - the primary key for the Account Item_Email model to save
| **Request Headers**  | **Authorization:** \<valid token string\> 
| **Request Body**     | `{"model":<<JSON string representing Item_Email model>>}` (see [[Item_Email Properties|Modules-Account-Item-Email#properties]])
| **Success Response** | [[Single Model Response|Common-Conventions#single-model-response]] containing [[Account Item_Email properties|Modules-Account-Item-Email#properties]]  
| **Error Response**   | **Code:** 401<br>**Content:**`{"message": "401 Not Authorized","error": 1}` 

### POST Example 1
**POST Action from authenticated API consumer with existing record**

*Request:*

    POST https://www.gracecliniconline.com/account/Item_Email/3
  
*Request Body:*

     {
        "model": {
          "id": 3,
          "idUser": 3,
          "Address": "jtest2@ghs.com",
          "IsLogin": 1,
          "ReceiveAlerts": 1
        }
    }
        
*Response:*

    {
        "error":0,
        "message":"Email save successful!"
    }
    
### POST Example 2
**POST Action from authenticated API consumer for new record**

*Request:*

    POST https://www.gracecliniconline.com/account/Item_Email
  
*Request Body:*

     {
        "model": {
          "Address": "jtest3@ghs.com",
          "IsLogin": 0,
          "ReceiveAlerts": 1
        }
    }
        
*Response:*

    {
        "error":0,
        "message":"New email record created!"
    }
    
***

### DELETE
Deactivates user account and all associated records.  This does not result any deletion of any records from the database.  It merely flags the user account as inactive.  The id is not required, the action always applies to the authenticated user.

|                      | Delete Email Record |
| :---:                | :--- |
| **URL**              | `/account/Item_Email/:id` 
| **Method**           | POST |
| **URL Parameters**   | `id=[integer]` - the primary key for the Account_User model 
| **Request Headers**  | **Authorization:** \<valid token string\> 
| **Success Response** | {<br>"error":`integer`,<br> "message":`string|string[]`<br>}
| **Error Response**   | **Code:** 401<br>**Content:**`{"message": "401 Not Authorized","error": 1}` 

### Example
**DELETE Action from authenticated API consumer**

*Request:*

    DELETE https://www.gracecliniconline.com/account/Item_Email/3
        
*Response:*

    {
        "error":0,
        "message":"Email deleted!"
    }
    
***

# Model Definition
This API is a resource endpoint serving the Item_Email model as controlled by the backend.  The following describes that model.

## Properties

>* **id** `integer`
>  * Primary key for email record as stored in data source
>* **idUser** `integer`
>  * Primary key for user id as stored in data source
>  * POST request does not require this parameter since it always derives from session information
>* **Address** "`string`
>  * email address
>* **IsActivated** `boolean`
>  * flags if email address is activated by user (verified with email receipt)
>  * DO NOT send in POST request, property not settable
>* **IsLogin** `boolean`
>  * flags if email is user's logon email (used for authentication in lieu of UserName)
>* **ReceiveAlerts** `boolean`
>  * flags if email can receive alerts
>* **State** `string`
>  * Identifies state of email as one of the class constants:  "Active" or "Deleted"
>  * DO NOT send in POST request, property not settable
>* **ModifyDate** `datetime`
>  * Date/time when email record last modified
>  * DO NOT send in POST request, property not settable
>* **CreateDate** `datetime`
>  * Date/time when email record last modified
>  * DO NOT send in POST request, property not settable
>* **CreatedBy** `integer`
>  * Id for user who created record
>  * DO NOT send in POST request, property not settable
>* **ModifiedBy** `integer`
>  * Id for user who modified record
>  * DO NOT send in POST request, property not settable

