## index.js
--------

### Usage 
``` javascript 
 
```

### Description 
- Initialized parseIntent, which contains functions calls from the baseHandler.

### Inherits 
- baseHandler

### Inherited Functions
- ` intentRequest() ` 
- ` sessionEndedRequest() `
- ` launchRequest() `


### Constructor Arguments 
- `event': Intended event
- `context`: context data being passed through

## Functions 
 - ### `parseIntent()`
   - #### Parameters
     - 
   - #### Description 
     - Goes through IntentRequest, SessionEndedRequest, LaunchRequest and if they match, the function from baseHandler will be called.
   - #### Returns 
     - 