 ## baseRoutes.js
--------- 

### Usage 
``` javascript
  var baseRoute = require('./models/baseRoutes');
   
```

### Description 
 - Base routes class contains functions that will build query strings, send back data or requests, and error handling.. 

### Inherits 
- None
### Constructor Arguements
- None

## Functions
- ### ` handleErr(err, callback)`
   - #### Parameters 
     - err: Error
     - callback: Function passed into another function as an argument, which is then invoked inside the outer function to complete some kind of routine or action. 
   - ##### Description
      - Handles error and prompts Alexa to respond asking to try again.
   - #### Returns 
      - Response from Alexa "What was that? I couldn't understand you, please try again"

- ### `buildQueryString(intentSlots)`
   - #### Parameters 
     - intentSlots: passed Intended Slots
     
   - ##### Description
      - Creates the string and switches casing to lowercase for the Query.
   - #### Returns 
      - Returns the Query.

- ### `sendBackReturnedData(intentName, response, callback)`
   - #### Parameters 
     - intentName: passed Intended Name
     - response: Response object
     - callback: Function passed into another function as an argument, which is then invoked inside the outer function to complete some kind of routine or action
   - ##### Description
      - Will send back the data in addition to Alexa asking user to re prompt.
   - #### Returns 
      - "Oh noes, Something went wrong, please try again."


- ### ` parseRoute(intent, userID, callback)`
   - #### Parameters 
     - intent: intent passed to grab intent.name.
     - userID: Specific user ID
     - callback: Function passed into another function as an argument, which is then invoked inside the outer function to complete some kind of routine or action
   - ##### Description
      - Sets the sessionQuery with the userID and uses the built query string to send a request.
   - #### Returns 
      - Calls sendrequest function

- ### ` sendRequest(route, sessionQuery, intentName, callback)`
   - #### Parameters 
     - route: route that is created in the parseRoute function
     - sessionQuery: query made in parseRoute function
     - intentName: passed Intended Name
     - callback: Function passed into another function as an argument, which is then invoked inside the outer function to complete some kind of routine or action
   - ##### Description
      - Will send a request using the passed parameters to serverURL + sessionQuery
   - #### Returns 
      - Sends request