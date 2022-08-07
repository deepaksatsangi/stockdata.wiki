If we want to predict stock price using MACD, we need to calculate MACD first (refer to the MACD page).


# Application requirements:

## 1) Create MACD Records

![MACD-App-Flow drawio](https://user-images.githubusercontent.com/85037096/183307751-aa233749-f967-412e-9da4-ba94e16ddfc4.png)

* Create an AWS lambda function using Python or Java. It would accept the parameters
Example:
*   "symbol": "MSFT",
*   "periodType": "year",
*   "period": "5",
*   "frequencyType": "daily",
*   "frequency": 1

The goal of this application is to identify daily _Signal Line Crossover_ and _Zero Line Crossover_ and save them into a database or a file for further analysis. With the above parameters given in the example, we will get one record for one day - i.e. daily 1 record of MSFT stock price starting from the last 5 years till today. So we need to move forward a minimum of 26 days to grab 26 records (as per EMA calculation) in order to create MACD lines, Signal Lines, Histogram; and then continue for days forward and identify Signal Line Crossover and Zero Line Crossover. For daily create one record as per below and save the data into a database. The ID of the results can be a combination of all parameters above for example. id = `msftyear5daily1`. The next time again if you get the request we can create again and keep it in the database or S3 with the same id.


* Save data into DynamoDb with 
* * symbol // stock symbol
* * date // the date for which the program ran, historical data.
* * price // actual price of the stock on that day
* * event // Bearish or Bullish or leave it blank
* * success //success is how much % it changes after the last Bearish or Bullish indicator: -1.0% or +0.5%
* * few more columns as below
![Screen Shot 2022-08-06 at 12 11 35 PM](https://user-images.githubusercontent.com/85037096/183257097-d941b2f9-a889-41f2-9326-2d21e8a47095.png)

## 2) Send Alert

The application is also a lambda function on AWS which will be triggered to send the Bullish or Bearish indicator's alerts to the users who have subscribed for that. 

> Create lambda function and configure it to be invoked through an SQS message.

> Look for users who have subscribed for this type of alert, and generate SMS or email messages as per user preferences.

> Save sent alerts into the database - record it for the user id.

> The application will also generate another message for auto trade - i.e. for automatically placing the order. Note: this application will not create the order, it would only generate the message.




