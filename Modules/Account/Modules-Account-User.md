# Account User API
This resource endpoint provides information concerning the authenticated user.  The endpoint is a proxy for manipulation of the [[Account User Model|Modules-Account-User#properties]] maintained by the backend.  As such, it is for authenticated users only.  The proper "token" must be included as the value of the header parameter *Authorization* (see [[User_Login API|Modules-Account-User-Login]]).  The Account User API implements following HTTP actions:

>1. [[INDEX|Modules-Account-User#index]]
>  * **Get Current Authenticated User Information**
>1. [[POST|Modules-Account-User#post]]
>  * **Save User Information**
>1. [[DELETE|Modules-Account-User#delete]]
>  * **Deactivate User Account**
>1. GET
>  * Forbidden, handled by INDEX action
>1. PUT
>  * Forbidden, update operation handled by POST action

As as software object, the Account User model definition follows:

>* [[Properties|Modules-Account-User#properties]] 
>  * physical attributes of the model
>* [[Methods|Modules-Account-User#method-apis]] 
>  * actions serviced by model

## INDEX
The `INDEX` action typically returns an array of Models associated with the resource represented as JSON strings (see [[GET and DELETE Conventions|Home#get-and-delete-conventions]]).  In this case, the `INDEX` action only returns information for the current authenticated user.  In behaves as a `GET` action would behave.  

|  | Get Current Authenticated User Information |
| :---: | :--- |
| **URL**              | `/account/User/` |
| **Method**           | GET |
| **Scope**            | [[Member|Architecture#authentication]] |
| **Request Headers**  | **Authorization:** \<valid token string\> |
| **Success Response** | [[Single Model Response|Common-Conventions#single-model-response]] containing [[Account User properties|Modules-Account-User#properties]] | 
| **Error Response**   | **Code:** 401<br>**Content:**`{"message": "401 Not Authorized","error": 1}`  |
 
The possible message objects returned in the [[Single Model Response|Common-Conventions#single-model-response]] follows:

* **TODO:  List messages objects for frontend knowledge and usage**

### INDEX Example 1
**INDEX Action from authenticated API consumer**

*Request:*

    GET https://www.gracecliniconline.com/account/User/
    
*Response:*

    {
        "model":{
            "id": 3,
            "Role": "Member",
            "Name": "Jason Test",
            "UserName": "jtest",
            "GivenName": "Jason",
            "FamilyName": "Test",
            "LogonEmail": "jtest@ghs.com",
            "DOB": "1970-11-27",
            "Gender": "Male",
            "LastReviewed": "2014-10-08 11:36:32",
            "TimeZone": 2,
            "TzChoices": [
                {
                  "idTZ": 1,
                  "Name": "America\\/New_York",
                  "Display": "Eastern (US & Canada)"
                },
                {
                  "idTZ": 2,
                  "Name": "America\\/Chicago",
                  "Display": "Central (US & Canada)"
                },
                {
                  "idTZ": 3,
                  "Name": "America\\/Denver",
                  "Display": "Mountain (US & Canada)"
                },
                {
                  "idTZ": 4,
                  "Name": "America\\/Los_Angeles",
                  "Display": "Pacific (US & Canada)"
                }
            ],
            "ReviewDue": -71,
            "PercentComplete": 100,
            "PCP": null,
            "ForgotAttempts": 0,
            "LastLogon": "2015-05-20 16:16:59",
            "LastPwdChange": "2014-10-08 11:36:32"
        },
        "error":0
    }
    
### INDEX Example 2
**INDEX Action from non-authenticated API consumer**

*Request:*

    GET https://www.gracecliniconline.com/account/User/
    
*Response:*

    {
      "message": "401 Not Authorized",
      "error": 1
    }
    
***

### POST
Implemented per [[POST and PUT Conventions|Home#post-and-put-conventions]]

|                      | Save User Information |
| :---:                | :--- |
| **URL**              | `/account/User/:id` 
| **Method**           | POST |
| **URL Parameters**   | **Optional:**  `id=[integer]` - the primary key for the Account_User model 
| **Request Headers**  | **Authorization:** \<valid token string\> 
| **Request Body**     | `{"model":<<JSON string representing Account_User model>>}`
| **Success Response** | [[Single Model Response|Common-Conventions#single-model-response]] containing [[Account User properties|Modules-Account-User#properties]]  
| **Error Response**   | **Code:** 401<br>**Content:**`{"message": "401 Not Authorized","error": 1}` 

### POST Example
**POST Action from authenticated API consumer**

*Request:*

    POST https://www.gracecliniconline.com/account/User/3
  
*Request Body:*

     {
        "model":{
            "id": 3,
            "GivenName": "Jason",
            "FamilyName": "Test",
            "UserName": "jtest",
            "LogonEmail": "newjtest@ghs.com",
            "DOB": "1970-11-27",
            "Gender": "Male",
            "TimeZone": 2,
        }
    }
        
*Response:*

    {
        "error":0,
        "message":"Account save successful!"
    }
    
***

### DELETE
Deactivates user account and all associated records.  This does not result any deletion of any records from the database.  It merely flags the user account as inactive.  The id is not required, the action always applies to the authenticated user.

|                      | Deactivate User Account |
| :---:                | :--- |
| **URL**              | `/account/User/:id` 
| **Method**           | POST |
| **URL Parameters**   | **Optional:**  `id=[integer]` - the primary key for the Account_User model 
| **Request Headers**  | **Authorization:** \<valid token string\> 
| **Success Response** | {<br>"error":`integer`,<br> "message":`string|string[]`<br>}
| **Error Response**   | **Code:** 401<br>**Content:**`{"message": "401 Not Authorized","error": 1}` 

### Example
**DELETE Action from authenticated API consumer**

*Request:*

    DELETE https://www.gracecliniconline.com/account/User/3
        
*Response:*

    {
        "error":0,
        "message":"Account deactivated!"
    }
    
***

# Account User Model
This API is a resource endpoint serving the User model as controlled by the backend.  The following describes that model and provides links to its methods as available through associated API resources.

## Properties

>* **id** `integer`
>  * Primary key for user model as stored in data source
>  * For MEMBER users, property derived from session variables associated with authentication token.  If set to a value that conflicts with the session token, it will be ignored.
>* **Role** `string`
>  * Identifies user role as one of the class constants:  "ADMIN", "MEMBER", "COACH", and "GUEST"
>  * For MEMBER and COACH users, DO NOT send in POST request, property not settable
>* **Name** `string`
>  * Full name for user, combination of GivenName and FamilyName
>  * DO NOT send in POST request, property not settable, it is a calculated value
>* **UserName** `string`
>  * Username used for authentication
>* **NewPwd** `string`
>  * New password for securing account
>* **GivenName** `string`
>  * User's given name
>* **FamilyName** `string`
>  * User's family name
>* **LogonEmail** `string`
>  * Email address used for login and servicing forgot requests
>* **DOB** `datetime`
>  * Data of birth
>* **Gender** `string`
>  * Identifies gender as class constants:  "Male" and "Female"
>* **LastReviewed** `datetime`
>  * Data user last reviewed account information
>  * DO NOT send in POST request, property not settable
>* **TimeZone** `integer`
>  * Id for user's chosen time zone
>* **TzChoices** `object[]`
>  * Array of time zone objects.  Each time zone object formatted as follows:  {"idTZ":`integer`,"Name":`string`,"Display":`string`}.  The "idTZ" parameter is the primary key for the time zone record.  The "Name" parameter is the name of the time zone.  The "Display" parameter is what presents to the user for selection.
>  * DO NOT send in POST request, property not settable
>* **ReviewDue** `integer`
>  * Next date account review is due
>  * DO NOT send in POST request, property not settable
>* **PercentComplete** `integer`
>  * User completion of account profile expressed as a percentage 0-100.
>  * DO NOT send in POST request, property not settable
>* **PCP** `string`
>  * User's primary care provider
>* **ForgotAttempts** `integer`
>  * Number of attempts to execute forgot process prior to success
>  * DO NOT send in POST request, property not settable
>* **LastLogon** `datetime`
>  * Datetime of last user login
>  * DO NOT send in POST request, property not settable
>* **LastPwdChange** `datetime`
>  * Datetime of last user password change event
>  * DO NOT send in POST request, property not settable

## Method APIs

>* [[User_Login|Modules-Account-User-Login]]
>  * Provides user means to authenticate with site
>* [[User_Logout|Modules-Account-User-Logout]]
>  * Provides user means to terminate active session
