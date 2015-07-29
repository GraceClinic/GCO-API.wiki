# Response Body Conventions
Grace Clinic Online resource endpoints are typically proxies to the software models that service the endpoints.  Given this most endpoints' *Response Body* follow a standard convention.  The following explains those conventions.

## Single Model Response
The format for the GET action *Response Body* for most GCO API endpoints follows:

    {
        "model":<<JSON string>>,
        "error":<<integer error count>>,
        "message":<<(optional) message string | array of messages indexed with type identifier>>
    }
    
The "model" parameter is a JSON string representation of the resource model.  The "error" parameter simply keeps a count of any errors that were triggered in fulfillment of the action.  The "message" parameter is typically associated with an error state, but it could just as well be present with a success state.  The value is either a simply message string or an array of such strings indexed by a "type" identifier instead of a numeric index.  This allows for providing extra information with the message that the API consumer can use for display purposes or additional logic.

## Multiple Model Response
The format for the INDEX action *Response Body* for most GCO API endpoints follows:

    {
        "models":<<array of JSON strings>>,
        "error":<<integer error count>>,
        "message":<<(optional) message string | array of messages indexed with type identifier>>
    }
    
The "models" parameter is an array of JSON strings each representing a specific resource model.  The "error" parameter simply keeps a count of any errors that were triggered in fulfillment of the action.  The "message" parameter is typically associated with an error state, but it could just as well be present with a success state.  The value is either a simply message string or an array of such strings indexed by a "type" identifier instead of a numeric index.  This allows for providing extra information with the message that the API consumer can use for display purposes or additional logic.