esProc SPL supports simple SQL and can directly execute SQL statements on structured text files such as CSV, allowing for SQL calculations without the need for a database.
Download esProc SPL first: https://www.esproc.com/download-esproc/
If you don't want to deal with the source code, you can simply download and install the standard edition.
Prepare a CSV file of standard format.

![0png](https://img.scudata.com.cn/file/2025/03/56246f87e1e64bf5b65e51b519dcf8ee_0.png)
Start esProc IDE, create a new script, and write SQL in cell A1:
```
$select * from d:/Orders.csv
```
Note that the preceding $ indicates that this statement is SQL, otherwise it is assumed to be a native SPL statement by default.
Press Ctrl-F9 to execute, and on the right side, you can see that the file is read in the form of a data table:

![1png](https://img.scudata.com.cn/file/2025/03/4f3472851c0e4227b89b2e1388748412_1.png)
The SPL code is written in these cells, and after each cell is executed, there will be a value that can be seen in real-time on the right side, which is very convenient for debugging.
TAB separated txt files can also be supported, such as this file:

![3png](https://img.scudata.com.cn/file/2025/03/895d848996d444a985a550875b839bd4_3.png)

Write in A2:
```
$select * from d:/Orders.txt
```
And press Alt-Enter to execute the cell, esProc IDE allows for single step execution of a certain statement, which is particularly convenient for interactive data analysis.
You will see the same result on the right:

![4png](https://img.scudata.com.cn/file/2025/03/3ce637d59a09454783de8e3bae278d94_4.png)

The SQL of esProc considers txt to be TAB separated and csv to be comma separated, and will automatically process them based on the extension. If the extension is written incorrectly, the result may be read incorrectly.
Some files do not have a title line:

![5png](https://img.scudata.com.cn/file/2025/03/07835c95a3e342efacbb6a129d81682c_5.png)
Here, SPL native syntax is required to read it. Write in A3:
```
$select * from {file("d:/OrdersNT.csv").import@c()}
```
In the code, {...} is SPL native syntax, which means reading a text file without a title line and separated by commas.
After execution, the results can be seen:

![6png](https://img.scudata.com.cn/file/2025/03/1a2b9507b0954998bde69375e0ec6a38_6.png)
esProc will automatically represent column names with sequence numbers.
Similarly, text with different separators can also be read using SPL native syntax.

Then, we can try calculating. 
First, look at WHERE and write in A4:
```
$select * from d:/Orders.csv where Amount>=100 and Client like '%s%'
```
The result after execution:

![7png](https://img.scudata.com.cn/file/2025/03/8d1af8fd0eca4202b2117c64b920ba51_7.png)
Filter out records with Amount greater than 100 and Client containing s.
Date calculation:
```
A5:$select * from d:/Orders.csv where (OrderDate<date('2020-01-01') and Amount<=100) or (OrderDate>=date('2020-12-31') and Amount>100)
```

![8png](https://img.scudata.com.cn/file/2025/03/e1d0ff04afdd4df0a2bdfcd31d488a06_8.png)
CASE WHEN is also supported:
```
A6: $select case year(OrderDate) when 2010 then 'this year' when 2010 then 'last year' else 'previous years' end from d:/Orders.csv
```

![9png](https://img.scudata.com.cn/file/2025/03/f2511cae06bb43caa9b6d5e9cfcffba3_9.png)
Then take a look at GROUP BY:
```
A7:$select Client,year(OrderDate) y,sum(Amount) amt from d:/Orders.csv group by Client,year(OrderDate)
```

![10png](https://img.scudata.com.cn/file/2025/03/3a2741cbd4f14f10b8a7058f5d6675b7_10.png)
HAVING is also supported:
```
A8:$select Client,year(OrderDate) y,sum(Amount) amt from d:/Orders.csv 
group by Client,year(OrderDate) having sum(Amount)>1000
```

![11png](https://img.scudata.com.cn/file/2025/03/0746a88dca004a569bf85715bfc05be8_11.png)
It also supports JOIN statements:
```
A9: $select o.OrderId,o.Client,e.Name e.Dept,e.EId from d:/Orders.csv o 
left join d:/Emp.csv e on o.SellerId=e.Eid
```

![12png](https://img.scudata.com.cn/file/2025/03/89b9650a58b3485c984a270f8f295f49_12.png)
It seems that the support is quite comprehensive. The official claim is that it supports SQL92, and even WITH can be freely supported, but it does not yet support window functions. However, it's not a big problem. Writing window functions is already quite cumbersome. The native SPL syntax of esProc is much simpler than window functions, so there's not much need to support window functions anymore.
esProc can also execute SQL in a command-line manner, such as the GROUP BY mentioned above:

![13png](https://img.scudata.com.cn/file/2025/03/02048b86d85247c28c9c77ce773bf224_13.png)
In addition to text files, esProc's SQL also supports data sources such as XLS, MongoDB, RESTful and JSON, with similar usage. Interested parties can visit the official website.
