# What Is Moving Average Convergence Divergence (MACD)?
MACD is used by a lot of traders since it captures multiple aspects of stock performance. It not only helps identify trends but can also measure momentum. It involves a lot more components than the technical indicators we have seen before.

MACD has 3 basic information - MACD Line, Signal Line, and MACD Histogram. We will see one by one what that means.

## How to calculate MACD using historical data?
* MACD Line = (12-day EMA – 26-day EMA)
* Signal Line = 9-day EMA of MACD Line
* MACD Histogram = MACD Line – Signal Line

So we need to know how to get 12-day EMA and 26-day EMA first. 
## But what is EMA (Exponential Moving Average)? 
The EMA is designed to improve on the idea of an [SMA](https://www.investopedia.com/terms/s/sma.asp) by giving "more weight" to the most recent price data. 
So what is SMA (Simple Moving Average), SMA is a simple average only - is an arithmetic [moving average](https://www.investopedia.com/terms/m/movingaverage.asp) calculated by adding recent prices and then dividing that figure by the number of time periods in the calculation average.

Now how to add more weight to SMA to get EMA. Basically, the formula for calculating the EMA is a matter of using a multiplier and starting with the SMA. The formula for calculating the weighting multiplier looks like this:
> * Weighted "multiplier" = 2÷(selected time period+1)
> * =2÷(10+1)
> * =0.1818
> * =18.18%

In this case, we took 10 as the selected time period.

Finally, the following formula is used to calculate the current EMA:

EMA = Closing price * multiplier + EMA (previous day) * (1-multiplier)

![image](https://user-images.githubusercontent.com/85037096/183254158-e5be5838-7d7b-4ac6-8811-df6162f83bdd.png)

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:////Users/dsatsa000/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip.htm">
<link rel=File-List
href="file:////Users/dsatsa000/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_filelist.xml">
<!--[if !mso]>
<style>
v\:* {behavior:url(#default#VML);}
o\:* {behavior:url(#default#VML);}
x\:* {behavior:url(#default#VML);}
.shape {behavior:url(#default#VML);}
</style>
<![endif]-->
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding:0px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Arial Nova Cond Light", sans-serif;
	mso-font-charset:1;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{background:#FFC000;
	mso-pattern:black none;}
.xl66
	{background:#7030A0;
	mso-pattern:black none;}
.xl67
	{text-align:center;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



DATE | Close |   |   |   |   |  
-- | -- | -- | -- | -- | -- | --
2/11/21 | $      244.49 |   |   |   |   |  
2/12/21 | $      244.99 |   |   |   |   |  
2/16/21 | $      243.70 |   |   |   |   |  
2/17/21 | $      244.20 |   |   |   |   |  
2/18/21 | $      243.79 |   |   |   |   |  
2/19/21 | $      240.97 |   |   |   |   |  
2/22/21 | $      234.51 |   |   |   |   |  
2/23/21 | $      233.27 |   |   |   |   |  
2/24/21 | $      234.55 |   |   |   |   |  
2/25/21 | $      228.99 |   |   |   |   |  
2/26/21 | $      232.38 |   |   |   |   |  
3/1/21 | $      236.94 |   |   |   |   |  
3/2/21 | $      233.87 |   |   |   |   |  
3/3/21 | $      227.56 |   |   |   |   |  
3/4/21 | $      226.73 |   |   |   |   |  
3/5/21 | $      231.60 |   |   |   |   |  
3/8/21 | $      227.39 |   |   |   |   |  
3/9/21 | $      233.78 |   |   |   |   |  
3/10/21 | $      232.42 |   |   |   |   |   |   |   |  
 
  |   |  
 
3/11/21 | $      237.13 |   |  
3/12/21 | $      235.75 |   |  
3/15/21 | $      234.81 |   |  
3/16/21 | $      237.71 |   |  
3/17/21 | $      237.04 |   |   |   |   |  
3/18/21 | $      230.72 |   |   |   |   |  
3/19/21 | $      230.35 |   |   |   |   |  
3/22/21 | $      235.99 |   |   |   |   |  
3/23/21 | $      237.58 |   |   |   |   |  
3/24/21 | $      235.46 |   |   |   |   |  
3/25/21 | $      232.34 |   |   |   |   |  
3/26/21 | $      236.48 |   |   |   |   |  
3/29/21 | $      235.24 |   |   |   |   |  
3/30/21 | $      231.85 |   |   |   |   |  
3/31/21 | 3/31/21 | $      235.77 |   |   |   |   |  
3/31/21
  |   |   |   |   |   |  
  |   |   |   |   |   |  
  |   |   |   |   |   |  
  |   |   |   |   |   |  
MACD = EMA   (Price, 12) - EMA (Price, 26) |   |   |  
Signal =   EMA(MACD, 9) |   |   |   |   |  
MACD   histogram = MACD - Signal |   |   |   |  



</body>

</html>

​



