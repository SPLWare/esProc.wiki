We are naturally interested in order-related operations which include calculating the rate of last period or YOY. This article is focused on comparing the order-related operations between Python and SPL.

 

## Sorting 

Sorting is the most common order-related operation, for example:

 

### Sort stock 000062 by date.
 

The data of the stock are as follows:

<img src="http://img.raqsoft.com.cn/docx/1644215699318100.png">

 

**Python**

<table>
 <tbody>
  <tr>
   <td>import pandas as   pd<br>
stock_file="D:/data/STOCKS.csv"<br>
stock_data=pd.read_csv(stock_file,dtype={'STOCKID':'object'})<br>
stock_62=stock_data.query('STOCKID=="000062"').copy()<br>
stock_62["DATE"]=pd.to_datetime(stock_62["DATE"])<br>
stock_62.sort_values(by="DATE",inplace=True)<br>
print(stock_62)</td>
   <td>Import pandas<br>
The path of stock data<br>
Load the stock data<br>
Select the stock<br>
Convert the data type of date<br>
Sort by date<br>
 </td>
  </tr>
 </tbody>
</table>
 

Pandas provides the sort_values function to sort a certain column, and the function is very easy to operate.

 

**SPL**

<table>
 <tbody>
  <tr>
   <td><br></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>D:\data\STOCKS.csv</td>
   <td>/the path of stock data</td>
  </tr>
  <tr>
   <td>2</td>
   <td>=file(A1).import@tc(#1:string,#2,#3)</td>
   <td>/load the stock data</td>
  </tr>
  <tr>
   <td>3</td>
   <td>=A2.select(STOCKID=="000062")</td>
   <td>/select the stock</td>
  </tr>
  <tr>
   <td>4</td>
   <td>=A3.run(DATE=date(DATE,"yyyy/MM/dd"))</td>
   <td>/add the rate of rising/falling</td>
  </tr>
  <tr>
   <td>5</td>
   <td>=A3.sort(DATE)</td>
   <td>/sort</td>
  </tr>
 </tbody>
</table>
 

SPL uses the sort(...) function to perform the sorting.

 

Occasionally we need to sort multiple columns in different directions, for example:

 

### Sort all the stock data by ****code**** in ascending order and price in descending order.
 

**Python**

<table>
 <tbody>
  <tr>
   <td>#continue to use stock_data<br>
stock_sort2key=stock_data.sort_values(by=["STOCKID","CLOSING"],ascending=[1,0])<br>
print(stock_sort2key)</td>
   <td> <br>
Sort multiple columns in different directions
 </td>
  </tr>
 </tbody>
</table>
 

In the sort_values() function, the “by” and “ascending” parameters support multiple columns and sorting in different directions respectively, which is relatively easy.

 

**SPL**

<table>
 <tbody>
  <tr>
   <td><br></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>…</td>
   <td>/A2 is the stock information</td>
   <td><br></td>
  </tr>
  <tr>
   <td>7</td>
   <td>=A2.sort(STOCKID,-CLOSING)</td>
   <td>/load the stock data</td>
  </tr>
 </tbody>
</table>
 

SPL still uses the sort(...) function to perform multiple keys sorting in different directions, which is equally convenient.

 

## The position/index after sorting

 

The position information after sorting is also very important and may be used sometimes. For example:

 

### Calculate the rising rate of the three highest stock (code: 000062) prices.
 

**Python**

<table>
 <tbody>
  <tr>
   <td>#continue to use stock_62<br>
sort_pos=(-stock_62["CLOSING"]).argsort()<br>
max3pos=sort_pos.iloc[:3]<br>
stock_62s=stock_62.shift(1)<br>
max3CL=stock_62["CLOSING"].iloc[max3pos]<br>
max3CLs=stock_62s["CLOSING"].iloc[max3pos]<br>
max3_rate=max3CL/max3CLs-1<br>
print(max3_rate)</td>
   <td> <br>
Return the positions after sorting in reverse order by CLOSING<br>
Select the first 3 positions<br>
Move the stock information down for one line<br>
The prices of the three highest CLOSING<br>
The prices one day before the three highest CLOSING<br>
The rising rates of the three highest CLOSING
 </td>
  </tr>
 </tbody>
</table>
 

The argsort(...) function in Python returns the position information after sorting. Since neither is there loop function in Python nor can we use the position information to calculate in the loop, we can only first find the three highest stock prices, then find the stoke prices of the day before the three highest ones, and calculate both to get the rising rate, which is a bit convoluted and burdensome.

 

**SPL**

<table>
 <tbody>
  <tr>
   <td><br></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>…</td>
   <td>/A3 is the stock information of stock 000062 </td>
   <td><br></td>
  </tr>
  <tr>
   <td>9</td>
   <td>=A3.psort@z(CLOSING)</td>
   <td>/the sorting positions of stock prices</td>
  </tr>
  <tr>
   <td>10</td>
   <td>=A9.m(:3)</td>
   <td>/select the first 3 positions</td>
  </tr>
  <tr>
   <td>11</td>
   <td>=A3.calc(A10,if(#==1,null,CLOSING/CLOSING[-1]-1))</td>
   <td>/calculate the rising rate by position</td>
  </tr>
 </tbody>
</table>
 

The psort(...) function in SPL returns the position information from the smallest to largest, and @z option indicates the reverse order. The calc(...) function is a positioning calculation, which uses the position and relative position of the members to perform the calculation. CLOSING[-1] indicates the previous member of the current member.

 

We can also use the ptop(...) function to calculate the position information of the three highest stock prices, which spares a full sorting and is more effective. The code is rewritten as follows: A9 is no longer needed; A10=A3.ptop(-3,CLOSING); A11 calculates as normal.

 

By extension, what do Python and SPL do when we need to use multiple columns of position information in different directions?

 

### Calculate the position/index after sorting by the stock code in ascending order and stock price in descending order.
 

**Python**

<table>
 <tbody>
  <tr>
   <td>#continue to use stock_data<br>
import numpy as np<br>
sort2key_pos=np.lexsort((-stock_data["CLOSING"],stock_data["STOCKID"]))<br>
print(sort2key_pos)</td>
   <td> <br>
Import numpy<br>
The sorted positions/indexes of<br> multiple columns in different directions<br>
 </td>
  </tr>
 </tbody>
</table>
 

Here Python uses another new function, lexsort(...), which is not in Pandas but Numpy library. The normal logic is to first sort by STOCKID in ascending order and then by CLOSING in descending order, usually the order of importance descending from left to right, but Python has to put the first-sorted STOCKID at the end, followed by CLOSING; if three or more columns need to be sorted, the importance will be descended from right to left, which is against the natural logic. In addition, this function has no parameter for reverse order which can only be represented by a minus sign “-”. However, Python dose not support the minus sign on strings, which will report an error if there exists one. Therefore, the lexsort() function will not work if the calculation is to sort by STOCKID in descending order and by CLOSING in ascending order, we have to use another method. You can try the following code and find what will happen in Python:

 

np.lexsort((stock_data["CLOSING"],-stock_data["STOCKID"]))

 

**SPL**

<table>
 <tbody>
  <tr>
   <td><br></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>…</td>
   <td>/A2 is the stock information</td>
   <td><br></td>
  </tr>
  <tr>
   <td>13</td>
   <td>=A2.psort(STOCKID,-CLOSING)</td>
   <td>/the sorted positions/indexes of multiple columns in different directions</td>
  </tr>
 </tbody>
</table>
 

In SPL, the whole calculation is much more easier. Like the sort function, the psort() function is used to return the sorted positions naturally. And SPL supports the minus sign in strings (-STOCKID is sorted in reverse order).

 

## Adjacent record reference

During data analysis, we often refer to the adjacent records in a certain order to calculate. For example:

 

### Calculate the daily rate of rising/falling for stock 000062.
 

**Python**

<table>
 <tbody>
  <tr>
   <td>#continue to use stock_62 of the previous example<br>
stock_62s=stock_62["CLOSING"].shift(1)<br>
stock_62["RATE"]=stock_62["CLOSING"]/stock_62s-1<br>
print(stock_62)</td>
   <td> <br>
The closing price of the previous day<br>
Calculate the rate of rising/falling<br>
 </td>
  </tr>
 </tbody>
</table>
 

The shift(n) function in Python moves n rows of data, and the parameter n can be a positive or negative number, for instance, 1 is to move down one row; -1 is to move up one row. In this way, we can use the moved data to calculate with the current row.

 

**SPL**

<table>
 <tbody>
  <tr>
   <td><br></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>…</td>
   <td>/A3 is the stock information of stock 000062</td>
   <td><br></td>
  </tr>
  <tr>
   <td>15</td>
   <td>=A3.derive(if(#==1,null,CLOSING/CLOSING[-1]-1):RATE)</td>
   <td>/add the rate of rising/falling</td>
  </tr>
 </tbody>
</table>
 

In SPL, the CLOSING[-1] in the loop function is the CLOSING value of the record that is 1 unit before the current record (i.e., the previous record), CLOSING[-1]=~[-1].CLOSING, which is the same as CLOSING[-1] in the above example.

 

SPL uses the relative positions to perform such operations and does not move all the rows like Python, which is simple in syntax and effective in performance.

 

Moving average is also a common operation, for example:

 

### Calculate the moving average of 5 consecutive trading days for stock 000062.
 

**Python**

<table>
 <tbody>
  <tr>
   <td>#continue to use stock_62<br>
stock_62["MAVG"]=stock_62["CLOSING"].rolling(5,min_periods=1).mean()<br>
print(stock_62)</td>
   <td> <br>
Calculate the moving average</td>
  </tr>
 </tbody>
</table>
 

The rolling() function can calculate the moving average easily, and the result is an object, which needs to be followed by an aggregation function subsequently. If following function is “mean”, it calculates the moving average; if “sum” function follows, it calculates the moving sum. And “object” is a bit difficult to understand. In addition, although calculating the average of the previous row and the 5 adjacent rows is the same kind of operation, Python actually uses two unrelated functions, “shift” and “rolling” respectively, to calculate them.

 

**SPL**

<table>
 <tbody>
  <tr>
   <td><br></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>…</td>
   <td>/A3 is the stock information of stock 000062</td>
   <td><br></td>
  </tr>
  <tr>
   <td>17</td>
   <td>=A3.derive(CLOSING[-4:0].avg():DAY5)</td>
   <td>/moving average</td>
  </tr>
 </tbody>
</table>
 

SPL still uses the form of CLOSING[...] to implement the calculation except that [-4:0] indicates all the records from the previous 4<sup>th</sup> rows to the current row. CLOSING[-4:0]=\~[-4:0].(CLOSING). The form of adjacent record reference is accordant and very easy to understand and memorize. This is also consistent with the use of \~[...] in sequence, which is described in the “Adjacent reference” section of <a href="http://c.raqsoft.com/article/1643534086482">*Python vs. SPL -- Loop Function*</a>.

 

## Summary

There are abundant functions about order-related operations in Python, but they are relatively simple and rough. For instance, there is no relative positions, and the functions have to move the whole data up or down or even use an object to replace them; the functions for calculating positions are also weak, some of which need to be hard-coded or “detoured”, making both coding and executing much less efficient. These functions are designed chaotically and difficult to memorize.

 

On the contrary, SPL performs professionally in terms of order-related operations. It has plenty of functions for order-related operations and gets both absolute and relative positions easily in the loop. The functions are also elaborately designed such as (sort,psort), (select,pselect), (max,pmax,maxp), (top,ptop), etc., and they are similar in syntax and form, so using them is like building Legos. It is easy to write all kinds of complex code (houses, airplanes and other complex shapes) after knowing a few atomic functions (basic block shapes).