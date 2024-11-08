When processing Excel data, there is an important requirement to filter and extract data that meets one's own requirements. Of course, we can use Excel's filtering function to filter and copy the data that meets the conditions. However, the Excel filtering function only filters out static values. When there are new or modified filtering criteria or source data, we need to constantly repeat the filtering and copying operation. Especially when the source data changes and cannot be automatically updated, it is easy to encounter the problem of referencing incorrect data. To solve this problem, Excel also has VLOOKUP available, but VLOOLUP is too complex to write, and the readability of formulas is also poor. When extracting multiple columns, it is necessary to repeatedly write multiple formulas, and extracting multiple rows is simply impossible.

Here we introduce a very useful Excel plugin SPL, which can handle various complex Excel operations. Using it to filter and extract data is easy to operate, the extracted data can be automatically updated, and the formula writing is in line with natural logic, completed in one go. Using SPL to assist Excel calculations doubles work efficiency in seconds.

For example, the daily sales data of several products are as follows:


![image001png](https://img.scudata.com.cn/file/2023/09/df506d94bfd44e0aae7e585650beec5d_image001.png)

We use this data as the basis to implement several different methods of data filtering, copying and extraction.

## Example 1: Extraction after simple conditional data filtering 

In the above data, identify data with daily sales exceeding 90000 yuan.

The operation method is very simple. Enter the code in the blank cell F1 in Excel:

```
=spl("=E(?).select(Sales>90000)",A1:C2401)
```

As shown in the figure


![image002jpg](https://img.scudata.com.cn/file/2023/09/45e924caba354921bac126a245106db9_image002.jpg)
  
Then press the ctrl-Enter key to return the search results:


![image003jpg](https://img.scudata.com.cn/file/2023/09/ce38941c48514cf3a35acde8717bdc7f_image003.jpg)


Explanation of the code:

**spl()** represents calling the SPL plugin function

**?** represents the parameter of the function, as in this code, the parameter value is A1:C2401

**E()** represents the table that needs to be operated on, and select() selects data that meets the criteria

Therefore, this code indicates that in table A1:C2401, filter out data with sales amount greater than 90000.

When the source data is modified, simply press ctrl-Enter to execute the code of cell F1, the result is automatically updated and there is no need for a new operation.

For example, the sales value of the first data item in the source data is 51919, which is a data less than 90000, so it is not in the filtering result. We change it to 90001, and then press ctrl-Enter to execute, as shown in the figure below, this data appears in the filtering result.

Before data modification:


![image004jpg](https://img.scudata.com.cn/file/2023/09/37ed483953d54e1287d096cab0c9b7b0_image004.jpg)


After data modification:


![image005jpg](https://img.scudata.com.cn/file/2023/09/588010d7fe174a248ce57c874d62bacc_image005.jpg)


## Example 2: Extraction after complex conditional data filtering 

Identify data with product name 'Chang' and daily sales exceeding 90000 yuan.

Simply add conditions in the select() function:
```
=spl("=E(?).select(ProductName==""Chang""&& Sales>90000)",A1:C2401)
```
Return result:


![image006jpg](https://img.scudata.com.cn/file/2023/09/db1f817295d6428d89d624f8b58005a3_image006.jpg)


If the conditions for the next data extraction change, simply modify the conditions in select(), and there is no need for a repeated operation.

## Example 3: Extracting after filtering with categorical summary values 

Identify daily sales data with a daily total sales amount exceeding 300000 yuan and extract it.

Unlike Example 1 and Example 2, the daily total sales amount does not exist in the original data and needs to be calculated before filtering.

The total daily sales amount is the sum of the daily sales of various products, which can be grouped by date. Group data by date, calculate the sum of each group, and filter based on the sum value.
```
=spl("=E(?1).group(OrderDate).select(~.sum(Sales)>300000).conj()",A1:C2401)
```
Return result:


![image007jpg](https://img.scudata.com.cn/file/2023/09/f8fc7f3059bf40f495c04aa20aded538_image007.jpg)


**group()** is a grouping function, representing grouping by date here. Then calculate the daily total sales for each group and select the group with a value greater than 300000.

## Example 4: Extract after searching for the maximum value 

Find the data with the highest daily sales amount.
```
=spl("=E(?).maxp@a(Sales)", A1:C2401)
```
Return:


![image008jpg](https://img.scudata.com.cn/file/2023/09/2d1ced4738ff443992130e313ed427b3_image008.jpg)


**maxp@a()** represents returning all maximum values.

## Example 5: Extract after searching for the top N data. 

Find the dates with daily sales amount ranking top5.
```
=spl("=E(?).sort(Sales:-1).to(5)", A1:C2401)
```
Return result:


![image009jpg](https://img.scudata.com.cn/file/2023/09/ea75b79086c94a23ad15758c6e418195_image009.jpg)


**sort()**  is a sorting function, where -1 represents descending order, and to(5) represents getting the top 5 pieces of data.

Using the SPL plugin to filter and extract data is simple, convenient, and efficient, and there are also rich Excel operation cases that can be referenced: [esProc Desktop and Excel Processing](http://c.raqsoft.com/article/1651916536524), to help you easily solve various Excel problems in the workplace.

SPL download address: [esProc Desktop Download](http://www.scudata.com/download-Desktop/)

Plugin Installation Method: [SPL XLL Installation and Configuration](http://c.raqsoft.com/article/1652061135502)