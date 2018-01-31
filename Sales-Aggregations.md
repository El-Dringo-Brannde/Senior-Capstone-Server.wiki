 ## Sales.js
--------- 

### Usage 
``` javascript
    let salesAggregator = require('./../Aggregations/sales.js')
    let salesAggregations = new salesAggregator(); 
    let barAgg = salesAggregations.cityBarGroupBy('portland', 'brand') // returns car sales by brand in Portland
```

### Description 
 - Used to help cut compartmentalize the lengthy aggregations in mongoDB. 

### Inherits 
- None
### Constructor Arguements
- None

## Functions
- ### `cityBarGroupBy(city<string>, group<string>)`
   - #### Parameters 
     - City: Specify which city to contain all sales too
     - Group: Specify what to group car sales by (Brand, color, etc). 
   - ##### Description
      - Aggregate car sales by group in a given city name, further grouped by months to be used in a bar graph. 
   - #### Aggregate Returns 
      - ``` json  
        "barChart": {
            "apache": [
                {
                    "sales": 80211.79,
                    "month": "February"
                }
            ],
            "coil": [
                {
                    "sales": 86875.11,
                    "month": "February"
                },
                {
                    "sales": 99197.96,
                    "month": "August"
                },
                {
                    "sales": 243359.19999999998,
                    "month": "October"
                }
            ],
        ```