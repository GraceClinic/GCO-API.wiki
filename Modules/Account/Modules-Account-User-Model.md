# Account User Model Specification
The [[Account User API|Modules-Account-User]] serves this information as provided by the associated backend model.

## Properties

>* **id** `integer`
>  * Primary key for user id as stored in data source
>* **Role** `string`
>  * Identifies user role as one of the class constants:  "ADMIN", "MEMBER", "COACH", and "GUEST"
>* **Name** `string`
>  * Full name for user, combination of GivenName and FamilyName
>* **UserName** `string`
>  * Username used for authentication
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
>* **TimeZone** `integer`
>  * Id for user's chosen time zone
>* **TzChoices** `object[]`
>  * Array of time zone objects.  Each time zone object formatted as follows:  {"idTZ":`integer`,"Name":`string`,"Display":`string`}.  The "Name" parameter is the name of the time zone.  The "Display" parameter is what presents to the user for selection.
>* **ReviewDue** `integer`
>  * Next date account review is due
>* **PercentComplete** `integer`
>  * User completion of account profile expressed as a percentage 0-100.
>* **PCP** `string`
>  * User's primary care provider
>* **ForgotAttempts** `integer`
>  * Number of attempts to execute forgot process prior to success
>* **LastLogon** `datetime`
>  * Datetime of last user login
>* **LastPwdChange** `datetime`
>  * Datetime of last user password change event

## Methods
### Login
>The [[User_Login API|Modules-Account-User-Login]] serves this method.  It provides a means for the user to authenticate with the Grace Clinic Online application.  Upon successful execution of this method, the API consumer will receive a "token" parameter contained within the response.  This value must be stored and provided as the value of the "Authentication" parameter of the header of any request that requires authentication.
>* Parameters
>  * userName `string`:  Account UserName
>  * password `string`:  Password securing account
>* Return
>  * token `string`:  Hashed string representing unique login.
>  * model `string`:  JSON representation of the [[Account User object properties|Modules-Account-User-Model#properties]].
>  * error `integer`:  Error count
>  * message `string|string[]`:  Any relevant messages.  If array returned, the format follows:  {<<type>>:`string`}.  The <<type>> index identifies the message type to serve frontend display purposes (e.g. {"DANGER":"One more failed login attempt will result in account lockout for 15 minutes"}).

### Logout