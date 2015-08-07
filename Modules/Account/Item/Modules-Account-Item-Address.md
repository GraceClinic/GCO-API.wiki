# Account Item_Address API
This resource endpoint provides address information associated with the authenticated user.  The endpoint is a proxy for manipulation of the [[Account Address Model|Modules-Account-Item_Address#properties]] maintained by the backend.  As such, it is for authenticated users only.  The proper "token" must be included as the value of the header parameter *Authorization* (see [[User_Login API|Modules-Account-User-Login]]).  The Account User API implements following HTTP actions:

>1. [[GET|Modules-Account-Item_Address#get]]
>  * **Get Specific Address**
>1. [[INDEX|Modules-Account-Item_Address#index]]
>  * **Get Address List**
>1. [[POST|Modules-Account-Item_Address#post]]
>  * **Save Address Record**
>1. [[DELETE|Modules-Account-Item_Address#delete]]
>  * **Delete Address Record**
>1. PUT
>  * Forbidden, update operation handled by POST action

As as software object, the Account Item_Address model definition follows:

>* [[Properties|Modules-Account-Item_Address#properties]] 
>  * physical attributes of the model
>* Methods 
>  * this model does not support any methods

## GET
The `GET` action follows the [[GET and DELETE Conventions|Home#get-and-delete-conventions]]). This request will result in the specific Address object requested if it belongs to the current authenticated user, otherwise the *Error Response* results.
 
|  | Get Specific Address |
| :---: | :--- |
| **URL**              | `/account/ITem_Address/:id` |
| **Method**           | GET |
| **Scope**            | [[Member|Architecture#authentication]] |
| **Request Headers**  | **Authorization:** \<valid token string\> |
| **URL Parameters**   | **Optional:**  `id=[integer]` - the primary key for the Account Item_Address model 
| **Success Response** | [[Single Model Response|Common-Conventions#single-model-response]] containing array of [[Account Address properties|Modules-Account-Item_Address#properties]] | 
| **Error Response**   | **Code:** 401<br>**Content:**`{"message": "401 Not Authorized","error": 1}`  |
  
The possible message objects returned in the [[Single Model Response|Common-Conventions#single-model-response]] follows:

* **TODO:  List messages objects for frontend knowledge and usage**

### GET Example 1
**GET Action from authenticated API consumer for valid address**

*Request:*

    GET https://www.gracecliniconline.com/account/Item_Address/4
    
*Response:*

    {
        "model": {
            "id": 4,
            "idUser": 3,
            "State": "Active",
            "ModifyDate": "2015-02-11 17:17:57",
            "CreateDate": "2014-12-22 14:28:19",
            "CreatedBy": 3,
            "ModifiedBy": 3,
            "Name": "Jason Test Home"
            "Address1": "12345 1st Street",
            "Address2": "",
            "Municipality": "Lubbock",
            "Region": "Texas",
            "CountryCode": "US",
            "PostalCode": "11111",
            "isDefault": 0
        },
        "error": 0
    }
    
### GET Example 2
**GET Action from authenticated API consumer for invalid address**

*Request:*

    GET https://www.gracecliniconline.com/account/Item_Address/356
    
*Response:*

    {
      "message": "401 Not Authorized",
      "error": 1
    }
    
## INDEX
The `INDEX` action follows the [[GET and DELETE Conventions|Home#get-and-delete-conventions]]).  This request will result in a list of Address objects for the authenticated user dictated by the token in the header's Authorization parameter.

|  | Get Address List |
| :---: | :--- |
| **URL**              | `/account/Item_Address` |
| **Method**           | GET |
| **Scope**            | [[Member|Architecture#authentication]] |
| **Request Headers**  | **Authorization:** \<valid token string\> |
| **Success Response** | [[Multiple Model Response|Common-Conventions#multiple-model-response]] containing array of [[Account Address properties|Modules-Account-Item_Address#properties]] | 
| **Error Response**   | **Code:** 401<br>**Content:**`{"message": "401 Not Authorized","error": 1}`  |
 
### INDEX Example
**INDEX Action from authenticated API consumer**

*Request:*

    GET https://www.gracecliniconline.com/account/Item_Address
    
*Response:*

    {
      "models": [
        {
            "id": 4,
            "idUser": 3,
            "State": "Active",
            "ModifyDate": "2015-02-11 17:17:57",
            "CreateDate": "2014-12-22 14:28:19",
            "CreatedBy": 3,
            "ModifiedBy": 3,
            "Name": "Jason Test Home"
            "Address1": "12345 1st Street",
            "Address2": "",
            "Municipality": "Lubbock",
            "Region": "Texas",
            "CountryCode": "US",
            "PostalCode": "11111",
            "isDefault": 0
        }
      ],
      "error": 0
    }
    
***

### POST
Implemented per [[POST and PUT Conventions|Home#post-and-put-conventions]]

|                      | Save Address Record |
| :---:                | :--- |
| **URL**              | `/account/Item_Address/:id` 
| **Method**           | POST |
| **URL Parameters**   | **Optional:**  `id=[integer]` - the primary key for the Account Item_Address model to save
| **Request Headers**  | **Authorization:** \<valid token string\> 
| **Request Body**     | `{"model":<<JSON string representing Item_Address model>>}` (see [[Item_Address Properties|Modules-Account-Item_Address#properties]])
| **Success Response** | [[Single Model Response|Common-Conventions#single-model-response]] containing [[Account User properties|Modules-Account-Item_Address#properties]]  
| **Error Response**   | **Code:** 401<br>**Content:**`{"message": "401 Not Authorized","error": 1}` 

### POST Example 1
**POST Action from authenticated API consumer with existing record**

*Request:*

    POST https://www.gracecliniconline.com/account/Item_Address
  
*Request Body:*

     {
        "model": {
            "id": 4,
            "State": "Active",
            "Address1": "6789 1st Street",
            "Municipality": "Lubbock",
            "Region": "Texas",
            "CountryCode": "US",
            "PostalCode": "11111",
            "isDefault": 1
        }
    }
        
*Response:*

    {
        "error":0,
        "message":"Address record saved!"
    }
    
### POST Example 2
**POST Action from authenticated API consumer for new record**

*Request:*

    POST https://www.gracecliniconline.com/account/Item_Address
  
*Request Body:*

     {
        "model": {
            "State": "Active",
            "Address1": "672 Nowhere Street",
            "Municipality": "Lubbock",
            "Region": "Texas",
            "CountryCode": "US",
            "PostalCode": "22222",
            "isDefault": 0
        }
    }
        
*Response:*

    {
        "error":0,
        "message":"New Address record created!"
    }
    
***

### DELETE
This does not result any deletion of any records from the database.  It merely flags the record "State" property as "Deleted".  The id is not required, the action always applies to the authenticated user.

|                      | Delete Address Record |
| :---:                | :--- |
| **URL**              | `/account/Item_Address/:id` 
| **Method**           | POST |
| **URL Parameters**   | `id=[integer]` - the primary key for the Account_User model 
| **Request Headers**  | **Authorization:** \<valid token string\> 
| **Success Response** | {<br>"error":`integer`,<br> "message":`string|string[]`<br>}
| **Error Response**   | **Code:** 401<br>**Content:**`{"message": "401 Not Authorized","error": 1}` 

### Example
**DELETE Action from authenticated API consumer**

*Request:*

    DELETE https://www.gracecliniconline.com/account/Item_Address/4
        
*Response:*

    {
        "error":0,
        "message":"Address record deleted!"
    }
    
***

# Model Definition
This API is a resource endpoint serving the Item_Address model as controlled by the backend.  The following describes that model.

## Properties

>* **id** `integer`
>  * Primary key for Address record as stored in data source
>* **idUser** `integer`
>  * Primary key for user id as stored in data source
>  * POST request does not require this parameter since it always derives from session information
>* **Name** `string`
>  * Descriptive name associated with address
>* **Address1** `string`
>* Physical address
>* **Address2** `string`
>* Continuation of physical address
>* **Municipality** `string`
>* City or town
>* **Region** `string`
>* Typically state in US, but could be Washington DC or territory
>* **CountryCode** `string`
>* Country associated with address, typically US
>* **PostalCode** `string`
>* Postal code
>* **isDefault** `boolean`
>* Defines address as default for communications and/or associations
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
