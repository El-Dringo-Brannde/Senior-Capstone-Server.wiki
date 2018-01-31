# AWS-Server Documentation and Class Structure
# --IN PROGRESS--

* ## index.js
   *
      * #### Purpose
         * This file is used to call required files for the directory and sets up the middle ware with their specified paths.
* ## aggregations
   * ### sales.js
      * #### Purpose
         * The purpose of this file is to contain a class which has functions that will group data together. It is important to group the data in ways that will be useful in the future.  
      * #### Properties
         * Data from the database is required
         * Contains the _salesAggregates_ class which contains functions that cluster the data together to form useful groups
      * #### Functions (parameters/types) 
         | Function |     Parameters      | 
         | ------------- |:-------------:|
         | cityBarGroupBy | city, group | 
         | cityPieGroupBy     | city, group    |
         |  statePieGroupBy | state, group     | 
         | stateBarGroupBy | state, group     | 
         | cityStateBarGroupBy |city, state, group    | 
         |   cityStatePieGroupBy |city, state, group    | 
 
* ## database
   * ### CRUD.js
      * #### Purpose
         *  The purpose of this file is to be able to update, read and insert objects into the database.
      * #### Properties
         * Data objects from the MongoDB database are required
         * contains the _CRUD_ class with constructor parameters mongo,collName, and socket
         * _CRUD_ includes functions to update objects, read objects or insert objects into the database.
      * #### Functions (parameters/types) 
           |Function | Parameters | Type |
           | ------------- |:-------------:| -----:|
           | update     | selector, updateData | async |
           | insert      | data      |   async |
           |read         | query    |  async |
   * ### mongoDB.js
      * #### Purpose
         *  The purpose is to aggregate the data and inherits the CRUD.js file within the same directory.
      * #### Properties
         *  This file requires CRUD.js which can be found under database directroy.
         * contains the _mongoDB_ class which inherits _CRUD_ and shares the same constructor parameters ( mongo,collName, and socket)
         * The "super" keyword is used to access and call functions on an object's parent
         * contains a aggregate function which returns a promise (object representing the eventual completion or failure of an asynchronous operation)
      * #### Inherits
         * The _CRUD_ class in inherited and includes functions to update objects, read objects or insert objects into the database.
      * #### Functions (parameters/types) 
           |Function | Parameters |
           | ------------- |:-------------:| 
           | aggregate | aggregate  |


