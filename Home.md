# Grace Clinic Online API Documentation

All interaction with the GCO server is done via a [Representational State Transfer \(REST\)](http://en.wikipedia.org/wiki/Representational_state_transfer) request to a [Zend Framework RESTful Controller](http://framework.zend.com/manual/1.12/en/manual.html).

## Architecture
The GCO application decomposes into distinct modules that contain Models (software objects) and/or packages thereof.  Each Model abstracts functionality into a more concise reflection of physical reality (as nouns not verbs).  The API largely acts as a proxy to these Models.   This allows the API to behave as the external data source for any frontend **MVC (Model-Controller-View)** application or other web service requiring the same.  In that case the API acts as the Model side or an extension of that Model side.  

Each GCO Model has a root URL that supports standard **CRUD** (Create, Read, Update, Delete) access to its properties per the **RESTful** principles.  For example, if the Account module contained a User Model, then the root URL follows:

    /Account/User/

Each HTTP Verb correlates with [CRUD](http://en.wikipedia.org/wiki/Create,_read,_update_and_delete) principles and MySQL statements cleanly.

| CRUD | REST | MYSQL |
| :---: | :---: | :---: |
| Create | POST | INSERT |
| Read | GET | SELECT |
| Update | PUT | UPDATE |
| Delete | DELETE | DELETE |

For the DELETE and GET operations, if there is only one URL parameter the API assumes that the parameter is "id" without being named.  Execution of these methods can occur directly given this solitary parameter (if the user is allowed to do such).

    GET     /Account/User/:id
    DELETE  /Account/User/:id

The POST and PUT actions typically expect the current Model properties to be passed as the "model" attribute of a JSON object.  The data contained in the "model" parameter allows for construction of the Model and then execution of the create or update operation, thereafter.  If the "model" parameter is present, the API will return the "model" parameter in the response along with "success" and "msg" parameters.  

    Typical Request Body format
    {
        "model":{<<JSON Representation of Model>>}, 
    }
    Typical Response Body format
    {
        "model":{<<JSON Representation of Model>>},
        "success":<<true or false>>,
        "msg":<<message string specific to success state>>
     }
     
The "id" property must for set in the JSON "model" attribute for execution of a PUT action.  The other properties can be selectively included to serve the need of the update operation.  If the POST action "model" attribute specifies "id", the action will implement an update versus a create operation, if allowed.  Other than that, all Model required properties must be set within the "model" parameter or the create operation will fail.
 
If the Module contains packages that further divide Models into discrete buckets of functionality, then the Model must be addressed according to the namespace dictated by the package using an *underscore* to delimit package name.  For example, if the Member module contains packages Plans, Programs, and Monitors and the Chapter Model falls under the Programs package, the root URL for the Chapter Model follows:

    /Member/Programs_Chapter/

If the Model supports methods, the API provides a package named after the Model to realize those methods.  The URL to that method follows the naming convention of packages explained previously.  These Model method resources only implement the *HTTP POST* operation, thus allowing method parameters to be passed as URL parameters.  All methods typically expect the current Model properties to be passed as the "model" attribute of a JSON object.  The data contained in the "model" parameter allows for construction of the Model and then execution of the method, thereafter.  Additionally, a second attribute called "params" holds a JSON object that represents the arguments to the method.  The typical POST request body for a Model method resource follows:  

    {
        "model":{JSON Representation of Model}, 
        "params":{JSON Representation of Parameters}
    }
    
If the "model" parameter is present, the API will return the "model" parameter in the response along with the "results" parameter which contains the data returned by the method, if applicable.  This allows the API to update the Model properties based on execution of the method, as applicable, and then service the method's return information.  If the "model" parameter is not present, the API creates an empty model, proceeds to execute the method, and does not include the "model" parameter in the response.  Aside from the POST operation, the other HTTP verbs are not implemented.  The typical response body for a Model method resource follows:

    {
        "model":{JSON Representation of Model}, 
        "results":{JSON Representation of method results}
    }

This architecture is best explained with an example.  Given an API implementation for a User Model contained within the Account module, the model class diagram may follow:

<p align="center">
<img src="https://github.com/GraceClinic/GCO-API/wiki/assets/pics/user_object.PNG" alt="User Object" title="Class Diagram">
</p>

Given the above, the implemented API would consist of three URLs.  One for the manipulation of the Model properties through the **CRUD** interaction:

    /Account/User/:id
    
...and two others for implementation of each of the two methods:

    /Account/User_logout
    /Account/User_login

The first URL is the base Model URL.

## Get Requests
In general there are 2 types of **GET** requests: Index and Single.  
Index requests tend to return a group or collection or objects and are usually accessed by a `FindAll()` function call.  
Single response requests generally require a parameter to be appended to the URL to specify a single object for return. `find()` function call.  

## Post Requests
Usually **POST**s will be used for saving model changes to the database. Because the Zend Model internally handles creation and updates the same way, Updates can be processed with a call to **POST**. This allows **POST** to handle the intentions behind both **POST** and **PUT**.

## PUT Request
Unknown at the moment.  
RESTful design designates **PUT** requests are to be used for resource updates.

## Delete Request
Usually **DELETE** requests will call a model function for `remove()` to mark the model as deleted in the database.

## API Responses
The API controller will always return JSON data responses. There are 3 common return types defined in the REST Controller Abstract:
### Single Model Response
Returns a JSON object with 2 keys containing an error count and a serialized model. This model is intended to be converted to an AngularJS model.

Return keys

* **error** - Count of Zend Controller or Model errors
* **model** - Serialized representation of a Zend Model

Example Response: `{error:0, model:{...}}`

### Multiple Model List
Returns a JSON object with 2 keys containing an error count and an array of serialized models. These models are intended to be converted to AngularJS models.

Return keys

* **error** - Count of Zend Controller or Model errors.
* **models** - Array of serialized representations of a Zend Model **[NOTE THE PLURALIZED NAME ON THIS FIELD]**

Example Response: `{error:0, models:[{...},...]}`
### Message Response
Returns a JSON object with 2 keys containing an error count and a message payload. This is generally used to deliver error or success responses to the client application.

Return keys

* **error** - Count of Zend Controller or Model errors.
* **message** - Message payload **[String or Array]**

Example Response: `{error:0, message:"Success"}`

A common technique is to use this message response to deliver multiple model errors.  
These errors will format the message property as an array of key value pairs.  
The key is a tag phrase for what the error is, and the value is the message to deliver to the user.  
`{error:2, message:["invalid_user_id":"Long message to the user...","another_failure":"Another Message to show"]}`