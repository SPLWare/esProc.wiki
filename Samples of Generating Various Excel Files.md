【Abstract】

In real-world businesses, we often need to generate Excel files of various formats based on structured data of different sources. Those Excel formats include pure data export, export of huge amounts of data, specifying display properties, fill of fixed rows and columns, property display according to dynamic condition, groups with detailed data and aggregates, crosstab, etc. This article illustrates how to automatically implement the conversion from structured data to Excel data of different formats and gives sample programs in esProc SPL [Samples of Generating Various Excel Files](https://c.scudata.com/article/1600312426331?r=mars)!

---

In some data analysis jobs, we need to generate Excel files of required formats from structured data automatically by writing a program. The sources of structured data are different, such as queries, analyses and computations, data mining and data sampling. 

For each Excel format listed above, we offer the esProc SPL program and explain the implementation process. It’s convenient to export structured data to an Excel file in esProc SPL. esProc is the professional data computing engine based on Structured Process Language (SPL). The language boasts an all-round set of functions for exporting data to an Excel file. The source of the structured data isn’t our focus. We just assume that there is already a structured text file. 

 

## 1. Pure data export

### 1.1 Export to a new file

In this case, column headers will be exported to the first row in an Excel worksheet and data records to the rows directly after it. Each row contains a record. 

Example: To export data in an orders table to a new Excel file *orders.xlsx*, esProc SPL script is as follows:

<table>
 <tbody>
  <tr>
   <td>
</td>
   <td>A
</td>
   <td>Comment
</td>
  </tr>
  <tr>
   <td>1
</td>
   <td>=file("e:/txt/orders.txt":"UTF-8").import@t()  
</td>
   <td>Import data from *orders.txt*
</td>
  </tr>
  <tr>
   <td>2
</td>
   <td>=file("e:/excel/orders.xlsx").xlsexport@t(A1)  
</td>
   <td>Export the text data to an Excel file; @t option enables export column headers to the first row
</td>
  </tr>
 </tbody>
</table>


If the target Excel file doesn’t exist, the program will automatically create one. xlsexport() function can specify columns to be exported through a parameter. As no columns are specified in this example, all columns will be exported. We can also specify the name of the sheet to which is exported using a parameter. By default data is exported to the first sheet.

Below is part of *orders.xlsx*: 

<img src="http://img.raqsoft.com.cn/uploads/0917/16003122960000eb5.png"> 

 

### 1.2 Data appending 

To append data is to add new data at the end of an existing Excel file. There’s no need to export column headers in this case.

Example: To append new orders data of the current day to the existing *orders.xlsx*, esProc SPL script is as follows:

<table>
 <tbody>
  <tr>
   <td>
</td>
   <td>A
</td>
   <td>Comment
</td>
  </tr>
  <tr>
   <td>1
</td>
   <td>=file("e:/txt/aday.txt":"UTF-8").import@t()  
</td>
   <td>Import data from *aday.txt*
</td>
  </tr>
  <tr>
   <td>2
</td>
   <td>=file("e:/excel/orders.xlsx").xlsexport@a(A1)  
</td>
   <td>@a option enables adding data to the end of the existing table
</td>
  </tr>
 </tbody>
</table>


 

### 1.3 Exporting data to the specified sheet

Specify the name of sheet to which data will be exported.

Example: To export certain columns of orders data of Shantai company to Sheet Shantai in *orders.xlsx* and rename certain columns, esProc SPL script is as follows:

<table>
 <tbody>
  <tr>
   <td>
</td>
   <td>A
</td>
   <td>Comment
</td>
  </tr>
  <tr>
   <td>1
</td>
   <td>=file("e:/txt/orders.txt":"UTF-8").import@t()  
</td>
   <td>Import data from *orders.txt*
</td>
  </tr>
  <tr>
   <td>2
</td>
   <td>=A1.select(Company==“Shantai")  
</td>
   <td>Select data of Shantai company
</td>
  </tr>
  <tr>
   <td>3
</td>
   <td>=file(“e:/excel/orders.xlsx”).xlsexport@t(A2,ID,Company,OrderDate:Date,Amount:Money;”Shantai")  
</td>
   <td>Export four columns – ID, Company, OrderDate and Amount – to the sheet named Shantai and rename OrderDate column Date and Amount column Money
</td>
  </tr>
 </tbody>
</table>


Below is part of the *orders.xlsx* after data export:

<img src="http://img.raqsoft.com.cn/uploads/0917/1600312306000945d.png"> 

 

## 2. Export of huge amount of data

f the to be exported data can’t be wholly loaded into the memory at once, we need to read in data with the cursor in batches and then write it to an Excel file of OpenXml format (with the extension xlsx) in a stream style. This read/write method requires as few resources as possible. As Excel regulates that one sheet can hold 1048576 rows of data at most, a new sheet is needed to store data if the number of rows to be exported exceeds the limit. 

Example: To export data in a big orders table to *big.xlsx*, esProc SPL script is as follows:

<table>
 <tbody>
  <tr>
   <td>
</td>
   <td>A
</td>
   <td>Comment
</td>
  </tr>
  <tr>
   <td>1
</td>
   <td>=file("e:/txt/big.txt":"UTF-8").cursor@t()  
</td>
   <td>Read in text data with the cursor
</td>
  </tr>
  <tr>
   <td>2
</td>
   <td>=file("e:/excel/big.xlsx").xlsexport@st(A1)  
</td>
   <td>@s options enables exporting data in a stream style
</td>
  </tr>
 </tbody>
</table>


Below are the last rows of data in the result *big.xlsx*:

<img src="http://img.raqsoft.com.cn/uploads/0917/1600312314000d99a.png"> 

The Excel file receives a total of 123663 rows of data. You can export any number of rows to an Excel file using the above SPL program if there is enough disk space. 

 

## 3. Specifying display properties

We can specify a series of display properties, such as font, color, background color, text alignment type and display format, to make an Excel file looks attractive. To do this, we create the Excel file (the template), define the display properties and then export data to the file. 

Example: To export data of orders table to *orders.xlsx* and display data in the following format:

<img src="http://img.raqsoft.com.cn/uploads/0917/1600312324000a1e8.png"> 

As my aim is illustration instead of beauty, I set a lot of display properties here. Here we take the esProc script in section 1as an example:

Below is the result Excel file of the required display format:

<img src="http://img.raqsoft.com.cn/uploads/0917/16003123410009a18.png"> 

 

## 4. Fill of fixed rows and columns

Here’s a common scenario in data input business. There is an Excel file that has fixed format and number of rows and columns but that contains empty cells. We need to fill certain data to the empty cells. This requires a feature that enables inputting data to individual cells. 

Example: The following is an Excel sheet sent by a fund house to its branches. The branches are required to fill data in it and sent the form back to the parent company. 

<img src="http://img.raqsoft.com.cn/uploads/0917/1600312350000a074.png"> 

esProc SPL script:

<table>
 <tbody>
  <tr>
   <td>
</td>
   <td>A
</td>
   <td>B
</td>
   <td>C
</td>
   <td>D
</td>
   <td>E
</td>
   <td>F
</td>
  </tr>
  <tr>
   <td>1
</td>
   <td>Mengniu Funds
</td>
   <td>2017
</td>
   <td>3
</td>
   <td>58.2
</td>
   <td>364
</td>
   <td>300
</td>
  </tr>
  <tr>
   <td>2
</td>
   <td>8.5
</td>
   <td>50
</td>
   <td>200
</td>
   <td>100
</td>
   <td>400
</td>
   <td>200
</td>
  </tr>
  <tr>
   <td>3
</td>
   <td>182.6
</td>
   <td>76.3
</td>
   <td>43.7
</td>
   <td>28.5
</td>
   <td>16.4
</td>
   <td>
</td>
  </tr>
  <tr>
   <td>4
</td>
   <td>120
</td>
   <td>1.07
</td>
   <td>30
</td>
   <td>0.27
</td>
   <td>90
</td>
   <td>0.8
</td>
  </tr>
  <tr>
   <td>5
</td>
   <td>154
</td>
   <td>6
</td>
   <td>4
</td>
   <td>
</td>
   <td>
</td>
   <td>
</td>
  </tr>
  <tr>
   <td>6
</td>
   <td colspan="2">=file("e:/excel/result.xlsx")
</td>
   <td colspan="4">=A6.xlsopen()
</td>
  </tr>
  <tr>
   <td>7
</td>
   <td colspan="2">=C6.xlscell("B2",1;A1)
</td>
   <td colspan="2">=C6.xlscell("J2",1;B1)
</td>
   <td colspan="2">7
</td>
  </tr>
  <tr>
   <td>8
</td>
   <td colspan="2">=C6.xlscell("B3",1;D1)
</td>
   <td colspan="2">=C6.xlscell("G3",1;E1)
</td>
   <td colspan="2">8
</td>
  </tr>
  <tr>
   <td>9
</td>
   <td colspan="3">=C6.xlscell("B6",1;[A2:F2].concat("\t"))
</td>
   <td colspan="3">=C6.xlscell("H6",1;[A3:E3].concat("\t"))
</td>
  </tr>
  <tr>
   <td>10
</td>
   <td colspan="3">=C6.xlscell("B9",1;[A4:F4].concat("\t"))
</td>
   <td colspan="3">=C6.xlscell("B11",1;[A5:C5].concat("\t"))
</td>
  </tr>
  <tr>
   <td>11
</td>
   <td colspan="3">=A6.xlswrite(C6)
</td>
   <td>
</td>
   <td>11
</td>
   <td>=A6.xlswrite(C6)
</td>
  </tr>
 </tbody>
</table>


Suppose the data to-be-populated is ready (and stored in the first 5 rows). In the original form, the first 6 cells to be filled are separate and we have to fill them one by one. There are continuous empty cells on row 6. We can convert the to-be-populated data into a string delimited by \t and fill it to the empty cells continuously beginning from the specified cell. After all data is populated, write the Excel object stored in C6 back to the *result.xlsx*. 

Below is the finished *result.xlsx*:

<img src="http://img.raqsoft.com.cn/uploads/0917/160031235800085a7.png"> 

## 5. Property display according to dynamic condition

In this case, we want to display the cell properties dynamically according to the specified condition, such as displaying different background colors alternatively and showing cell color and font according to data values. To do this we need a mechanism that can define a conditional expression for displaying cell properties and get the desired properties by calculating the expression at the export. Such a mechanism in esProc is RaqReport. 

Example: Export orders data to *orders.xlsx* where two background colors of data rows display alternatively and where amounts above 2000 is displayed in red and those below 500 displayed in green.  

Open RaqReport designer and create a new report template *orders.rpx*, as shown below:

<img src="http://img.raqsoft.com.cn/uploads/0917/16003123700001e79.png"> 

In the report, the first row contains table title, the second row holds column headers, and the third row stored detailed data. 

Select all cells on the third row and enter background color expression as if(row()%2==0,-853778,-1) to define the two alternatively displayed colors. Select the last cell on the third row to set the display format as #.00 and enter foreground color expression as if(value()>2000,-65536,if(value()<500,-16711936,-16777216)) to display different font colors according to amounts. 

esProc SPL script:

<table>
 <tbody>
  <tr>
   <td>
</td>
   <td>A
</td>
   <td>Comment
</td>
  </tr>
  <tr>
   <td>1
</td>
   <td>=file("e:/txt/orders.txt":"UTF-8").import@t()
</td>
   <td>Import data from *orders.txt*
</td>
  </tr>
  <tr>
   <td>2
</td>
   <td>>report_config("e:/cfg/raqsoftConfig.xml")
</td>
   <td>Load the report environment configurations
</td>
  </tr>
  <tr>
   <td>3
</td>
   <td>=report_open("orders.rpx")
</td>
   <td>Open the desired report template
</td>
  </tr>
  <tr>
   <td>4
</td>
   <td>=report_run(A3;A1:"ds1")
</td>
   <td>Take A1’s table sequence as data set ds1 to pass to A3’s report for calculation
</td>
  </tr>
  <tr>
   <td>5
</td>
   <td>=report_exportXls@x(A3,"e:/excel/orders.xlsx")
</td>
   <td>Export the calculated report object in A3 to an Excel file
</td>
  </tr>
 </tbody>
</table>


Below is part of the final *order.xlsx*:

<img src="http://img.raqsoft.com.cn/uploads/0917/16003123770009baf.png"> 

 

## 6. Groups with detailed data &amp; aggregates

This format requires grouping data and displaying detailed data and aggregates for each group at export to the Excel file. We also need RaqReport to do this.

Example: Export orders data to *orders.xlsx* where data needs to be grouped by area and company to display detailed data and aggregates for each group. 

Open RaqReport designer to create a report template named *orders_group.rpx*, as shown below:

<img src="http://img.raqsoft.com.cn/uploads/0917/16003123850006e5f.png"> 

In the report, the first row contains table title and the second row holds column headers. A3 groups rows by area; B3 groups rows by company; C3, D3 and E3 display detailed data; and E5 calculates total amount for each area. 

esProc SPL script:

<table>
 <tbody>
  <tr>
   <td>
</td>
   <td>A
</td>
   <td>Comment
</td>
  </tr>
  <tr>
   <td>1
</td>
   <td>=file("e:/txt/orders.txt":"UTF-8").import@t()
</td>
   <td>Import data from *orders.txt*
</td>
  </tr>
  <tr>
   <td>2
</td>
   <td>>report_config("e:/cfg/raqsoftConfig.xml")
</td>
   <td>Load the report environment configurations
</td>
  </tr>
  <tr>
   <td>3
</td>
   <td>=report_open("orders_group.rpx")
</td>
   <td>Open the desired report template
</td>
  </tr>
  <tr>
   <td>4
</td>
   <td>=report_run(A3;A1:"ds1")
</td>
   <td>Take A1’s table sequence as data set ds1 to pass to A3’s report for calculation
</td>
  </tr>
  <tr>
   <td>5
</td>
   <td>=report_exportXls@x(A3,"e:/excel/orders.xlsx")
</td>
   <td>Export the calculated report object in A3 to an Excel file
</td>
  </tr>
 </tbody>
</table>


Below is part of the final *order.xlsx*:

<img src="http://img.raqsoft.com.cn/uploads/0917/16003123920000166.png"> 

 

## 7. Crosstab

RaqReport is also needed to export data as an Excel crosstab.

Example: Export orders data to *orders.xlsx* of crosstab format where data needs to be displayed by both area and year.

Open RaqReport designer to create a report template named *orders_cross.rpx*, as shown below: 

<img src="http://img.raqsoft.com.cn/uploads/0917/1600312400000feba.png"> 

In the report, the first row contains table title. B2 groups rows by the year the order date belongs to; A3 groups rows by area; and B3 calculates total amount for each area. 

esProc SPL script:

<table>
 <tbody>
  <tr>
   <td>
</td>
   <td>A
</td>
   <td>Comment
</td>
  </tr>
  <tr>
   <td>1
</td>
   <td>=file("e:/txt/orders.txt":"UTF-8").import@t()
</td>
   <td>Import data from *orders.txt*
</td>
  </tr>
  <tr>
   <td>2
</td>
   <td>>report_config("e:/cfg/raqsoftConfig.xml")
</td>
   <td>Load the report environment configurations
</td>
  </tr>
  <tr>
   <td>3
</td>
   <td>=report_open("orders_cross.rpx")
</td>
   <td>Open the desired report template
</td>
  </tr>
  <tr>
   <td>4
</td>
   <td>=report_run(A3;A1:"ds1")
</td>
   <td>Take A1’s table sequence as data set ds1 to pass to A3’s report for calculation
</td>
  </tr>
  <tr>
   <td>5
</td>
   <td>=report_exportXls@x(A3,"e:/excel/orders.xlsx")
</td>
   <td>Export the calculated report object in A3 to an Excel file
</td>
  </tr>
 </tbody>
</table>


Below is part of the final *order.xlsx*:

<img src="http://img.raqsoft.com.cn/uploads/0917/16003124090006074.png"> 

Find more examples in <a href="https://c.scudata.com/article/1597645405441" rel="nofollow" target="_blank">SPL Cookbook</a>. 



