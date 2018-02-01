## Sales.js
--------

### Usage 
``` javascript 
   let validation = require('./../paramValidation/sales');

   sales.validation.checkResult(req, res); 
```

### Description 
- The purpose of this file is to validate the parameters for data in the sales database. This file requires express routes and the express validator, which are used for parameter validation.

### Inherits 
- None

### Inherited Functions
- None 

### Constructor Arguments 
- None 

## Functions 
 - ### `checkResult(req<ExpressJSRequest>, res<ExpressJSResponse>)`
   - #### Parameters
     - ` req ` : ExpressJS request from route
     - ` res` : Response
   - #### Description 
     - Will check result and throw errors. 
   - #### Returns 
     - Error if fails 

  - ### ` state()`
   - #### Parameters
     - None
   - #### Description 
     - Parameter Validates State
   - #### Returns 
     - Error if fails 

  - ### ` city()`
   - #### Parameters
     - None
   - #### Description 
     - Parameter Validates city.
   - #### Returns 
     - Error if fails

  - ### `  cityState()`
   - #### Parameters
     - None
   - #### Description 
     - Parameter Validates cityState.
     - Error if fails