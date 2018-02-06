## sales.js
--------

### Usage 
``` javascript 
 
```

### Description 
- Contains the express routes for sales. Contains routes for city, state and citystate. 

### Inherits 
- logic/sales
- speechlets/sales
- logic/logger
- logic/state
### Inherited Functions
- ` sales(mongo, 'sales', socket); ` 
- ` new logger(mongo, 'queries', null) `
- ` states(mongo, 'states', null); `

### Constructor Arguments 
- `mongo<MongoClient>` : Instantiated mongo instance, that is connected to a databse. 
- ` socket<null> ` : Unused, just there for passing the ` super ` call. 

## Functions 
 - ### `router.get('/state/:state', sales.validation.state(), async (req, res)`
   - #### Parameters
     - ` req ` : ExpressJS request from route
     - ` res ` : ExpressJS response from route. 
   - #### Description 
     - GET call to retrieve the state data. 
   - #### Returns 
     - Returns the state data and speech response.

 - ### `router.get('/city/:city', sales.validation.city(), async (req, res) `
   - #### Parameters
     - ` req ` : ExpressJS request from route
     - ` res ` : ExpressJS response from route. 
   - #### Description 
     - GET call to retrieve the city data. 
   - #### Returns 
     - Returns the city data and speech response.

 - ### `router.get('/city/:city/state/:state', sales.validation.cityState(), async (req, res) `
   - #### Parameters
     - ` req ` : ExpressJS request from route
     - ` res ` : ExpressJS response from route. 
   - #### Description 
     - GET call to retrieve the cityState data. 
   - #### Returns 
     - Returns the cityState data and speech response.

 - ### `logAndUpdate(req, user) `
   - #### Parameters
     - ` req ` : ExpressJS request from route
     - ` user ` : specific user to log. 
   - #### Description 
     - Logs and updates the specific user specified in the parameter. 
   - #### Returns 
     - Updates .