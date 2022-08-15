Create a User Interface, the landing page would not require any authentication or registration. The landing page will show a table of bearish and bullish indicators with a date when it was given and what is the % price increased for bullish and how much % the price decreased for bearish indicators. Keep following fields. Sort by Date descending.

_Symbol,    Date,    Indicator (Bullish or Bearish), Price,  Last Price,  Profit_ <br>
 _MSFT, 08/10/2022, Bullish,282,290,2.83%_
      
The UI will show historical signals of all stocks from the last 5 years, with % profit each time a bull signal was identified. For the user can click a link on the symbol to get full details of the last 5 years of data. 

The backend will be on AWS, it will run MACD for multiple stocks using lambda functions every day morning and give if there is any Bullish or Bearish signal for short/long term investment. So the programs that you are writing (one for MACD and one for backtesting) will be lambda functions on AWS. We will configure AWS CloudWatch (using CloudWatch cron expression) which will trigger the lambdas at a specific time every day in the morning for multiple stocks. Only stock symbols will be different, and the rest of the parameters will be the same. And it will save the results into the S3 bucket as a JSON object. 

Create an API to pull JSON object from S3 bucket for the Stock, accepting symbol and technical as 'MACD', the UI will pull those records from the API and display them