Horizontal merging is also a common Excel problem encountered in work, and it is also quite troublesome to do in Excel, and many people do not know how to do it. For example, how to do one-on-one, how to do one-to-many, how to do with different number of rows, and how to do with multiple merge conditions. This article provides detailed solutions for these scenarios. And the method here is definitely the most efficient one that you have found.

Let's skip the formalities and get straight to business.

Firstly, we need to use a tool called esProc SPL, which is a software specifically designed to handle structured table data. It has powerful computing capabilities and is easy to use. After downloading, double-click to install. The examples in this article are all provided with source code and can be copied and pasted for use.

Download address: [ esProc Desktop Download ](http://www.scudata.com/download-Desktop) 

## 1. One on one merge

As shown in the figure, there are two tables, namely the price table and inventory table for certain meat products. Now, we need to merge the two tables horizontally.

Before merging:

Meats.xlsx
 
![imagepng](https://img.scudata.com.cn/file/2023/08/3167d2f8cbc24b19bef3a27b53979775_image.png)

MeatStock.xlsx
 
![imagepng](https://img.scudata.com.cn/file/2023/08/62c9dbc153414aab8ad8c795883187db_image.png)

### （1）Horizontal merge, retain all rows (full join)

Merge according to Name, retain all rows after merging

After merging:
 

![imagepng](https://img.scudata.com.cn/file/2023/08/4bfc4936f6c94fa1a8b69999c5d22486_image.png)


Implementation code:
	
| | A| 
| --- |  --- | 
| 1	| =file("Meats.xlsx").xlsimport@t()| 
| 2	| =file("MeatStock.xlsx").xlsimport@t()| 
| 3	| =join@f(A1:Price,Name;A2:Stock,Name)| 
| 4	| =A3.new([Price.Name,Stock.Name].ifn():Name,Stock.Stock,Stock.MinimumStock,Price.UnitPrice)| 
| 5	| =file("MeatsPriceStock.xlsx").xlsexport@t(A4)| 

A3 join@f() represents full join, retaining all rows

A4 The bold code means selecting non null Name values

### （2）Horizontal merge, only retaining duplicate rows (inner join)

Merge according to Name, only retaining rows common to both files

After merging:
 
![imagepng](https://img.scudata.com.cn/file/2023/08/85fc5b54e1474392883fb8bde83fb00a_image.png)

Implementation code:
	
| | A| 
| --- |  --- | 
| 1	| =file("Meats.xlsx").xlsimport@t()| 
| 2	| =file("MeatStock.xlsx").xlsimport@t()| 
| 3	| =join(A1:Price,Name;A2:Stock,Name)| 
| 4	| =A3.new(Stock.Name,Stock.Stock,Stock.MinimumStock,Price.UnitPrice)| 
| 5	| =file("MeatsPriceStock.xlsx").xlsexport@t(A4)| 

A3 inner join, retaining common rows

### （3）Only retain the rows of the first file (left join)

Merge according to Name, retain the rows of the first file after merging

After merging:
 
![imagepng](https://img.scudata.com.cn/file/2023/08/20a47ae3bbfe47b781fa225c832a52a6_image.png)

Implementation code:
	
| | A| 
| --- |  --- | 
| 1	| =file("Meats.xlsx").xlsimport@t()| 
| 2	| =file("MeatStock.xlsx").xlsimport@t()| 
| 3	| =join@1(A1:Price,Name;A2:Stock,Name)| 
| 4	| =A3.new(Price.Name,Stock.Stock,Stock.MinimumStock,Price.UnitPrice)| 
| 5	| =file("MeatsPriceStock.xlsx").xlsexport@t(A4)|
 
A3 @1 is a left join, please note that here is the number 1, not the letter l

### （4）Multiple merge conditions, only retaining the rows of the first file (left join)

As shown in the following figure, according to the conditions of Region and Name, retaining the rows of the first file, and merge the two tables horizontally.

Before merging:
 
![imagepng](https://img.scudata.com.cn/file/2023/08/f478e50dc699422b9a489610c59f327d_image.png)

![imagepng](https://img.scudata.com.cn/file/2023/08/f665d7818ea245fca69b38b55ade59a2_image.png)

 
After merging:
 
![imagepng](https://img.scudata.com.cn/file/2023/08/f04fa690e8e043ac978a9b20a4c30d57_image.png)

Implementation code:
	
| | A| 
| --- |  --- | 
| 1	| =file("Meats.xlsx").xlsimport@t()| 
| 2	| =file("MeatStock.xlsx").xlsimport@t()| 
| 3	| =join@1(A1:Price,Region,Name;A2:Stock,Region,Name)| 
| 4	| =A3.new(Price.Region,Price.Name,Stock.Stock,Stock.MinimumStock,Price.UnitPrice)| 
| 5	| =file("MeatsPriceStock.xlsx").xlsexport@t(A4)| 


A3 can implement multi condition merging by adding condition field names to the join() function

## 2. One to many merge

Before merging:

Types.xlsx
 
![imagepng](https://img.scudata.com.cn/file/2023/08/f9c5584b98df4d06b5acf11986e41e7e_image.png)

Foods.xlsx
 
![imagepng](https://img.scudata.com.cn/file/2023/08/1ccc91770e22440980109c414b744054_image.png)

After merging:
 
![imagepng](https://img.scudata.com.cn/file/2023/08/71dc51218c1b4141b8e0907df944ac9a_image.png)

It can be implemented using full join.

Implementation code:
	
| | A| 
| --- |  --- | 
| 1	| =T("Types.xlsx")| 
| 2	| =T("Foods.xlsx")| 
| 3	| =join@f(A1:Type,Type;A2:Food,Type)| 
| 4	| =A3.new(Food.Type,Food.Name,Food.UnitPrice,Type.Description)| 
| 5	| =T("FoodsDescription.xlsx",A4)| 

A3 @f is a full join.

If the description of the major categories Fruits and Meats is expected to only appear once, as shown in the figure

After merging:
 
![imagepng](https://img.scudata.com.cn/file/2023/08/effccd9061d04240a7e6de111bc2f583_image.png)

You can use the align() function.

Implementation code:
	
| | A| 
| --- |  --- | 
| 1	| =T("Types.xlsx")| 
| 2	| =T("Foods.xlsx")| 
| 3	| =A1.align(A2:Type,Type)| 
| 4	| =A2.new(Type,Name,UnitPrice,A3(#).Description)| 
| 5	| =T("FoodsDescription.xlsx",A4)| 

A3 align indicates that A1 is aligned to A2, with the alignment criteria being the Type column of A2 and the Type column of A1. If A2 has duplicate data, only the first row is aligned.

Using SPL, complex Excel operations can be done with just a few lines of code.

In addition, the syntax of SPL functions is simple, in line with natural logical thinking, and it is not difficult to understand.

Of course, the functions of SPL are not limited to this, and it is not a problem to SPL for Excel operations in various complex scenarios.

For those in need, you can refer to [Desktop and Excel Data Processing Cases](http://c.raqsoft.com/article/1651916536524) . Ninety per cent of Excel problems in the workplace can find answers in this book. The code in the book can basically be copied and used with slight modifications.
