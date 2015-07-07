### Grace Clinic Online API Documentation

All interaction with the GCO server is done via a [Representational State Transfer \(REST\)](http://en.wikipedia.org/wiki/Representational_state_transfer) request to a [Zend Framework Controller](http://framework.zend.com/manual/1.12/en/manual.html).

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