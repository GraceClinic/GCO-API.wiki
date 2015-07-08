### Grace Clinic Online API Documentation

All interaction with the GCO server is done via a [Representational State Transfer \(REST\)](http://en.wikipedia.org/wiki/Representational_state_transfer) request to a [Zend Framework Controller](http://framework.zend.com/manual/1.12/en/manual.html).

## Architecture
The GCO API largely makes the application models (software objects) available for access as an external data source for any frontend application or other web service requiring such access.  The GCO application decomposes into distinct modules that package specific functionality.  Each model has a root URL that supports standard CRUD (Create, Read, Update, Delete) access to the model properties per the RESTful principals.  If the model supports methods, the API provides another route to realize the method.  That route simply appends the method name to the model's root URL.  This route only implements a POST operation, thus allowing method parameters to be passed as URL parameters.  All methods typically expect the current Model properties to be passed as an associative array in the URL parameter "model".  All other parameters (if present) are treated as arguments to the method.  The data contained in the "model" parameter allows for construction of the model and then execution of the method, thereafter.  If the "model" parameter is present, the API will return the "model" parameter in the response along with the "return" parameter which contains the data returned by the method, if applicable.  This allows the API to update the Model properties based on execution of the method, as applicable, and then respond to the return information.  If the "model" parameter is not present, the API creates an empty model, proceeds to execute the method, and does not include the "model" parameter in the response.  Aside from the POST operation, the other HTTP verbs are not implemented.  This architecture is best explained with an example.  Given an API implementation for a User model contained within the Account module, the model class diagram may follow:

![User Object](https://github.com/GraGraceClinic/GCO-API/wiki/assets/pics/user_object.PNG "Class Diagram")

Given the above, the implemented API consist would consist of three URLs.  One for the manipulation of the model properties and two others for implementation of each of the two methods:

## Interaction with the API
Use HTTP Requests with different HTTP Methods

* Get
* Post
* Put
* Delete

Each HTTP Verb correlates with [CRUD](http://en.wikipedia.org/wiki/Create,_read,_update_and_delete) principles and MySQL statements cleanly

| CRUD | REST | MYSQL |
| :---: | :---: | :---: |
| Create | POST | INSERT |
| Read | GET | SELECT |
| Update | PUT | UPDATE |
| Delete | DELETE | DELETE |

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