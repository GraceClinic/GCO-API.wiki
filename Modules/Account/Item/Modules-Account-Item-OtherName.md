# Account Item_OtherName API
This resource endpoint provides other names associated with the authenticated user.  This may be nicknames, middle names, maiden names, and the like.  The endpoint is a proxy for manipulation of the [[Account Address Model|Modules-Account-Item_OtherName#properties]] maintained by the backend.  As such, it is for authenticated users only.  The proper "token" must be included as the value of the header parameter *Authorization* (see [[User_Login API|Modules-Account-User-Login]]).  The Account User API implements following HTTP actions:

>1. [[GET|Modules-Account-Item_OtherName#get]]
>  * **Get Specific OtherName Record**
>1. [[INDEX|Modules-Account-Item_OtherName#index]]
>  * **Get OtherName List**
>1. [[POST|Modules-Account-Item_OtherName#post]]
>  * **Save OtherName Record**
>1. [[DELETE|Modules-Account-Item_OtherName#delete]]
>  * **Delete OtherName Record**
>1. PUT
>  * Forbidden, update operation handled by POST action

As as software object, the Account Item_OtherName model definition follows:

>* [[Properties|Modules-Account-Item_OtherName#properties]] 
>  * physical attributes of the model
>* Methods 
>  * this model does not support any methods

## GET
The `GET` action follows the [[GET and DELETE Conventions|Home#get-and-delete-conventions]]). This request will result in the specific OtherName object requested if it belongs to the current authenticated user, otherwise the *Error Response* results.
 
|  | Get Specific Address |
| :---: | :--- |
| **URL**              | `/account/Item_OtherName/:id` |
| **Method**           | GET |
| **Scope**            | [[Member|Architecture#authentication]] |
| **Request Headers**  | **Authorization:** \<valid token string\> |
| **URL Parameters**   | **Optional:**  `id=[integer]` - the primary key for the Account Item_OtherName model 
| **Success Response** | [[Single Model Response|Common-Conventions#single-model-response]] containing array of [[Account Address properties|Modules-Account-Item_OtherName#properties]] | 
| **Error Response**   | **Code:** 401<br>**Content:**`{"message": "401 Not Authorized","error": 1}`  |
  
The possible message objects returned in the [[Single Model Response|Common-Conventions#single-model-response]] follows:

* **TODO:  List messages objects for frontend knowledge and usage**

### GET Example 1
**GET Action from authenticated API consumer for valid OtherName record**

*Request:*

    GET https://www.gracecliniconline.com/account/Item_OtherName/7
    
*Response:*

    {
        "model": {
            TODO: define model
        },
        "error": 0
    }
    
### GET Example 2
**GET Action from authenticated API consumer for invalid address**

*Request:*

    GET https://www.gracecliniconline.com/account/Item_OtherName/98
    
*Response:*

    {
      "message": "401 Not Authorized",
      "error": 1
    }
    
## INDEX
The `INDEX` action follows the [[GET and DELETE Conventions|Home#get-and-delete-conventions]]).  This request will result in a list of all OtherName objects for the authenticated user dictated by the token in the header's Authorization parameter.

|  | Get Address List |
| :---: | :--- |
| **URL**              | `/account/Item_OtherName` |
| **Method**           | GET |
| **Scope**            | [[Member|Architecture#authentication]] |
| **Request Headers**  | **Authorization:** \<valid token string\> |
| **Success Response** | [[Multiple Model Response|Common-Conventions#multiple-model-response]] containing array of [[Account Address properties|Modules-Account-Item_OtherName#properties]] | 
| **Error Response**   | **Code:** 401<br>**Content:**`{"message": "401 Not Authorized","error": 1}`  |
 
### INDEX Example
**INDEX Action from authenticated API consumer**

*Request:*

    GET https://www.gracecliniconline.com/account/Item_OtherName
    
*Response:*

    {
      "models": [
        {
            TODO: define model
        }
      ],
      "error": 0
    }
    
***

### POST
Implemented per [[POST and PUT Conventions|Home#post-and-put-conventions]]

|                      | Save Address Record |
| :---:                | :--- |
| **URL**              | `/account/Item_OtherName/:id` 
| **Method**           | POST |
| **URL Parameters**   | **Optional:**  `id=[integer]` - the primary key for the Account Item_OtherName model to save
| **Request Headers**  | **Authorization:** \<valid token string\> 
| **Request Body**     | `{"model":<<JSON string representing Item_OtherName model>>}` (see [[Item_OtherName Properties|Modules-Account-Item_OtherName#properties]])
| **Success Response** | [[Single Model Response|Common-Conventions#single-model-response]] containing [[Account User properties|Modules-Account-Item_OtherName#properties]]  
| **Error Response**   | **Code:** 401<br>**Content:**`{"message": "401 Not Authorized","error": 1}` 

### POST Example 1
**POST Action from authenticated API consumer with existing record**

*Request:*

    POST https://www.gracecliniconline.com/account/Item_OtherName
  
*Request Body:*

     {
        "model": {
            TODO: define model
        }
    }
        
*Response:*

    {
        "error":0,
        "message":"Other name record saved!"
    }
    
### POST Example 2
**POST Action from authenticated API consumer for new record**

*Request:*

    POST https://www.gracecliniconline.com/account/Item_OtherName
  
*Request Body:*

     {
        "model": {
            TODO: define model
        }
    }
        
*Response:*

    {
        "error":0,
        "message":"New other name record created!"
    }
    
***

### DELETE
This does not result any deletion of any records from the database.  It merely flags the record "State" property as "Deleted".  The id is not required, the action always applies to the authenticated user.

|                      | Delete Address Record |
| :---:                | :--- |
| **URL**              | `/account/Item_OtherName/:id` 
| **Method**           | POST |
| **URL Parameters**   | `id=[integer]` - the primary key for the Account_User model 
| **Request Headers**  | **Authorization:** \<valid token string\> 
| **Success Response** | {<br>"error":`integer`,<br> "message":`string|string[]`<br>}
| **Error Response**   | **Code:** 401<br>**Content:**`{"message": "401 Not Authorized","error": 1}` 

### Example
**DELETE Action from authenticated API consumer**

*Request:*

    DELETE https://www.gracecliniconline.com/account/Item_OtherName/4
        
*Response:*

    {
        "error":0,
        "message":"Record deleted!"
    }
    
***

# Model Definition
This API is a resource endpoint serving the Item_OtherName model as controlled by the backend.  The following describes that model.

## Properties
TODO: Define model properties.

>* **id** `integer`
>  * Primary key for record as stored in data source
>* **idUser** `integer`
>  * Primary key for user id as stored in data source
>  * POST request does not require this parameter since it always derives from session information
>* **State** `string`
>  * Identifies state of record as one of the class constants:  "Active" or "Deleted"
>  * DO NOT send in POST request, property not settable
>* **ModifyDate** `datetime`
>  * Date/time when record last modified
>  * DO NOT send in POST request, property not settable
>* **CreateDate** `datetime`
>  * Date/time when record created
>  * DO NOT send in POST request, property not settable
>* **CreatedBy** `integer`
>  * Id for user who created record
>  * DO NOT send in POST request, property not settable
>* **ModifiedBy** `integer`
>  * Id for user who modified record
>  * DO NOT send in POST request, property not settable
