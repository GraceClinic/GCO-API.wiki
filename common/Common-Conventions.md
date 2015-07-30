# Response Body Conventions
Grace Clinic Online resource endpoints are typically proxies to the software models that service the endpoints.  Given this most endpoints' *Response Body* follow a standard convention.  The following explains those conventions.

## Single Model Response
The format for the *Response Body* for most GCO API endpoints follows:

{<br>
"model":`string`,<br>
"error":`integer`,<br>
"message":`string|string[]`<br>
}
    
**Parameters**
>* **model** `string`:  JSON string representation of the resource model
>* **error** `integer`:  Maintains count of any errors triggered in fulfillment of request
>* **message** `string|string[]`: (Optional) The value is either a simple message string or an array of such strings.  If array returned, the format follows:  `{"<<type>>":[string]}`.  The named index instead of a numeric index identifies the message type to serve frontend display purposes (e.g. `{"INFO":"Activation link sent!"}`).  This allows for providing extra information with the message that the API consumer can use for display purposes or additional logic.
    
## Multiple Model Response
The format for the INDEX action *Response Body* for most GCO API endpoints follows:

{<br>
"models":`string[]`,<br>
"error":`integer`,<br>
"message":`string|string[]`<br>
}

**Parameters**
>* **models** `string[]`:  an array of JSON strings each representing a specific resource model
>* **error** `integer`:  Maintains count of any errors triggered in fulfillment of request
>* **message** `string|string[]`: The value is either a simple message string or an array of such strings.  If array returned, the format follows:  `{"<<type>>":[string]}`.  The named index instead of a numeric index identifies the message type to serve frontend display purposes (e.g. `{"INFO":"Activation link sent!"}`).  This allows for providing extra information with the message that the API consumer can use for display purposes or additional logic.
