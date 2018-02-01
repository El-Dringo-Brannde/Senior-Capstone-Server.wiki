 ## Sales.js
--------- 

### Usage 
``` javascript
    let salesUtility = require('./../utility/sales');
     this.utility = salesUtility;
     pieObj = this.utility.arrayToObject(pieRes)
```

### Description 
 - The purpose of this file is to contain functions in a class that will help with the utility of sales. Contains the salesUtility class which has classes to change monthDate to month and group data into an object.

### Inherits 
- None
### Constructor Arguements
- None

## Functions
- ### `arrayToObject(arr)`
   - #### Parameters 
     - arr: Array that is passed
   - ##### Description
      - Passes array and returns an object
   - #### Returns 
      - Object rv

- ### ` monthDateToMonth(monthNumber<int>)`
   - #### Parameters 
     - monthNumber: Integer value of month
   - ##### Description
      - Takes in the month number and returns the month
   - #### Returns 
      - Month
- ### ` pullGroupToObjectKey(mongoArray)`
   - #### Parameters 
     - mongoArray:Array of the data
   - ##### Description
      - Takes in the array of data and returns an object
   - #### Returns 
      - Object newObj