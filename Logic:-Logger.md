 ## logger.js
--------- 

### Usage 
``` javascript
   let logger = require('./../logic/logger')
   
   logger.logRoute(req, user)
```

### Description 
 - The purpose of this file is the logic behind log the routes by UserID. Contains the _logger_ class and inherits the mongoDB class

### Inherits 
- mongoDB

### Inherited Functions
- ` update(selector, updateData) ` 
- ` insert(data) `
- ` read(query) `
- ` aggregate(aggregate) ` 

### Constructor Arguements
- - `mongo<MongoClient>` : Instantiated mongo instance, that is connected to a databse. 
- ` collName<string> ` : Collection to connect to in the database


## Functions
- ### `logRoute(req, userID)`
   - #### Parameters 
     - req: ExpressJS request from route
     - userID: Unique userID that is sent from Alexa device. 
   - ##### Description
      - Keeps a log of the routes
   - #### Returns 
      - Insertion of new log