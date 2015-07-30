# Account User_Login API
This API endpoint executes the Login method of the [[Account User object|Modules-Account-User]].  It provides a means for the user to authenticate with the Grace Clinic Online application.  Upon successful execution of this method, the API consumer will receive a "token" parameter contained within the response.  This value must be stored and provided as the value of the "Authorization" header parameter of any request that requires authentication credentials.

As with all API implementation of a resource method, this API only implements the POST action as defined below.

|                      | Process User Login Action |
| :---:                | :--- |
| **URL**              | `/account/User_Login/:id` 
| **Method**           | POST |
| **URL Parameters**   | **Optional:**  `id=[integer]` - the primary key for the Account_User model 
| **Request Headers**  | **Authorization:** \<\<valid token string\>\> 
| **Request Body**     | {<br>"userName":`string`,<br> "password":`string`<br>}
| **Success Response** | {<br>"token":`string`,<br>"model":`string`,<br>"error":`integer`,<br>"message":`string|string[]`<br>}
| **Error Response**   | **Code:** 401<br> **Content:** `{"message": "401 Not Authorized","error": 1}` 

**POST Request Body Parameters**

>  * **userName** `string`:  Account UserName (see [[Account User API|Modules-Account-User]])
>  * **password** `string`:  Password securing account

**POST Success Response Parameters**
 
>  * **token** `string`:  Hashed string representing unique login.
>  * **model** `string`:  JSON representation of the [[Account User properties|Modules-Account-User-Model#account-user-properties]].
>  * **error** `integer`:  Error count
>  * **message** `string|string[]`:  Any relevant messages.  If array returned, the format follows:  `{<<type>>:string}`.  The named index identifies the message type to serve frontend display purposes (e.g. `{"DANGER":"One more failed login attempt will result in account lockout for 15 minutes"}`).