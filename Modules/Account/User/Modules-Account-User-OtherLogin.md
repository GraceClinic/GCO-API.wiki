# Account User_Login Method API
This API services the OtherLogin method of the [[Account User API|Modules-Account-User]].  As with all API implementation of a [[model method|Home#model-methods-conventions]], this API only implements the POST action as defined below.  All other HTTP verbs are not allowed.

|                      | Process User Login Action |
| :---:                | :--- |
| **URL**              | `/account/User_Login` 
| **Method**           | POST |
| **Scope**            | [[Guest|Architecture#authentication]] |
| **Request Body**     | {<br>"userName":`string`,<br> "password":`string`<br>}
| **Success Response** | {<br>"token":`string`,<br>"model":`string`,<br>"error":`integer`,<br>"message":`string|string[]`<br>}

##Method Arguments
**(Request Body Parameters)**

>  * TODO:  Specify request parameters

##Method Return
**(Success Response Parameters)**
 
>  * **token** `string`:  (Optional) If login successful, this is hashed string representing unique login.
>  * **model** `string`:  (Optional) If login successful, JSON representation of the [[Account User properties|Modules-Account-User#properties]].
>  * **error** `integer`:  Error count
>  * **message** `string|string[]`:  (Optional) Any relevant messages (see [[More Conventions|Common-Conventions#single-model-response]]).

##Method Description

>This API endpoint executes the OtherLogin method of the [[Account User object|Modules-Account-User]].  It provides a means for the user to authenticate with the Grace Clinic Online application via a third party authentication package.  Currently, GCO only support login from FaceBook or Google.  Upon successful execution of this method, the API consumer will receive a "token" parameter contained within the response.  This value must be stored and provided as the value of the "Authorization" header parameter of any request that requires authentication credentials.  Without it, the response will always be a 401 "Not Authorized" error.

###Example 1
**Successful login from Google account**

*Request:*

    POST https://www.gracecliniconline.com/account/User_OtherLogin
  
*Request Body:*

     {
        TODO:  List request body parameters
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
**Unsuccessful login through Google**

*Request:*

    POST https://www.gracecliniconline.com/account/User_Login
  
*Request Body:*

     {
        TODO:  List request body parameters
    }
        
*Response:*

    {
        "error": 1,
        "message":  TODO:  Show example message for unsuccessful login from Google
    }