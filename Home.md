# Grace Clinic Online API Documentation
All interaction with the GCO server is done via a [Representational State Transfer \(REST\)](http://en.wikipedia.org/wiki/Representational_state_transfer) request to a [Zend Framework RESTful Controller](http://framework.zend.com/manual/1.12/en/manual.html).  Below is a description of that implementation.

## Architecture Philosophy
The GCO application decomposes into distinct modules that contain Models (software objects) and/or packages thereof.  Each Model abstracts functionality into a more concise reflection of physical reality (as nouns not verbs).  The API largely acts as a proxy to these Models.   This allows the API to behave as the external data source for any frontend **MVC (Model-View-Controller)** application or other web service requiring the same.  In that case the API acts as the Model side or an extension of that Model side.  

Each GCO Model has a root URL that supports standard **CRUD** (Create, Read, Update, Delete) access to its properties per the **RESTful** principles.  For example, if the Account module contained a User Model, then the root URL follows:

    /Account/User/

Each HTTP Verb correlates with [CRUD](http://en.wikipedia.org/wiki/Create,_read,_update_and_delete) principles and MySQL statements cleanly.

| CRUD | REST | MYSQL |
| :---: | :---: | :---: |
| Create | POST | INSERT |
| Read | GET | SELECT |
| Update | PUT | UPDATE |
| Delete | DELETE | DELETE |

### GET and DELETE Conventions
For the DELETE and GET operations, if there is only one URL parameter the API assumes that the parameter is "id" without being named.  If the "id" parameter is not present, the API implements an INDEX action and returns a list of Model objects, if applicable.  Execution of these methods can occur directly given this solitary parameter (if the user is allowed to do such).  The typical response body is a JSON array with three attributes:  "model", "error", and "message".  The "model" attribute is a JSON object representation of the Model after execution of the operation.  The "error" attribute is a count of all the controller and model errors that may have occurred during execution.  The "message" attribute can be either a string value in the case that there is only one message to deliver or an array of strings indexed with a "type" tag, thus allowing for delivery of multiple messages associated with the error state and parsing the "type" tag as required.

    GET     /Account/User/:id
    DELETE  /Account/User/:id
    
Typical GET Response Body format:

    {
        "model":{<<JSON Representation of requested Model>>}
        "error":<<integer count of errors>>,
        "message":<<(optional) message string specific to success state | array of messages>>
    }
    
The "model" attribute is a JSON string representation of the model resource.  Each parameter in the "model" reflects a property of that model resource.
    
Typical DELETE Response Body format:

    {
        "error":<<integer count of errors>>,
        "message":<<(optional) message string specific to success state | array of messages>>
    }

### POST and PUT Conventions
The POST and PUT actions typically expect the current Model properties to be passed as the "model" attribute of a JSON object.  The data contained in the "model" parameter allows for construction of the Model and then execution of the create or update operation, thereafter.  The POST action actually implements a create or update operation based on the presence of the "id" in the URL parameter or the "model" data object.  As such, most API resources typically forbid the PUT action and only implement the POST action.  If the save operation changes properties of the Model not dictated by the request, the API will return the "model" parameter in the response along with "error" and "message" parameters. 
 
    PUT /Account/User/:id
    POST /Account/User/:id

Typical POST/PUT *Request Body* format

    {
        "model":{<<JSON Representation of Model>>}, 
    }
    
Typical *Response Body* format following POST/PUT request

    {
        "model":{<<(optional) JSON Representation of Model>>},
        "error":<<integer count of errors>>,
        "message":<<(optional) message string specific to success state | array of messages>>
     }
     
The "id" property must for set so the POST action to implement an update operation.  The other properties can be selectively included to serve the need of the update operation.  If POST action does not identify "id", the action will implement a create operation, if allowed.  Other than that, all Model required properties must be set within the "model" parameter or the create operation will fail.

### Module Package Conventions
If the Module contains packages that further divide Models into discrete buckets of functionality, then the Model must be addressed according to the namespace dictated by the package using an *underscore* to delimit package name.  For example, if the Member module contains packages Plans, Programs, and Monitors and the Chapter Model falls under the Programs package, the root URL for the Chapter Model follows:

    /Member/Programs_Chapter/

### Model Methods Conventions
If the Model supports methods, the API provides a package named after the Model to realize those methods.  The URL to that method follows the naming convention of packages explained previously.  These Model method resources only implement the *HTTP POST* operation, thus allowing method parameters to be passed as in the *Request Body*.  All methods typically expect the current Model properties to be passed as the "model" attribute of a JSON object within the *Request Body*.  The data contained in the "model" parameter allows for construction of the Model and then execution of the method, thereafter.  Additionally, any other parameters are assumed to be named parameters within the method itself.  They are parsed and passed to the method as such.  The typical POST request body for a Model method resource follows:  

    {
        "model":{<<JSON Representation of Model>>}, 
        "<<param1>>":<<value>>,
        "<<param2>>":<<value>>,
        .
        .
        .
        "<<paramX>>":<<value>>
    }
    
If the "model" parameter is present, the API will return the "model" parameter in the response along with the "results" parameter which contains the data returned by the method, if applicable.  This allows the API to update the Model properties based on execution of the method, as applicable, and then service the method's return information.  If the "model" parameter is not present, the API creates an empty model, proceeds to execute the method, and does not include the "model" parameter in the response.  Aside from the POST operation, the other HTTP verbs are not implemented.  The typical response body for a Model method resource follows:

    {
        "model":{<<JSON Representation of Model>>}, 
        "results":{<<JSON Representation of method results>>}
    }

## API Example
This API architecture is best explained with an example.  Given an API implementation for a User Model contained within the Account module, the model class diagram may follow:

<p align="center">
<img src="https://github.com/GraceClinic/GCO-API/wiki/assets/pics/user_object.PNG" alt="User Object" title="Class Diagram">
</p>

Given the above, the implemented API would consist of three URLs.  One for the manipulation of the Model properties through the **CRUD** interaction:

    /Account/User/:id
    
...and two others for implementation of each of the two methods:

    /Account/User_logout
    /Account/User_login
    
The following sections explain the CRUD implementation based on this example.

### GET Request to Model Root URL
The first URL is the base Model URL.  A GET request might follow:

        GET /Account/User/3
        
Thereafter, the response body:

        {
            "model":{
                "id":3,
                "userName":"jdoe",
                "firstName":"John",
                "lastName":"Doe",
                "address":"555 Nowhere Lane, Houston, TX 55555"
                "phone":"555-555-5555"
            },
            "error":0,
            "message":"Success"
        }
    
If the id parameter were not included, the GET Request becomes an INDEX request and looks like the following:

        GET /Account/User/

The resulting response body is an array of models:

        {
            "models":[
                {
                    "id":1,
                    "userName":"rsmith",
                    "firstName":"Ron",
                    "lastName":"Smith",
                    "address":"555 Nowhere Lane, Dallas, TX 11111"
                    "phone":"555-555-1111"
                },
                {
                    "id":2,
                    "userName":"dblack",
                    "firstName":"David",
                    "lastName":"Black",
                    "address":"555 Nowhere Lane, Austin, TX 22222"
                    "phone":"555-555-2222"
                },
                {
                    "id":3,
                    "userName":"jdoe",
                    "firstName":"John",
                    "lastName":"Doe",
                    "address":"555 Nowhere Lane, Houston, TX 55555"
                    "phone":"555-555-5555"
                }
            ],
            "error":0,
            "message":"Success"
        }

### Delete Requests to Model Root URL
Given the example User model API, the Delete Request follows:

    DELETE /Account/User/3
    
If the delete action were not allowed the Response Body might look like the following:

    {
        "error":1,
        "message":["action_denied":"You cannot delete a User object!"]
    }
    
The above example shows the alternative format for the response "message" attribute.  It can be an array indexed by a "type" identifier instead of a numeric index.  This allows for providing extra information with the message that the API consumer can use for display purposes or additional logic.
        
### Put Requests to Model Root URL
Put Request follow similarly to POST, but require identification of the object "id":

    POST /Account/User
    
    Request Body (Content Type = application/json):
    {
        "model":{
            "id":4,
            "userName":"tflower",
            "passWord":"newPassWord02"
        }
    }

Thereafter, the Response Body follows:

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
        "message":"User password updated!"
    }
    
### Post Requests to Model Root URL
A Post Request requires definition of the Request Body.  Without the Request Body, the operation is typically meaningless and therefore usually ignored:

    POST /Account/User
    
Accompanying *Request Body* must be Content Type "application/json":

    {
        "model":{
            "userName":"tflower",
            "passWord":"PassWord01",
            "firstName":"Tina",
            "lastName":"Flower",
            "address":"555 Nowhere Lane, San Antonio, TX 44444"
            "phone":"555-555-4444"
        }
    }
    
Thereafter, the Response Body follows:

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
        "message":"User Created Successfully!"
    }
        
The above example shows the model returning many properties, but it could have just as well only returned the parameters that changed or were newly created ("id" in this example).  
    
### Post Requests to Method URLs
If the API Model supports methods, those methods are accessible through extended URLs.  For this example, the User Model supports the "login()" method.  Here User.login() follows this URL Post along with associated Request Body:

    POST /Account/User_login/
    
    Request Body (Content Type = application/json):
    {
        "model":{
            "userName":"tflower",
            "passWord":"myPassword"
        }
    }
    
Given the above, the `/Account/User_login/` endpoint instantiates the User model with the identified properties in the "model" attribute and then runs the "login()" method.  The response may follow:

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
        "message":"Login Successful!"
    }
    
The `/Account/User_login/` endpoint may accept parameters into the login() method.  In that case, the *Request Body* would include the method parameters:

    POST /Account/User_login/
    
    Request Body (Content Type = application/json):
    {
        "model":{
            "userName":"tflower",
            "passWord":"myPassword"
        },
        "rememberMe":1
    }
