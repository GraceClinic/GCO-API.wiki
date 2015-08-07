# GCO API Architecture
## Base URL
All URLs referenced in this API documentation have the following base address:

    https://www.gracecliniconline.com/
    
The API only support HTTPS request.  To insure privacy, HTTP is not supported.

***

## Modules
As explained in the [[Architecture Philosophy|Home]], the GCO API Architecture is simply a collection of Model resources.  GCO separates these Model resources into the following *Module* packages:  

<p align="center">
<img src="https://github.com/GraceClinic/GCO-API/wiki/assets/pics/GCO_API_toplevel.PNG" alt="GCO Top Level" title="GCO API web root">
</p>

1. [[Account|Architecture#account-module]]
1. Admin
1. Member
1. Guest
1. Utility

### Account Module
The Account module contains Models and packages that deal with the user profile.  It supports the following API resources

<p align="center">
<img src="https://github.com/GraceClinic/GCO-API/wiki/assets/pics/account_module.PNG" alt="Account Module" title="Account Module">
</p>

1. [[User|Modules-Account-User]] - Account User API
  * [[User_Login|Modules-Account-User-Login]] - process user login action
  * [[User_Logout|Modules-Account-User-Logout]] - process user logout action
  * [[User_OtherLogin|Modules-Account-User-OtherLogin]] - process user login action based on external web service
1. [[PID|Modules-Account-PID]]
1. [[SecretQuestion|Modules-Account-SecretQuestion]]
1. [[PID|Modules-Account-Registration]]
1. Item Package
  1. [[Item_Phone|Modules-Account-Item_Phone]]
  1. [[Item_Address|Modules-Account-Item_Address]]
  1. [[Item_Email|Modules-Account-Item_Email]]
  1. [[Item_OtherName|Modules-Account-Item_OtherName]]

### Member Module
The Member module provides most of the Grace Clinic Online functionality.

***

## Authentication
The GCO site utilizes token based authentication.  Upon successful authentication with the site (see [[User_Login|Modules-Account-User-Login]]), the response includes a "token".  This token must be included within the header of all applicable request as the value of the "Authorization" parameter.

In conjunction with the authentication token, each API resource limits access based on user role.  The GCO site supports 4 different roles:  *Guest, Member, Coach, and Admin*.  Each of these roles are successively accumulative.  *Guest* is the lowest level of access.  *Member* has all of *Guest* privilege plus additional.  *Coach* has all of *Member* privileges plus additional.  *Admin* has all of *Coach* privileges plus additional. Each API resource shows this access level as Scope.  If the user does not have the required role scope, the API will return the following Error Response:  
    
**Code:** `401` <br>
**Content:**  `{"message": "401 Not Authorized","error": 1}`

***

## Rate Limit
The GCO API does enforce a rate limit.  That means each API consumer can only make a certain number of requests within a given time period.  GCO enforces two rate limits for "surge" requests and an "average" limit over a much longer span of time.  The "surge" limit is 100 requests over a 10 second period.  The "average" limit is 2000 requests per hour.  When the API consumer hits the limit, the site response with response status of [429 Too Many Requests](http://tools.ietf.org/html/rfc6585#section-4).  The JSON response body follows with a specific message:

    {
        "error": 1,
        "message": "You have hit the limit of requests that can be made over a 60 minute period.",
        "lockOutFor": <<number of seconds before API responds>>
    }
    
Before this lockout, the "message" parameter accompanying and request to the API will include warnings when the limit is near.  For example,

        {
            "model":{
                "id":4,
                "userName":"tflower",
                "firstName":"Tina",
                "lastName":"Flower",
                "address":"555 Nowhere Lane, San Antonio, TX 44444"
                "phone":"555-555-4444"
            },
            "error":0,
            "message":["WARNING":"Approaching API rate limit!"]
        }
        
The associated HTTP response headers will include some useful tags:

  * `X-Rate-Limit-Limit` - The number of allowed requests in the current period
  * `X-Rate-Limit-Remaining` - The number of remaining requests in the current period
  * `X-Rate-Limit-Reset` - The number of seconds left in the current period
