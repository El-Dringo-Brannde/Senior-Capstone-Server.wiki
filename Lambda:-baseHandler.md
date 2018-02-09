 ## baseHandler.js
--------- 

### Usage 
``` javascript
  var baseHandler = require('./models/baseHandler');
   
```

### Description 
 - baseHandler class used to build a response, and also contains multiple request dealing with intent events.

### Inherits 
- None
### Constructor Arguements
- `event` : events from the event class found in intentEvents.

## Functions
- ### `buildResponse(sessionAttributes, speechletResponse)`
   - #### Parameters 
     - sessionAttributes: contains data about the session
     - speechletResponse: Alexas voice responses.
   - ##### Description
      - This function builds a response containing version number, data about the session, and the voice response.
   - #### Returns 
      - Version, sessionAttribute, and speechletResponse.

- ### `intentRequest()`
   - #### Parameters 
     - 
     
   - ##### Description
      - Function send user's userID to verify uniqueness and succeed function to run when the build response request succeeds. 
   - #### Returns 
      - 

- ### `launchRequest()`
   - #### Parameters 
     - None 
   - ##### Description
      - If build response succeeds, then a launch is requested. 
   - #### Returns 
      - 

- ### ` sessionEndedRequest()`
   - #### Parameters 
     - 
   - ##### Description
      - Runs event request and event session as parameters on Session end function call.
   - #### Returns 
      - 

