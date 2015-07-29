# Account Module
## Email API Controller

### Index
Returns a list of the current user's email addresses.
> - **Url:** /account/Item_Email/
> - **Method:** Get
> - **Return:** [[Multiple Model List|API#multiple-model-list]] of Email_Models

***

### GET
Returns a single email address
>- **Url:** /account/Item_Email/:id
>- **Parameters:**  
  id - Primary key for the model to retrieve
>- **Method:** Get
>- **Return:** [[Single Model Response|API#single-model-response]] of Email_Model 

***

### POST
Create or Update an Email Model
>- **Url:** /account/Item_Email/:model
>- **Parameters:**  
  model - AngularJS Email Model
>- **Method:** POST
>- **Return:** [[Single Model Response|API#single-model-response]] of the updated Email_Model or [[Error Message Response|API#message-mesponse]]

***

### DELETE
>- **Url:** /account/Item_Email/:id
>- **Parameter:**  
  id - Primary key for the model to delete
>- **Method:** DELETE
>- **Return:** [[Message Response|API#message-mesponse]] of 'Success' or  an [[Error Message Response|API#message-mesponse]]
