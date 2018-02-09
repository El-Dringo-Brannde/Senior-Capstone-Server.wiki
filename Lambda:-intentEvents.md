## intentEvents.js
--------

### Usage 
``` javascript 
   var intentEvents = require('./../intentEvents')
   this.intentEvents = new intentEvents();
   this.intentEvents.onLaunch 
```

### Description 
- Contains functions for events such as onLaunch and onSessionEnd.
### Inherits 
- 
### Inherited Functions
- ` getWelcomeResponse(callback, sessionID) ` 
- ` goToRoute(intent, userID, callback) `
- ` handleSessionEndRequest(callback)) `

### Constructor Arguments 
- None

## Functions 
 - ### ` onLaunch(callback, sessionID)`
   - #### Parameters
     - ` callback` : Function passed into another function as an argument, which is then invoked inside the outer function to complete some kind of routine or action.
     - ` sessionID ` : Unique sessionID 
   - #### Description 
     - calls getWelcomeResponse function with the specified ID. 
   - #### Returns 
     - 

 - ### `onIntent(intentRequest, userID, callback)`
   - #### Parameters
     - `intentRequest`: for the intent information to pass through, such as name. 
     - ` callback` : Function passed into another function as an argument, which is then invoked inside the outer function to complete some kind of routine or action.
     - ` userID ` : Unique userID 
   - #### Description 
     - checks the intent name and will call the correct function based off if statements.
   - #### Returns 
     - 