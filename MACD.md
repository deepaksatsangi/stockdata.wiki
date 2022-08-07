# What Is Moving Average Convergence Divergence (MACD)?
MACD is used by a lot of traders since it captures multiple aspects of stock performance. It not only helps identify trends but can also measure momentum. It involves a lot more components than the technical indicators we have seen before.

MACD has 3 basic information. We will explain one by one all 3 of them.
* MACD Line = (12-day EMA – 26-day EMA)
* Signal Line = 9-day EMA of MACD Line
* MACD Histogram = MACD Line – Signal Line

MACD Chart looks like this where:
The Blue line is the MACD line, the Orange line is Signal Line and Green/Red is MACD Histogram

![Screen Shot 2022-08-06 at 12 02 45 PM](https://user-images.githubusercontent.com/85037096/183256735-c860a01a-cf6b-4fb5-acfe-f047a55ff10d.png)



So we need to know how to get 12-day EMA and 26-day EMA first. 
## But what is EMA (Exponential Moving Average)? 
The EMA is designed to improve on the idea of an [SMA](https://www.investopedia.com/terms/s/sma.asp) by giving more weight to the most recent price data. 
So what is SMA (Simple Moving Average), SMA is a simple average only - is an arithmetic [moving average](https://www.investopedia.com/terms/m/movingaverage.asp) calculated by adding recent prices and then dividing that figure by the number of time periods in the calculation average.

Now how to add more weight to SMA to get EMA. Basically, the formula for calculating the EMA is a matter of using a multiplier and starting with the SMA. The formula for calculating the weighting multiplier looks like this:
> * Weighted multiplier (or just call multiplier) = 2÷(selected time period+1)
> * =2÷(10+1)
> * =0.1818
> * =18.18%

In this case, we took 10 as the selected time period.

Finally, the following formula is used to calculate the current EMA:

`EMA = Closing price * multiplier + EMA (previous day) * (1-multiplier)`

We will get the Closing price of the stock from an API - refer Real-Time Stock Data API page.
See below a sample of the daily closing price. So the EMA of the last 26 records and EMA of the last 12 records are taken to calculate MACD.

![Screen Shot 2022-08-06 at 10 54 20 AM](https://user-images.githubusercontent.com/85037096/183254282-b5a7f87b-abc9-4412-ade7-28768723a3b6.png)

## Identifying Bullish and Bearish Signals

The MACD indicator is typically good for identifying three types of basic signals; Signal Line Crossovers, Zero Line Crossovers, and Divergence.
### Signal Line Crossover
> Bullish Signal Line Crossovers occur when MACD Line crosses above Signal Line.

> Bearish Signal Line Crossovers occur when MACD Line crosses below Signal Line.

> Signal Line and the MACD Histogram can be calculated also.

![Screen Shot 2022-08-07 at 3 09 33 PM](https://user-images.githubusercontent.com/85037096/183307166-0b6f26c1-ad26-4ef6-843e-79ae6874ce26.png)

IMPORTANT: The strength of the move is what determines the duration of the Signal Line Crossover. Understanding and being able to analyze move strength, as well as being able to recognize false signals, is a skill that comes with experience. A general interpretation of MACD is that when MACD is positive and the histogram value is increasing, then the upside momentum is increasing. When MACD is negative and the histogram value is decreasing, then downside momentum is increasing.

### Zero Line Crossovers
> Bullish Zero Line Crossovers occur when MACD Line crosses above the Zero Line and go from negative to positive.

> Bearish Zero Line Crossovers occur when MACD Line crosses below the Zero Line and goes from positive to negative.

Zero Line Crossovers have a very similar premise to Signal Line Crossovers. Instead of crossing the Signal Line, Zero Line Crossovers occur when the MACD Line crossed the Zero Line and either becomes positive (above 0) or negative (below 0).

The first type of Zero Line Crossover to examine is the Bullish Zero Line Crossover. Bullish Zero Line Crossovers occur when the MACD Line crosses above the Zero Line and go from negative to positive.

The second type of Zero Line Crossover to examine is the Bearish Zero Line Crossover. Bearish Zero Line Crossovers occur when the MACD Line crosses below the Zero Line and goes from positive to negative.

![Screen Shot 2022-08-07 at 3 11 10 PM](https://user-images.githubusercontent.com/85037096/183307212-95b2d0db-9a87-4253-bb99-042ccabf240f.png)

## Let's create an algorithm application for MACD
[Application-for-MACD](https://github.com/deepaksatsangi/stockdata/wiki/Application-for-MACD)

***

A good site to give all formulas in excel, refer to this one also - https://fairmontequities.com/how-to-calculate-the-macd/



​



