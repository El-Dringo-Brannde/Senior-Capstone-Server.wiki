# AWS-Server Documentation and Class Structure
# --WILL DELETE SOON--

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

* ## logic
   * ### logger.js
      * #### Purpose
         *  The purpose of this file is the logic behind log the routes by UserID
      * #### Properties
         * This file requires mongoDB.js from the databases directory and lodash
         * Contains the _logger_ class and inherits the  _mongoDB_ class
         * _logger_ contains a function which does state tracking with the userID
      * #### Inherits
         * The _mongoDB_ class is inherited and contains a aggregate function which returns a (object representing the eventual completion or failure of an asynchronous operation
      * #### Functions (parameters/types) 
           |Function | Parameters | Type |
           | ------------- |:-------------:| -----:|
           | logRoute| req, userID | async |
   *  ### sales.js
      * #### Purpose
         *  This file contains the logic behind the sales route. When the sales route is hit, the logic goes through this file.
      * #### Properties
         * This file requires mongoDB.js, sales.js from aggregations, sales.js from utilities, sales.js from paramValidation
         * Contains the _sales_ class and inherits the  _mongo_ class from mongoDB
         * _sales_ class contains three functions that contain the logic behind the sales route
      * #### Inherits
         * mongoDB.js is required from the databases directory and the class _mongo_ is inherited 
         * The mongoDB contains a aggregate function which returns a (object representing the eventual completion or failure of an asynchronous operation
      * #### Functions (parameters/types) 
        *   | Function | Parameters | Types |
            | ------------- |:-------------:| -----:|
            | cityGroupBy      | city, grouping, user | async |
            | stateGroupBy   | state, grouping, user   |   async |
            | cityStateGroupBy |city, state, group, user|    async |

    * ### session.js
      * #### Purpose
         *  The purpose of this file is to contain the logic behind the session route.
      * #### Properties
         * contains the _sessionTracker_ class and includes the logic functions to add,get, and remove sessions
      * #### Functions (parameters/types) 
           |Function | Parameters |
           | ------------- |:-------------:|
           | addSession| sessionID | 
           | getSession| sessionID|  
           |removeSession| sessionID| 
           
    *  ### state.js
       * #### Purpose
          *  This file contains the logic behind updating state route. 
       * #### Properties
          * This file requires mongoDB.js and lodash
          * Contains the _state _ class and inherits the  _mongoDB_ class 
          * _state_ class contains a functions that will update state
       * #### Inherits
          * mongoDB.js is required from the databases directory and the class _mongo_ is inherited 
          * The mongoDB contains a aggregate function which returns a (object representing the eventual completion or failure of an asynchronous operation
       * #### Functions (parameters/types) 
        *   | Function | Parameters | Types |
            | ------------- |:-------------:| -----:|
            | updateState| req, userID | async |
      

* ## paramValidation
   * ### sales.js
      * #### Purpose
         *  The purpose of this file is to validate the parameters for data in the sales database.
      * #### Properties
         * This file requires express routes and the express validator, which are used for parameter validation
         * Contains the _salesValidator _ class which has 3 functions for validating city, state and cityState
      * #### Functions (parameters/types) 
           |Function | Parameters |
           | ------------- |:-------------:|
           | checkResult| req, res | 
           | state| - | 
           | city | - | 
           | cityState |- | 

* ## routes
   * ### sales.js
      * #### Purpose
         *  This file contains the [GET] route calls for sales
      * #### Properties
         * This file requires express routes and the express validator used during parameter validation. Requires the logic for sales, logger and states.
         *  sales, logger and states are called in the module.export
      * #### Functions (parameters/types) 
           |Function | Parameters |
           | ------------- |:-------------:|
           | sales |mongo, 'sales', socket| 
           | logger |mongo, 'queries', null| 
           | states|mongo, 'states', null| 
           | [GET] city data with a grouping filter| req, res | 
           | [GET] state data with a grouping filter| req, res| 
           | [GET] city state data with a grouping filter| req, res| 
    * ### session.js
      * #### Purpose
         *  This file contains the [POST] route call for session
      * #### Properties
         * This file requires express routes and the logic for session.
         * Uses [POST] to create a session 
         
      * #### Functions (parameters/types) 
           |Function | Parameters |
           | ------------- |:-------------:|
           | [POST]create | req, res | 
    
 * ### test.js
      * #### Purpose
         *  This file contains to test the [GET] route call which is expected to display "You did the thing!!!"
      * #### Properties
         * This file requires express routes 
         
         
      * #### Functions (parameters/types) 
           |Function | Parameters |
           | ------------- |:-------------:|
           | [GET] | req, res | 
* ## server
   * ### init.js
      * #### Purpose
         *  The purpose of this file is to initialize a connection to database
      * #### Properties
         * This file requires mongoURL from the config directory. 
         * uses "connect" to return a response as promise object
      * #### Functions (parameters/types) 
           |Function | Parameters |
           | ------------- |:-------------:|
           | mongo.connect|url, (err, database) | 
* ## test
  * --Need to Complete--
* ## utility (will redo)
   * ### sales.js
      * #### Purpose
         * The purpose of this file is to contain functions in a class that will help with the utility of sales 
      * #### Properties
         * contains the _salesUtility_ class which has classes to  change monthDate to month and group data into an object
      * #### Functions (parameters/types) 
           |Function | Parameters |
           | ------------- |:-------------:|
           | arrayToObject |arr | 
           | monthDateToMonth|monthNumber| 
           | pullGroupToObjectKey|mongoArray| 

* ## websockets
   * ### sockets.js 
      * #### Purpose
         * The purpose of this file is to receive the session ID from new Alexa sessions, and also create a new room
      * #### Properties
         * This file requires express, http of Server, and socket.io starting the socket
         * Contains the class _socketIO_ which contains functions to getRoom, newRoom, findRoom. Also has functions to return the socket. Also contains onInit when the instance is created and ready to be rendered.
      * #### Functions (parameters/types) 
           |Function | Parameters |
           | ------------- |:-------------:|
           | getRoom|id| 
           | newRoom|id| 
           | findRoom|id| 
           | getSocket|-| 
           | onInit |-|
    
   







