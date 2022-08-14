
## Buy The Stock
Provide a capability to do the backtesting of MACD bullish and bearish indicators starting from the beginning (the start date). Assume if the user might have bought the stock whenever the bull indicator came in the last 5 years, then how much profit or loss the user might have made to date. In the backtesting, the user can configure to buy every time the Bull indicator comes and sell it when x% of profit is gained or x% of losses incurred. 

_NOTE: It is a different module for backtesting a strategy. For this module use the .csv file or the saved data generated before from the MACD module._ 

The user will provide the following parameters:

* `symbol` // for example "MSFT",
* `periodType` // for example "year",
* `period` // for example "5",
* `frequencyType` // for example "daily",
* `frequency` // for example 1

The above parameters will be used to get MACD data. Below additional parameters are used for backtesting the user strategy

* `beginningBalance` // for example $10,0000. Give a default value of $100,000 - this indicates how much money the user has in his account. 
* `strategy` // valid value: BuyStockOnBull // we will have more valid values later
* `quantity` // Give values in number (100 or 200 or 50 etc.), how many stocks to buy when the bull indicator comes
* `exitOnProfit` // Give values in percentage (15% or 10% or 5%). Sell when what % profit is gained. For example, if the stock was bought at $100.00 when the bull indicator came, the user can configure it to sell it at 15% profit - i.e. when it reaches $115.00
* `beginningStopLoss` // Give values in percentage (15% or 10% or 5%). For example, if the user configures as a 10% stop loss or until the Bearish indicator comes. That means selling the stock at $90.00 or whenever the bearish indicator comes. 
* `trailingStopLoss` // Give values in percentage (15% or 10% or 5%). It overrides the beginning stop loss (if provided). 
A trailing stop-loss is a type of market order that sets a stop-loss at a specific percentage below a stock's market price, rather than on a single value. The stop-loss then trails behind the stock as its price moves. 
For example, if the stock price is $100.00 when you bought it (you bought it because of a bullish indicator) and TrailingStopLoss is given as 5%, the stock moves above $100 keeping the latest values for the calculation of 5%. That means if the stock reaches $110, now 5% TrailingStopLoss means 5% of 110 i.e. sell it when it reaches $105.50. So stop loss started from $95 and now it reached to $105.50 because the profit continues. NOTE: You keep the highest values of the stock for trailing stop loss calculation - that means if it reaches $110.00 that becomes the value but now the stock started to go down, you will wait till the trailing stop loss hits from the highest saved value $110.



Generate the .csv file for now for testing purposes. When we start saving into the database then generate .csv file from UI on user's request.
Give the file name as Symbol+MACD+Strategy // i.e. MSFT-MACD-BuyStockOnBull.csv. Get all MACD columns and add additional columns like:
* `ProfitAndLoss` // calculated $ value of the profit (positive value) or loss (negative value)
* `Balance` // profit (positive value) or loss (negative value) is added into balance. Take the BeginningBalance to start with.
* `Strategy` // strategy name i.e. BuyStockOnBull



## Buy/Sell CALL/PUT Options
Same as buying the stock here the user is buying the CALL Option for the bull indicator and the PUT option for the bearish indicator.
...More details will be documented later...
