## startStop.js
--------

### Usage 
``` javascript 
   var startStop = require('./startStop');
   this.startStop = new startStop(); 
   this.startStop.getWelcomeResponse(callback, sessionID);
```

### Description 
- Contains Alexas response upon starting up the application, and also closing the application. 

### Inherits 

### Inherited Functions
- ` buildResponse(this.welcomeTitle, this.welcomeOutput, this.repromptText, this.welcomeSessionEnd) ` 

### Constructor Arguments 
- None

## Functions 
 - ### `handleSessionEndRequest(callback)`
   - #### Parameters
     - ` callback` : Function passed into another function as an argument, which is then invoked inside the outer function to complete some kind of routine or action.a
   - #### Description 
     - Handles all of responses when the user is done using the application.
   - #### Returns 
     - 

 - ### `getWelcomeResponse(callback, sessionID)`
   - #### Parameters
     - ` callback` : Function passed into another function as an argument, which is then invoked inside the outer function to complete some kind of routine or action.
     - ` sessionID ` : Unique session ID
   - #### Description 
     - Contains all of the responses when the application is opened. 
   - #### Returns 
     - 