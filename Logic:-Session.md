 ## Session.js
--------- 

### Usage 
``` javascript
    var session = require('./../logic/session');
    session.addSession(sessionID);
    session.getSession(sessionID);
```

### Description 
 - The purpose of this file is to contain the logic behind the session route using class _sessionTracker_

### Inherits 
- None
### Constructor Arguements
- None

## Functions
- ### ` addSession(sessionID)`
   - #### Parameters 
     - sessionID: Unique session ID
   - ##### Description
      - Adds session using session ID 
   - #### Returns 
      - None
- ### ` getSession(sessionID)`
   - #### Parameters 
     - sessionID: Unique session ID
   - ##### Description
      - gets session using session ID 
   - #### Returns 
      - Session based off the session ID
- ### ` deleteSession(sessionID)`
   - #### Parameters 
     - sessionID: Unique session ID
   - ##### Description
      - deletes session using session ID 
   - #### Returns 
      - Returns nothing, but deletes the session