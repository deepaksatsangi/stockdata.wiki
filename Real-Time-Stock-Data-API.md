Welcome to the stockdata wiki!

Endpoint: https://21q4zfjyva.execute-api.us-east-1.amazonaws.com/stg/

Method: POST

Sample:RequestBody:

___`{`___

___`"symbol": "GOOG",`___

___`"periodType": "year",`___

___`"period": "1",`___

___`"frequencyType": "daily",`___

___`"frequency": 1`___

___`}`___



For **periodType**: <p> 
Valid values are `day, month, year, or ytd` (year to date)



For **period**:<p>

* If periodType is day: valid period values `1, 2, 3, 4, 5, 10`
* If periodType is month: valid period values `1, 2, 3, 6`
* If periodType is year: valid period values `1, 2, 3, 5, 10, 15, 20`
* If periodType is ytd: valid period value `1`



For **frequencyType**: Valid frequencyTypes by periodType <p>

* If periodType is day: frequencyType valid value `minute`
* if periodType is month: frequencyType valid value `daily, weekly`
* if periodType is year: frequencyType valid value `daily, weekly, monthly`
* ytd: `daily, weekly`



For **frequency**: Valid frequencies by frequencyType <p>

* if frequencyType is minute: valid values are `1, 5, 10, 15, 30`
* if frequencyType is daily:valid value is `1`
* if frequencyType is weekly: valid value is `1`
* if frequencyType is monthly: valid value is `1`
