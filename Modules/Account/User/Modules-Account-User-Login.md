# Account User_Login Method API
As with all API implementation of a resource method, this API only implements the POST action as defined below.  All other HTTP verbs are not allowed.

|                      | Process User Login Action |
| :---:                | :--- |
| **URL**              | `/account/User_Login/:id` 
| **Method**           | POST |
| **Scope**            | [[Guest|Architecture#authentication]] |
| **URL Parameters**   | **Optional:**  `id=[integer]` - the primary key for the Account_User model 
| **Request Body**     | {<br>"userName":`string`,<br> "password":`string`<br>}
| **Success Response** | {<br>"token":`string`,<br>"model":`string`,<br>"error":`integer`,<br>"message":`string|string[]`<br>}

##Method Arguments
**(Request Body Parameters)**

>  * **userName** `string`:  Account user name (see [[Account User API|Modules-Account-User#properties]])
>  * **password** `string`:  Password securing account

##Method Return
**(Success Response Parameters)**
 
>  * **token** `string`:  (Optional) If login successful, this is hashed string representing unique login.
>  * **model** `string`:  (Optional) If login successful, JSON representation of the [[Account User properties|Modules-Account-User-Model#properties]].
>  * **error** `integer`:  Error count
>  * **message** `string|string[]`:  (Optional) Any relevant messages (see [[Conventions|Common-Conventions#single-model-response]]).

##Method Description

>This API endpoint executes the Login method of the [[Account User object|Modules-Account-User]].  It provides a means for the user to authenticate with the Grace Clinic Online application.  Upon successful execution of this method, the API consumer will receive a "token" parameter contained within the response.  This value must be stored and provided as the value of the "Authorization" header parameter of any request that requires authentication credentials.  Without it, the response will always be a 401 "Not Authorized" error.

###Example 1
**Successful login request**

*Request:*

    POST https://www.gracecliniconline.com/account/User_Login
  
*Request Body:*

     {
        "userName": "jtest",
        "password": "mySec^et!50"
    }
        
*Response:*

    {
        "token": "eyJ0eXAiOiJKV1...",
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
    
###Example 2
**Unsuccessful login request**

*Request:*

    POST https://www.gracecliniconline.com/account/User_Login
  
*Request Body:*

     {
        "userName": "jtest",
        "password": "Ican!tRemember"
    }
        
*Response:*

    {
        "error": 1,
        "message": "Invalid Username\\/Email or Password!  3 attempts remaining before 5 minute lockout."
    }