## State.js
--------

### Usage 
``` javascript 
   let states = require('state')
   states = new states(mongo, 'states', null); 
   await states.updateState(req, userID); 
```

### Description 
- To keep track of the current state the user is in, in VR. Used to implement route refining (I.E: Sales by state -> Sales by [city in state]) 

### Inherits 
- MongoDB 
- CRUD

### Inherited Functions
- ` update(selector, updateData) ` 
- ` insert(data) `
- ` read(query) `
- ` aggregate(aggregate) ` 

### Constructor Arguments 
- `mongo<MongoClient>` : Instantiated mongo instance, that is connected to a database. 
- ` collName<string> ` : Collection to connect to in the database
- ` socket<null> ` : Unused, just there for passing the ` super ` call. 

## Functions 
 - ### `updateState(req<ExpressJSRequest>, userID<string>)`
   - #### Parameters
     - ` req ` : ExpressJS request from route
     - ` userID ` : Unique userID that is sent from Alexa device. 
   - #### Description 
     - Update the current state of the user in the database with the given req parameters. 
   - #### Returns 
     - MongoClient update object 