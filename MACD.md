# What Is Moving Average Convergence Divergence (MACD)?
MACD is used by a lot of traders since it captures multiple aspects of stock performance. It not only helps identify trends but can also measure momentum. It involves a lot more components than the technical indicators we have seen before.

MACD has 3 basic information - MACD Line, Signal Line, and MACD Histogram. We will see one by one what that means.

## How to calculate MACD using historical data?
* MACD Line = (12-day EMA – 26-day EMA)
* Signal Line = 9-day EMA of MACD Line
* MACD Histogram = MACD Line – Signal Line

So we need to know how to get 12-day EMA and 26-day EMA first. 
## But what is EMA (Exponential Moving Average)? 
The EMA is designed to improve on the idea of an [SMA](https://www.investopedia.com/terms/s/sma.asp) by giving more weight to the most recent price data. SMA (Simple Moving Average) is a simple average only - is an arithmetic [moving average](https://www.investopedia.com/terms/m/movingaverage.asp) calculated by adding recent prices and then dividing that figure by the number of time periods in the calculation average.

Refer here for more details - https://www.investopedia.com/ask/answers/122314/what-exponential-moving-average-ema-formula-and-how-ema-calculated.asp

I can give a summary of it below.
The formula for calculating the EMA is a matter of using a multiplier and starting with the SMA. 
The formula for calculating the weighting multiplier looks like this:

\begin{aligned} \text{Weighted multiplier} &= 2 \div (\text{selected time period} + 1) \\ &= 2 \div (10 + 1) \\ &= 0.1818 \\ &= 18.18\% \\ \end{aligned} 
Weighted multiplier
​
  
=2÷(selected time period+1)
=2÷(10+1)
=0.1818
=18.18%
​



