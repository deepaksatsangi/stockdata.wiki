If we want to predict stock price using MACD, we need to calculate MACD first (refer to the MACD page).


Application requirements:

# Backend application
* Create an AWS lambda function using Python or Java. It would accept the parameters
* * priceIndicator - valid values 'historical', 'current'
* * historicalDays - in case of priceIndicator 'historical' accept maximum 10 years (365 * 10) days; in case of 'current' make it optional.
* * symbol - valid values US stock symbols - no validation is needed, the response will fail from backend API (Real-Time Stock Data API) if the symbol is wrong.
* Save data into DynamoDb with 
* * symbol // stock symbol
* * date // the date for which the program ran, historical date.
* * price // actual price of the stock on that day
* * event // Bearish or Bullish or leave it blank
* * success //success is how much % it changes after the last Bearish or Bullish indicator: -1.0% or +0.5%
* * few more columns as below
![Screen Shot 2022-08-06 at 12 11 35 PM](https://user-images.githubusercontent.com/85037096/183257097-d941b2f9-a889-41f2-9326-2d21e8a47095.png)




# User Interface
* * Allow the user to add a stock symbol for which the user wanted to see bearish and bullish indicators. 
The user would also like to see how the indicator performed historically. 
* * So we have to run the indicator program for the last 2 years or 5 years whatever is given by the user. We will allow a backing for a maximum of 10 years.
* * Plot MACD chart with indicator sign bearish or bullish
![Screen Shot 2022-08-06 at 12 02 45 PM](https://user-images.githubusercontent.com/85037096/183256735-c860a01a-cf6b-4fb5-acfe-f047a55ff10d.png)
* * Below the chart raw data in the table.
* * Allow user to download the raw data in .csv file




