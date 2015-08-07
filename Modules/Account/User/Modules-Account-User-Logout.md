# Account User_Logout Method API
As with all API implementation of a resource method, this API only implements the POST action as defined below.  All other HTTP verbs are not allowed.

|                      | Process User Logout Action |
| :---:                | :--- |
| **URL**              | `/account/User_Logout/:id` 
| **Method**           | POST |
| **Scope**            | [[Member|Architecture#authentication]] |
| **URL Parameters**   | **Optional:**  `id=[integer]` - the primary key for the Account_User model 
| **Success Response** | {<br>"error":`integer`,<br>"message":`string|string[]`<br>}
| **Error Response**   | **Code:** 401<br>**Content:**`{"message": "401 Not Authorized","error": 1}` 

##Method Return
**(Success Response Parameters)**
 
>  * **error** `integer`:  Error count
>  * **message** `string|string[]`:  (Optional) Any relevant messages (see [[Conventions|Common-Conventions#single-model-response]]).

##Method Description

> This API endpoint executes the Logout method for the [[Account User object|Modules-Account-User]].  It provides a means for the user to request logout from Grace Clinic Online application.  Upon successful execution of this method, the backend will destroy the active session and associated token.

###Example 1
**Successful logout request**

*Request:*

    POST https://www.gracecliniconline.com/account/User_Logout
        
*Response:*

    {
        "error": 0,
        "message": "Logout successful!"
    }
    