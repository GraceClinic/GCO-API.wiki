# Account Item_Phone API
This resource endpoint provides information concerning the authenticated user.  The endpoint is a proxy for manipulation of the [[Account Phone Model|Modules-Account-Item-Phone#properties]] maintained by the backend.  As such, it is for authenticated users only.  The proper "token" must be included as the value of the header parameter *Authorization* (see [[User_Login API|Modules-Account-User-Login]]).  The Account User API implements following HTTP actions:

>1. [[GET|Modules-Account-Item-Phone#get]]
>  * **Get Specific Phone**
>1. [[INDEX|Modules-Account-Item-Phone#index]]
>  * **Get Phone List**
>1. [[POST|Modules-Account-Item-Phone#post]]
>  * **Save Phone Record**
>1. [[DELETE|Modules-Account-Item-Phone#delete]]
>  * **Delete Phone Record**
>1. PUT
>  * Forbidden, update operation handled by POST action

As as software object, the Account Item_Phone model definition follows:

>* [[Properties|Modules-Account-Item-Phone#properties]] 
>  * physical attributes of the model
>* Methods 
>  * this model does not support any methods

## GET
The `GET` action follows the [[GET and DELETE Conventions|Home#get-and-delete-conventions]]). This request will result in the specific Phone object requested if it belongs to the current authenticated user, otherwise the *Error Response* results.
 
|  | Get Specific Phone |
| :---: | :--- |
| **URL**              | `/account/Item_Phone/:id` |
| **Method**           | GET |
| **Scope**            | [[Member|Architecture#authentication]] |
| **Request Headers**  | **Authorization:** \<valid token string\> |
| **URL Parameters**   | **Optional:**  `id=[integer]` - the primary key for the Account Item_Phone model 
| **Success Response** | [[Single Model Response|Common-Conventions#single-model-response]] containing array of [[Account Phone properties|Modules-Account-Item-Phone#properties]] | 
| **Error Response**   | **Code:** 401<br>**Content:**`{"message": "401 Not Authorized","error": 1}`  |
  
The possible message objects returned in the [[Single Model Response|Common-Conventions#single-model-response]] follows:

* **TODO:  List messages objects for frontend knowledge and usage**

### GET Example 1
**GET Action from authenticated API consumer**

*Request:*

    GET https://www.gracecliniconline.com/account/Item_Phone/4
    
*Response:*

    {
        "model": {
          "id": 4,
          "idUser": 3,
          "State": "Active",
          "ModifyDate": "2015-02-11 17:17:57",
          "CreateDate": "2014-12-22 14:27:06",
          "CreatedBy": 3,
          "ModifiedBy": 3,
          "Type": null,
          "idPhoneType": null,
          "CountryCode": null,
          "AreaCode": 555,
          "LocalNumber": 5551112,
          "Extension": null,
          "ReceiveAlerts": null
        },
        "error": 0
    }
    
### GET Example 2
**GET Action for Phone object not owned by user**

*Request:*

    GET https://www.gracecliniconline.com/account/Item_Phone/54
    
*Response:*

    {
      "message": "401 Not Authorized",
      "error": 1
    }
    
## INDEX
The `INDEX` action follows the [[GET and DELETE Conventions|Home#get-and-delete-conventions]]).  This request will result in a list of Phone objects for the authenticated user dictated by the token in the header's Authorization parameter.

|  | Get Phone List |
| :---: | :--- |
| **URL**              | `/account/Item_Phone` |
| **Method**           | GET |
| **Scope**            | [[Member|Architecture#authentication]] |
| **Request Headers**  | **Authorization:** \<valid token string\> |
| **Success Response** | [[Multiple Model Response|Common-Conventions#multiple-model-response]] containing array of [[Account Phone properties|Modules-Account-Item-Phone#properties]] | 
| **Error Response**   | **Code:** 401<br>**Content:**`{"message": "401 Not Authorized","error": 1}`  |
 
### INDEX Example
**INDEX Action from authenticated API consumer**

*Request:*

    GET https://www.gracecliniconline.com/account/Item_Phone
    
*Response:*

    {
      "models": [
        {
          "id": 2,
          "idUser": 3,
          "State": "Active",
          "ModifyDate": "2014-10-07 9:13:02",
          "CreateDate": "2014-10-07 9:13:02",
          "CreatedBy": 3,
          "ModifiedBy": 3,
          "Type": null,
          "idPhoneType": null,
          "CountryCode": null,
          "AreaCode": 555,
          "LocalNumber": 5552222,
          "Extension": null,
          "ReceiveAlerts": null
        },
        {
          "id": 4,
          "idUser": 3,
          "State": "Active",
          "ModifyDate": "2015-02-11 17:17:57",
          "CreateDate": "2014-12-22 14:27:06",
          "CreatedBy": 3,
          "ModifiedBy": 3,
          "Type": null,
          "idPhoneType": null,
          "CountryCode": null,
          "AreaCode": 555,
          "LocalNumber": 5551112,
          "Extension": null,
          "ReceiveAlerts": null
        }
      ],
      "error": 0
    }
    
***

### POST
Implemented per [[POST and PUT Conventions|Home#post-and-put-conventions]]

|                      | Save Phone Record |
| :---:                | :--- |
| **URL**              | `/account/Item_Phone/:id` 
| **Method**           | POST |
| **URL Parameters**   | **Optional:**  `id=[integer]` - the primary key for the Account Item_Phone model to save
| **Request Headers**  | **Authorization:** \<valid token string\> 
| **Request Body**     | `{"model":<<JSON string representing Item_Phone model>>}` (see [[Item_Phone Properties|Modules-Account-Item-Phone#properties]])
| **Success Response** | [[Single Model Response|Common-Conventions#single-model-response]] containing [[Account User properties|Modules-Account-Item-Phone#properties]]  
| **Error Response**   | **Code:** 401<br>**Content:**`{"message": "401 Not Authorized","error": 1}` 

### POST Example 1
**POST Action from authenticated API consumer with existing record**

*Request:*

    POST https://www.gracecliniconline.com/account/Item_Phone/3
  
*Request Body:*

     {
        "model": {
          "id": 4,
          "idUser": 3,
          "AreaCode": 555,
          "LocalNumber": 5551111,
          "Extension": null,
          "ReceiveAlerts": null
        }
    }
        
*Response:*

    {
        "error":0,
        "message":"Phone record saved!"
    }
    
### POST Example 2
**POST Action from authenticated API consumer for new record**

*Request:*

    POST https://www.gracecliniconline.com/account/Item_Phone
  
*Request Body:*

     {
        "model": {
          "idUser": 3,
          "AreaCode": 555,
          "LocalNumber": 5553333
        }
    }
        
*Response:*

    {
        "error":0,
        "message":"New phone record created!"
    }
    
***

### DELETE
Deactivates user account and all associated records.  This does not result any deletion of any records from the database.  It merely flags the user account as inactive.  The id is not required, the action always applies to the authenticated user.

|                      | Delete Phone Record |
| :---:                | :--- |
| **URL**              | `/account/Item_Phone/:id` 
| **Method**           | POST |
| **URL Parameters**   | `id=[integer]` - the primary key for the Account_User model 
| **Request Headers**  | **Authorization:** \<valid token string\> 
| **Success Response** | {<br>"error":`integer`,<br> "message":`string|string[]`<br>}
| **Error Response**   | **Code:** 401<br>**Content:**`{"message": "401 Not Authorized","error": 1}` 

### Example
**DELETE Action from authenticated API consumer**

*Request:*

    DELETE https://www.gracecliniconline.com/account/Item_Phone/3
        
*Response:*

    {
        "error":0,
        "message":"Phone record deleted!"
    }
    
***

# Model Definition
This API is a resource endpoint serving the Item_Phone model as controlled by the backend.  The following describes that model.

## Properties

>* **id** `integer`
>  * Primary key for phone record as stored in data source
>* **idUser** `integer`
>  * Primary key for user id as stored in data source
>  * POST request does not require this parameter since it always derives from session information
>* **ReceiveAlerts** `boolean`
>  * flags if phone number can receive text alerts
>* **Type** `object[]`
>  * Array of phone type objects.  Each type object formatted as follows:  {"idPhoneType":`integer`,"Name":`string`}.  The "idPhoneType" parameter is the primary key for the phone type record.  The "Name" parameter is the name of the phone types.  Allows for population of a selection list.
>  * DO NOT send in POST request, property not settable
>* **idPhoneType** `integer`
>  * Phone type for this record as one of the available idPhoneTypes in the "Type" list
>* **CountryCode** `integer`
>* Country code portion of phone number
>* **AreaCode** `integer`
>* Country code portion of phone number
>* **LocalNumber** `integer`
>* Local portion of phone number
>* **Extension** `integer`
>* Any extension information attached to the phone number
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
>  * DO NOT send in POST request, property not settable
>* **ModifiedBy** `integer`