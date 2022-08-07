If we want to predict stock price using MACD, we need to calculate MACD first (refer to the MACD page).


Application requirements:

![MACD-App-Flow drawio](https://user-images.githubusercontent.com/85037096/183307751-aa233749-f967-412e-9da4-ba94e16ddfc4.png)

# Backend application
* Create an AWS lambda function using Python or Java. It would accept the parameters
Example:
*   "symbol": "MSFT",
*   "periodType": "year",
*   "period": "5",
*   "frequencyType": "daily",
*   "frequency": 1


* Save data into DynamoDb with 
* * symbol // stock symbol
* * date // the date for which the program ran, historical date.
* * price // actual price of the stock on that day
* * event // Bearish or Bullish or leave it blank
* * success //success is how much % it changes after the last Bearish or Bullish indicator: -1.0% or +0.5%
* * few more columns as below
![Screen Shot 2022-08-06 at 12 11 35 PM](https://user-images.githubusercontent.com/85037096/183257097-d941b2f9-a889-41f2-9326-2d21e8a47095.png)





