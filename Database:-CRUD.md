 ## CRUD.js
--------- 

### Usage 
``` javascript
    let crud = require('./../database/CRUD');
```

### Description 
 - The purpose of this file is to be able to update, read and insert objects into the database.

### Inherits 
- None
### Constructor Arguements
- `mongo<MongoClient>` : Instantiated mongo instance, that is connected to a databse. 
- ` collName<string> ` : Collection to connect to in the database
- ` socket<socket> ` : Unused, just there for passing the ` super ` call.

## Functions
- ### `async update(selector, updateData)`
   - #### Parameters 
     - Selector: Selects data.
     - updateData: Updates the data 
   - ##### Description
      - Updates the selected data
- ### ` async insert(data)`
   - #### Parameters 
     - insert: Inserts data.
   - ##### Description
      - Inserts data.
- ### `async read(query)`
   - #### Parameters 
     - query: holds data that is read 
   - ##### Description
      - Read data
  