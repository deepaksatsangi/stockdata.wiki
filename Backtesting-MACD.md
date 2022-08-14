Provide a capability to do the backtest MACD bullish and bearish indicators.

## Buy the stock
* Buy the stock on the Bull indicator, and sell the stock when x% profit is gained or x% loss is incurred.
The user will provide the following parameters:
* Symbol
* Beginning Balance in $
* Strategy type - BuyStock
* Buy Quantity // how much stocks to buy
* Sell on Profit // Sell when what % profit is gained. For example, if the stock was bought at $100.00 when the bull indicator came, the user can configure it to sell it at 15% profit - i.e. when it reaches $115.00
* TrailingStopLoss // A trailing stop-loss is a type of market order that sets a stop-loss at a specific percentage below an asset's market price, rather than on a single value. The stop-loss then trails behind the stock as its price moves. For example, if the stock price is $100.00 when you bought it (you bought it because of a bullish indicator) and TrailingStopLoss is given as 5%. So in this case, sell the stock when the stock reaches $95.00. But if the stock moves above $100 keep the latest values for the calculation of 5%. That means if the stock reaches $110, so now 5% TrailingStopLoss means 5% of 110 = sell it when it reaches $105.50. So stop loss started from $95 and now it reached to $105.50 because the profit continues.
 




## Buy/Sell CALL or PUT
