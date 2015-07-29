# Account_User API
This resource endpoint provides information concerning the authenticated user.  The endpoint is a proxy for manipulation of the Account_User model maintained by the backend.  As such, it is for authenticated users only.  The proper "token" must be included as the value of the header parameter "Authentication".

## INDEX (Get All Users)
The `INDEX` action typically returns an array of Models associated with the resource represented as JSON strings.  In this case, it returns an array but the array only includes the Account_User JSON string for the authenticated user.  This fact makes the information contained in the INDEX action redundant to the GET action; however, it is still supported.  The success, the action returns an array of Account
>- **Url:**
  /account/User/
>- **Method:** GET
>- **Response Body:** Array of User Models
        {"models":\<array of JSON objects representing User Models\>,"error":\<error count\>,"message":\<}

| :------------------: | :--------------- 
| **URL**              | /account/User/ 
| **Method**           | GET 
| **Request Headers**  | **Authorization:** \<valid token string\>
| **Success Response** | **Code:**  200
                        <br>**Content:** [[Multiple Model Response|Common-Conventions#Multiple-Model-Response]] containing Account_User models 
| **Error Response**   | **Code:** 401<br>**Content:**`{"message": "401 Not Authorized","error": 1}` 
 
### Example 1: INDEX Action from authenticated API consumer
Request:

    GET https://www.gracecliniconline.com/account/User/
    
Response:

    {
        "models":[
            {
                "id": "3",
                "Role": "Member",
                "Name": "Jason Test",
                "UserName": "jtest",
                "GivenName": "Jason",
                "FamilyName": "Test",
                "LogonEmail": "jtest@ghs.com",
                "DOB": "1970-11-27",
                "Gender": "Male",
                "LastReviewed": "2014-10-08 11:36:32",
                "TimeZone": "2",
                "TzChoices": [
                    {
                      "idTZ": "1",
                      "Name": "America\\/New_York",
                      "Display": "Eastern (US & Canada)"
                    },
                    {
                      "idTZ": "2",
                      "Name": "America\\/Chicago",
                      "Display": "Central (US & Canada)"
                    },
                    {
                      "idTZ": "3",
                      "Name": "America\\/Denver",
                      "Display": "Mountain (US & Canada)"
                    },
                    {
                      "idTZ": "4",
                      "Name": "America\\/Los_Angeles",
                      "Display": "Pacific (US & Canada)"
                    }
                ],
                "ReviewDue": -71,
                "PercentComplete": 100,
                "PCP": null,
                "ForgotAttempts": "0",
                "LastLogon": "2015-05-20 16:16:59",
                "LastPwdChange": "2014-10-08 11:36:32"
            }
        ],
        "error":0
    }
    
### Example 2: INDEX Action from non-authenticated API consumer
Request:

    GET https://www.gracecliniconline.com/account/User/
    
Response:

    {
      "message": "401 Not Authorized",
      "error": 1
    }
    
***

### GET (Get Single User)
The `INDEX` action typically returns a list of Models associated with the resource.  In this case, it returns a list of Account_User models, but the only included model object is that for the authenticated user.  This fact makes the information contained in the INDEX action redundant to the GET action; however, it is supported for commonality.
>- **Url:**
  /account/User/:id
>- **Method:** GET
>- **Response Body:** Array of User Models
        {"models":\<array of JSON objects representing User Models\>,"error":\<error count\>,"message":\<}

| :------------------: | :--------------- |
| **URL**              | /account/User/:id |
| **Method**           | GET |
| **Request Headers**  | **Authorization:** \<valid token string\>
| **URL Parameters**   | **Required:**  `id=[integer]` - the primary key for the Account_User model
| **Success Response** | **Code:**  200
                        <br>**Content:** `{
                        <br>"model":\<JSON string representing Account_User model\>,
                        <br>"error":\<error count\>,
                        <br>"message":<<(optional) message string | array of messages indexed with type identifier>>
                        <br>}` |
| **Error Response**   | **Code:** 401<br>**Content:**`{"message": "401 Not Authorized","error": 1}` |
 
### Example 1: GET Action from authenticated API consumer
Request:

    GET https://www.gracecliniconline.com/account/User/
    
Response:

    {
        "model":{
            "id": 3,
            "Role": "Member",
            "FullName": "Jason Test",
            "GivenName": "Jason",
            "FamilyName": "Test",
            "UserName": "jtest",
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
    
***

### POST (Save User Information)
Save or create new Account_User model with posted model information.  Given identification of the Account_Model "id" within the URL parameter or within the "model" data in the **Request Body**, this action implements an update to the Account_Model based on the provided model data

| :------------------: | :--------------- 
| **URL**              | /account/User/:id 
| **Method**           | POST |
| **URL Parameters**   | **Required:**  `id=[integer]` - the primary key for the Account_User model 
| **Request Headers**  | **Authorization:** \<valid token string\> 
| **Request Body**     | `{"model":\<JSON string representing Account_User model\>}`
| **Success Response** | **Code:**  200
                        <br>**Content:** `{
                        <br>"error":\<error count\>,
                        <br>"message":<<(optional) message string | array of messages indexed with type identifier>>
                        <br>}` 
| **Error Response**   | **Code:** 401<br>**Content:**`{"message": "401 Not Authorized","error": 1}` 

>- **Url:** /account/Item_Email/:model
>- **Parameters:**  
  model - AngularJS Email Model
>- **Method:** POST
>- **Return:** [[Single Model Response|API#single-model-response]] of the updated Email_Model or [[Error Message Response|API#message-mesponse]]

### Example 1: POST Action from authenticated API consumer
Request:

    POST https://www.gracecliniconline.com/account/User/
    Request Body: {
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
        
Response:

    {
        "error":0,
        "message":"Account save successful!"
    }
    
***

### DELETE (Deactivate User Account)
Deactivates user account and all associated records.  This does not result any deletion of any records from the database.  It merely flags the user account as inactive.

| :------------------: | :--------------- 
| **URL**              | /account/User/:id 
| **Method**           | POST |
| **URL Parameters**   | **Required:**  `id=[integer]` - the primary key for the Account_User model 
| **Request Headers**  | **Authorization:** \<valid token string\> 
| **Request Body**     | `{"model":\<JSON string representing Account_User model\>}`
| **Success Response** | **Code:**  200
                        <br>**Content:** `{
                        <br>"model":\<(optional) JSON string representing Account_User model\>,
                        <br>"error":\<error count\>,
                        <br>"message":\<(optional) message string \| array of message objects\>
                        <br>}` 
| **Error Response**   | **Code:** 401<br>**Content:**`{"message": "401 Not Authorized","error": 1}` 

>- **Url:** /account/Item_Email/:model
>- **Parameters:**  
  model - AngularJS Email Model
>- **Method:** POST
>- **Return:** [[Single Model Response|API#single-model-response]] of the updated Email_Model or [[Error Message Response|API#message-mesponse]]

### Example 1: POST Action from authenticated API consumer
Request:

    GET https://www.gracecliniconline.com/account/User/
    Request Body: {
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
        
Response:

    {
        "error":0,
        "message":"Account save successful!"
    }
    
***

### PUT
POST action handles update and create request based on the 