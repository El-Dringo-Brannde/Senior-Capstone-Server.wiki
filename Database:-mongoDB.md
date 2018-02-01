 ## mongoDB.js
--------- 

### Usage 
``` javascript
   let mongo = require('./../database/mongoDB');
```

### Description 
 - The purpose is to aggregate the data and inherits the CRUD.js file within the same directory. Contains the mongoDB class which inherits CRUD and shares the same constructor parameters ( mongo,collName, and socket). 
 - Contains a aggregate function which returns a promise (object representing the eventual completion or failure of an asynchronous operation).

### Inherits 
- CRUD
### Constructor Arguements
- `mongo<MongoClient>` : Instantiated mongo instance, that is connected to a databse. 
- ` collName<string> ` : Collection to connect to in the database
- ` socket<socket> ` : there for passing the ` super ` call. 

## Functions
- ### ` aggregate(aggregate)`
   - #### aggregate
     - aggregate: Groups values together
 
   - ##### Description
      - Aggregate function is used values of multiple rows are grouped together to form a single value. 
   - #### Returns 
      - Object representing the eventual completion or failure of an asynchronous operation.