## Sales.js
--------

### Usage 
``` javascript 
   var sales = require('./../logic/sales');
   
   sales = new sales(mongo, 'sales', socket); 
```

### Description 
- This file contains the logic behind the sales route. When the sales route is hit, the logic goes through this file.

### Inherits 
- MongoDB 
- CRUD
- Aggregation/Sales
- utility/sales
- paramValidation/sales

### Inherited Functions
- ` update(selector, updateData) ` 
- ` insert(data) `
- ` read(query) `
- ` aggregate(aggregate) ` 
- ` salesAgg(mongo, collName, socket) `
- ` cityPieGroupBy(city, grouping) `
- ` cityBarGroupBy(city, grouping) `
- ` statePieGroupBy(state, grouping) `
- ` stateBarGroupBy(state, grouping) `
- ` cityStatePieGroupBy(city, state, group) `
- ` cityStateBarGroupBy(city, state, group) `

### Constructor Arguments 
- `mongo<MongoClient>` : Instantiated mongo instance, that is connected to a databse. 
- ` collName<string> ` : Collection to connect to in the database
- ` socket<socket> ` : socket used for passing the ` super ` call. 

## Functions 
 - ### `async cityGroupBy(city, grouping, user)`
   - #### Parameters
     - ` city ` : pass thecity
     - ` grouping `: grouping of data
     - ` user ` : Unique user that is sent from Alexa device. 
   - #### Description 
     - group by city
   - #### Returns 
     - ```  return {
         pieChart: pieObj,
         barChart: barObj,
         user: user
      }
        ```
 - ### `async  stateGroupBy(state, grouping, user)`
   - #### Parameters
     - ` state` : pass the state
     - ` grouping `: grouping of data
     - ` user ` : Unique user that is sent from Alexa device. 
   - #### Description 
     - group by state
   - #### Returns 
     - ```  return {
         pieChart: pieObj,
         barChart: barObj,
         user: user
      }
        ```
   - ### `cityStateGroupBy(city, state, group, user) `
   - #### Parameters
     - ` state` : pass the state
    - ` city` : pass the city
     - ` grouping `: grouping of data
     - ` user ` : Unique user that is sent from Alexa device. 
   - #### Description 
     - group by cityState
   - #### Returns 
     - ```  return {
         pieChart: pieObj,
         barChart: barObj,
         user: user
      }
        ```