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
* * time // TBD
* * price // actual price of the stock on that day
* * indicator // Bearish or Bullish or leave it blank
* * success //success is how much % it changes after the last Bearish or Bullish indicator: -1.0% or +0.5%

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
	{white-space:normal;}
.xl66
	{mso-number-format:"Short Date";}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



DAY | DATE | Open | High | Low | Close | VOLUME | Value | EMA FAST | EMA SLOW | MACD | SIGNAL | Hist Green | Hist red | Event
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
1 | 8/2/17 | $    72.55 | $         72.56 | $         71.45 | $         72.26 | 26,499,158 | $         72.26 |   |   |   |   |   |   |  
2 | 8/3/17 | $  72.19 | $       72.44 | $       71.85 | $       72.15 | 18,214,424 | $       72.15 |   |   |   |   |   |   |  
3 | 8/4/17 | $    72.40 | $         73.04 | $         72.24 | $         72.68 | 22,578,952 | $         72.68 |   |   |   |   |   |   |  
4 | 8/7/17 | $  72.80 | $       72.90 | $       72.26 | $       72.40 | 18,705,681 | $       72.40 |   |   |   |   |   |   |  
5 | 8/8/17 | $    72.09 | $         73.13 | $         71.75 | $         72.79 | 22,044,587 | $         72.79 |   |   |   |   |   |   |  
6 | 8/9/17 | $  72.25 | $       72.51 | $       72.05 | $       72.47 | 22,213,410 | $       72.47 |   |   |   |   |   |   |  
7 | 8/10/17 | $    71.90 | $         72.19 | $         71.35 | $         71.41 | 24,734,461 | $         71.41 |   |   |   |   |   |   |  
8 | 8/11/17 | $  71.61 | $       72.70 | $       71.28 | $       72.50 | 21,443,675 | $       72.50 |   |   |   |   |   |   |  
9 | 8/14/17 | $    73.06 | $         73.72 | $         72.95 | $         73.59 | 20,096,592 | $         73.59 |   |   |   |   |   |   |  
10 | 8/15/17 | $  73.59 | $       73.59 | $       73.04 | $       73.22 | 19,181,402 | $       73.22 |   |   |   |   |   |   |  
11 | 8/16/17 | $    73.34 | $         74.10 | $         73.17 | $         73.65 | 18,150,402 | $         73.65 |   |   |   |   |   |   |  
12 | 8/17/17 | $  73.58 | $       73.87 | $       72.40 | $       72.40 | 22,977,519 | $       72.40 | 72.63 |   |   |   |   |   |  
13 | 8/18/17 | $    72.27 | $         72.84 | $         71.93 | $         72.49 | 18,761,491 | $         72.49 | 72.61 |   |   |   |   |   |  
14 | 8/21/17 | $  72.47 | $       72.48 | $       71.70 | $       72.15 | 17,734,767 | $       72.15 | 72.54 |   |   |   |   |   |  
15 | 8/22/17 | $    72.35 | $         73.24 | $         72.35 | $         73.16 | 14,343,674 | $         73.16 | 72.64 |   |   |   |   |   |  
16 | 8/23/17 | $  72.96 | $       73.15 | $       72.53 | $       72.72 | 13,766,507 | $       72.72 | 72.65 |   |   |   |   |   |  
17 | 8/24/17 | $    72.74 | $         72.86 | $         72.07 | $         72.69 | 17,098,282 | $         72.69 | 72.66 |   |   |   |   |   |  
18 | 8/25/17 | $  72.86 | $       73.35 | $       72.48 | $       72.82 | 12,794,301 | $       72.82 | 72.68 |   |   |   |   |   |  
19 | 8/28/17 | $    73.06 | $         73.09 | $         72.55 | $         72.83 | 14,569,715 | $         72.83 | 72.7 |   |   |   |   |   |  
20 | 8/29/17 | $  72.25 | $       73.16 | $       72.05 | $       73.05 | 11,478,382 | $       73.05 | 72.75 |   |   |   |   |   |  
21 | 8/30/17 | $    73.01 | $         74.21 | $         72.83 | $         74.01 | 16,897,801 | $         74.01 | 72.94 |   |   |   |   |   |  
22 | 8/31/17 | $  74.03 | $       74.96 | $       73.80 | $       74.77 | 27,652,811 | $       74.77 | 73.22 |   |   |   |   |   |  
23 | 9/1/17 | $    74.71 | $         74.74 | $         73.64 | $         73.94 | 21,736,161 | $         73.94 | 73.33 |   |   |   |   |   |  
24 | 9/5/17 | $  73.34 | $       73.89 | $       72.98 | $       73.61 | 22,242,384 | $       73.61 | 73.37 |   |   |   |   |   |  
25 | 9/6/17 | $    73.74 | $         74.04 | $         73.35 | $         73.40 | 16,535,785 | $         73.40 | 73.37 |   |   |   |   |   |  
26 | 9/7/17 | $  73.68 | $       74.60 | $       73.60 | $       74.34 | 17,471,200 | $       74.34 | 73.52 | 72.98 |   |   |   |   |  
27 | 9/8/17 | $    74.33 | $         74.44 | $         73.84 | $         73.98 | 14,703,816 | $         73.98 | 73.59 | 73.05 | 0.54 |   |   |   |  
28 | 9/11/17 | $  74.31 | $       74.95 | $       74.31 | $       74.76 | 17,910,383 | $       74.76 | 73.77 | 73.18 | 0.59 |   |   |   |  
29 | 9/12/17 | $    74.76 | $         75.24 | $         74.37 | $         74.68 | 14,394,850 | $         74.68 | 73.91 | 73.29 | 0.62 |   |   |   |  
30 | 9/13/17 | $  74.93 | $       75.23 | $       74.55 | $       75.21 | 13,380,802 | $       75.21 | 74.11 | 73.43 | 0.68 |   |   |   |  
31 | 9/14/17 | $    75.00 | $         75.49 | $         74.52 | $         74.77 | 15,733,914 | $         74.77 | 74.21 | 73.53 | 0.68 |   |   |   |  
32 | 9/15/17 | $  74.83 | $       75.39 | $       74.07 | $       75.31 | 38,578,441 | $       75.31 | 74.38 | 73.66 | 0.72 |   |   |   |  
33 | 9/18/17 | $    75.23 | $         75.97 | $         75.04 | $         75.16 | 23,306,959 | $         75.16 | 74.5 | 73.77 | 0.73 |   |   |   |  
34 | 9/19/17 | $  75.21 | $       75.71 | $       75.01 | $       75.44 | 16,093,344 | $       75.44 | 74.64 | 73.89 | 0.75 |   |   |   |  
35 | 9/20/17 | $    75.35 | $         75.55 | $         74.31 | $         74.94 | 21,587,878 | $         74.94 | 74.69 | 73.97 | 0.72 | 0.67 | 0.05 |   | Bullish SLC
36 | 9/21/17 | $  75.11 | $       75.24 | $       74.11 | $       74.21 | 19,186,140 | $       74.21 | 74.62 | 73.99 | 0.63 | 0.66 |   | -0.03 | Bearish SLC
37 | 9/22/17 | $    73.99 | $         74.51 | $         73.85 | $         74.41 | 14,111,365 | $         74.41 | 74.59 | 74.02 | 0.57 | 0.64 |   | -0.07 |  
38 | 9/25/17 | $  74.09 | $       74.25 | $       72.92 | $       73.26 | 24,149,163 | $       73.26 | 74.39 | 73.96 | 0.43 | 0.6 |   | -0.17 |  
39 | 9/26/17 | $    73.67 | $         73.81 | $         72.99 | $         73.26 | 18,019,577 | $         73.26 | 74.22 | 73.91 | 0.31 | 0.54 |   | -0.23 |  
40 | 9/27/17 | $  73.55 | $       74.17 | $       73.17 | $       73.85 | 19,565,135 | $       73.85 | 74.16 | 73.91 | 0.25 | 0.48 |   | -0.23 |  
41 | 9/28/17 | $    73.54 | $         73.97 | $         73.31 | $         73.87 | 10,883,787 | $         73.87 | 74.12 | 73.91 | 0.21 | 0.43 |   | -0.22 |  
42 | 9/29/17 | $  73.94 | $       74.54 | $       73.88 | $       74.49 | 17,079,114 | $       74.49 | 74.18 | 73.95 | 0.23 | 0.39 |   | -0.16 |  
43 | 10/2/17 | $    74.71 | $         75.01 | $         74.30 | $         74.61 | 15,304,762 | $         74.61 | 74.25 | 74 | 0.25 | 0.36 |   | -0.11 |  
44 | 10/3/17 | $  74.67 | $       74.88 | $       74.20 | $       74.26 | 12,190,403 | $       74.26 | 74.25 | 74.02 | 0.23 | 0.33 |   | -0.1 |  
45 | 10/4/17 | $    74.00 | $         74.72 | $         73.71 | $         74.69 | 13,317,681 | $         74.69 | 74.32 | 74.07 | 0.25 | 0.31 |   | -0.06 |  
46 | 10/5/17 | $  75.22 | $       76.12 | $       74.96 | $       75.97 | 21,195,261 | $       75.97 | 74.57 | 74.21 | 0.36 | 0.32 | 0.04 |   | Bullish SLC



</body>

</html>


# User Interface
* * Allow the user to add a stock symbol for which the user wanted to see bearish and bullish indicators. 
The user would also like to see how the indicator performed historically. 
* * So we have to run the indicator program for the last 2 years or 5 years whatever is given by the user. We will allow a backing for a maximum of 10 years.
* * Plot MACD chart with indicator sign bearish or bullish
![Screen Shot 2022-08-06 at 12 02 45 PM](https://user-images.githubusercontent.com/85037096/183256735-c860a01a-cf6b-4fb5-acfe-f047a55ff10d.png)
* * Below the chart raw data in the table.
* * Allow user to download the raw data in .csv file




