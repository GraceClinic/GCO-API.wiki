# More Conventions
In addition to conventions listed under the [[Architecture Philosophy|Home#architecture-philosophy]], the following sections explain other conventions followed within the GCO APIs.

## Response Body Conventions
Grace Clinic Online resource endpoints are typically proxies to the software models that service the endpoints.  Given this most endpoints' *Response Body* follow a standard convention.  The following explains those conventions.

### Single Model Response
The format for the *Response Body* for most GCO API endpoints follows:

{<br>
"model":`string`,<br>
"error":`integer`,<br>
"message":`string|string[]`<br>
}
    
**Parameters**
>* **model** `string`:  JSON string representation of the resource model
>* **error** `integer`:  Maintains count of any errors triggered in fulfillment of request
>* **message** `string|string[]`: (Optional) The value is either a simple message string or an array of such strings. 
 
If "message" parameter contains an array, then each message element is a JSON string formatted as follows:  `{<<key>>:[string]}`.  The message indexes on a named key which serves as an alias for the message in support frontend display purposes.  For example, 

    {
    .
    .
    "message":
        [
            {"LINK_SENT":"Activation link sent!"},
            {"ACT_CMPL":"Your account profile is only 50% complete!"}
        ]
    }
 
 This allows for deterministic processing of the message(s) by the API consumer despite possible changes to the text of the message.
    
### Multiple Model Response
The format for the INDEX action *Response Body* for most GCO API endpoints follows:

{<br>
"models":`string[]`,<br>
"error":`integer`,<br>
"message":`string|string[]`<br>
}

**Parameters**
>* **models** `string[]`:  an array of JSON strings each representing a specific resource model
>* **error** `integer`:  Maintains count of any errors triggered in fulfillment of request
>* **message** `string|string[]`: The value is either a simple message string or an array of such strings (see description above)
