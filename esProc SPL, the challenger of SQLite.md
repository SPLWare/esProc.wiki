Many small and micro applications also require certain data processing and computing abilities. Integrating a database will make the application too heavy. In this case, SQLite is a good choice for its simple framework, easy-integration, ability of storing data persistently and, it provides SQL to implement calculation.

However, for some more complex scenarios, SQLite still falls short.

## The shortcomings of SQLite in the face of complex scenarios

### Data source support

SQLite is like a database, and can provide good support for its own database files, but sometimes applications need to process other forms of data, such as text files, Excel, other databases, and data from the web like Restful. SQLite only supports the reading of csv files and does not support other data sources unless hard-coding. Moreover, although SQLite supports csv files, the process is cumbersome.Specifically, it needs to create a database in command line first, then use thecreatecommand to create a structured table, next use theimportcommand to import data, and finally query data in SQL.

In addition to conventional structured data, modern applications often encounter the data of complex formats such as Json and XML. SQLite has the ability to calculate Json strings, but does not support reading multi-layer data sources directly, including Json files/RESTful, so it has to hard code or resort to third-party libraries to piece together aninsertstatement to insert into the data table. As a result, the code is very cumbersome. SQLite cannot calculate XML strings, let alone read XML files/WebServices.

Sometimes, applications need to write data as the files of general format to export, transfer and exchange, and sometimes applications need to actively write data to other data sources. However, SQLite can only persist data to its own database file and cannot directly write to external data sources, including basic csv files.

### Complex calculation

Since SQLite uses SQL statements to compute, both the advantages and disadvantages of SQL are inherited. SQL is close to natural language, making it easy to learn and implement simple calculations. However, SQL is not good at complex calculations, often causing cumbersome and difficult to understand code.

Even for less complex calculations, it is not easy to implement in SQL. For example, calculate the top 3 orders by sales for each customer:

```
select * from (select *, row_number() over (partition by Client order by Amount desc) as row_number from Orders) where row_number<=3

```
Since this calculation task is to compute the in-group top N records, it needs to use window function to generate an in-group pseudo sequence number column first, and then filter on the pseudo column, the code thus appears complicated.
For complex calculations, SQL code will be longer and more difficult to understand. For example, calculate the maximum consecutive days that a stock keeps rising:
```
select max(continuousdays)
from (
    select count(*) continuousdays
from (
        select sum(risingflag) over (order by day) norisingdays
        from (
            select day, case when price>lag(price) over (order by day) then 0 else 1 end risingflag
            from tbl
        )
) group by norisingdays
)
```
Since it is difficult to directly express the concept of consecutive rising in SQL, we have to take an indirect way, that is, calculate the number of consecutive rising days through cumulative number of days that the stock does not rise. This method requires strong skill, making it difficult to code and understand. Moreover, it is difficult to debug SQL, resulting in the maintenance difficulty.
Another example, find out the top n customers whose cumulative sales account for half of the total sales, and sort them by sales in descending order:
```
with A as
(select client,amount,row_number() over (order by amount) ranknumber
from sales)
select client,amount
from (select client,amount,sum(amount) over (order by ranknumber) acc
     from A)
where acc>(select sum(amount)/2 from sales)
order by amount des
```
It is difficult to handle the customer who is exactly in the critical position in SQL, so we have to adopt an indirect way, that is, first calculate the cumulative sales in ascending order, and then find out the customers whose cumulative sales is not in the second half of calculation result. This method also requires strong skill, and the code is long and difficult to debug.

In addition, SQLite doesn’t provide rich date and string functions. For example: SQLite lacks the function of getting the date before or after a specified number of quarters, and the function of getting the date after N workdays, etc., which limit SQLite and make it unsuitable for scenarios with complex computing requirements.

### Flow processing

SQL itself lacks flow processing capability, so the database will resort to stored procedures to achieve a complete business logic. However, since SQLite does not support stored procedures, it cannot directly achieve a complete business logic, and has to resort to main application. To be specific, first convert SQL’s data objects to the data objects in application (such as Java’s resultSet/List&lt;EntityBean&gt;), then use the for/ifstatements of main application to process the flow, and finally convert back to SQL’s data objects. As a result, the code is very cumbersome. When the business logic is very complex, it needs to convert between SQL object and main application object many times, which is more troublesome and related SOL code will not be shown here.

## Use esProc SPL to solve the difficulties of SQLite

To provide data processing and computing abilities for small- and micro-Java applications, there is a better choice: esProc SPL.

esProc SPL is an open-source data processing engine in Java, and simple in framework and easy to integrate. In addition, esProc SPL is able to store data persistently, and has sufficient computing ability. Such characteristics are similar to those of SQLite.

**Simple framework**: there is no need to configure server, nodes and cluster. As long as the SPL jars are imported, SPL can be deployed in Java environment.

**SPL provides JDBC driver**, making it easy to integrate into Java applications. For simple query tasks, the coding complexity is similar to SQL.

```
Class.forName("com.esproc.jdbc.InternalDriver");
Connection conn =DriverManager.getConnection("jdbc:esproc:local://");
Statement statement = conn.createStatement();
ResultSet result = statement.executeQuery("=T(\"D:/Orders.csv\").select(Amount>1000 && like(Client,\"*s*\"))");
```
**SPL supports data persistence** and can save data to its own data format (bin file). For example, add records in batches:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=create(OrderID,Client,SellerID,Amount,OrderDate)</td>
  </tr>
  <tr>
   <td>2</td>
   <td>=A1.record([201,"HDR",9,2100.0,date("2021-01-01"),
202,"IBM",9,1900,date("2021-01-02"),
203,"APPLE",4,1900,date("2021-01-03")])</td>
  </tr>
  <tr>
   <td>3</td>
   <td>=file("d:/Orders.btx").export@ab(A2)</td>
  </tr>
 </tbody>
</table>

For the export@abin A3, @ameans appending, @bmeans bin file format.

In addition to the ability to directly persist data, SPL also allows us to process the in-memory table sequence (SPL’s structured data object, similar to SQL’s result set), and then overwrite it to bin file. The specific approach is to change export@abto export@b. Although the performance of this method is not as good as that of SQLite, the overwriting speed is usually acceptable as the amount of data involved in small and micro application is generally small.

The composite table is another own data format of SPL, and supports inserting, deleting and updating records at high performance, and is suitable for high-performance computing with large data amount (this is not the point of this article).

Besides own data formats, SPL can also save data to csv files. We just need to change A3to:

```
file("d:/Orders.csv").export@tc(A2)
```
**SPL has enough computing ability**, and supports various SQL-style calculations, including calculation after grouping (window function):

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=Orders.new(Client,Amount)</td>
   <td>// Select some of fields</td>
  </tr>
  <tr>
   <td>2</td>
   <td>=Orders.select(Amount&gt;1000 &amp;&amp; like(Client,\"*s*\"))</td>
   <td>// Fuzzy query</td>
  </tr>
  <tr>
   <td>3</td>
   <td>= Orders.sort(Client,-Amount)</td>
   <td>// Sorting</td>
  </tr>
  <tr>
   <td>4</td>
   <td>= Orders.id(Client)</td>
   <td>// Distinct</td>
  </tr>
  <tr>
   <td>5</td>
   <td>=Orders.groups(year(OrderDate):y,Client;sum(Amount):amt).select(amt&gt;3000)</td>
   <td>// Grouping and aggregating</td>
  </tr>
  <tr>
   <td>6</td>
   <td>=[Orders.select(Amount&gt;3000),A1.select(year(OrderDate)==2009)].union()</td>
   <td>// Union</td>
  </tr>
  <tr>
   <td>7</td>
   <td>=Orders.groups(year(OrderDate):y,Client;sum(Amount):amt).select(like(Client,\"*s*\"))</td>
   <td>// Subquery</td>
  </tr>
  <tr>
   <td>8</td>
   <td>=A5.derive(amt/amt[-1]-1: rate)</td>
   <td>// Cross-row calculation</td>
  </tr>
 </tbody>
</table>

**SPL provides basic SQL syntax**, for example, grouping and aggregating:

```
$select year(OrderDate) y,month(OrderDate) m, sum(Amount) s,count(1) c from {Orders}
Where Amount>=? and Amount<? ;arg1,arg2
```
Besides these basic abilities, SPL also overcomes various shortcomings of SQLite. SPL fully supports various data sources and has stronger computing ability and is convenient in flow processing, making it possible to handle more complex application scenarios.

### Data source support

**It only takes one step to read csv files in SPL**: embed the following SPL code in Java:

```
T("d:/Orders.csv").select(Amount>2000 && Amount<=3000)
```
The function Tcan read both the bin file and csv file, and generate a table sequence. When importing data in SPL, the data type is parsed automatically, and there is no need to specify manually. The whole process does not require extra code, which is much more convenient than SQLite.

If the format of csv file is not regular, we can use the importfunction to specify the separator, field type, number of skipped lines, and process the escape character, quotation marks, parentheses, etc. Thus, SPL has much more functions than SQLite.

**SPL has built-in multiple data source interfaces**, including tsv, xls, Json, XML, RESTful, WebService and other databases, and even supports special data sources such as Elasticsearch and MongoDB.

All these data sources can be accessed directly, so it is very convenient. For other data sources not listed above, SPL provides interface specification. Just exporting data as the structured data objects of SPL according to the specification, subsequent calculations would be ok.

**SPL can directly parse multi-layer data sources**. For example, read and calculate Json file:

```
json(file("d:/xml/emp_orders.json").read()).select(Amount>2000 && Amount<=3000)
json(httpfile("http://127.0.0.1:6868/api/orders").read()).select(Amount>2000 && Amount<=3000)
```
XML file:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=file("d:/xml/emp_orders.xml").read()</td>
  </tr>
  <tr>
   <td>2</td>
   <td>=xml(A1,"xml/row")</td>
  </tr>
  <tr>
   <td>3</td>
   <td>=A2.select(Amount&gt;1000 &amp;&amp; Amount&lt;=2000 &amp;&amp; like@c(Client,"*business*"))</td>
  </tr>
 </tbody>
</table>

WebService:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=ws_client("http://127.0.0.1:6868/ws/RQWebService.asmx?wsdl")</td>
  </tr>
  <tr>
   <td>2</td>
   <td>=ws_call(A1,"RQWebService":"RQWebServiceSoap":"getEmp_orders")</td>
  </tr>
  <tr>
   <td>3</td>
   <td>=A2.select(Amount&gt;1000 &amp;&amp; Amount&lt;=2000 &amp;&amp; like@c(Client,"*business*"))</td>
  </tr>
 </tbody>
</table>

SPL’s table sequence supports multi-layer structured data, and is easier to express Json/XML than the two-dimensional structure of SQL database table. Moreover, the calculation code is also simpler. This part of content is not the focus of this article, so we skip it over.

**Cross-source computing**

SPL has good openness and can directly calculate multiple data sources; we can perform cross-source computing between these data sources and SPL bin file. For example, the following code is to perform an inner join on a bin file and a csv file first, and then group and aggregate:

```
join(T("d:/Orders.btx"):o,SellerId; T("d:/Emp.csv"):e,EId).groups(e.Dept;sum(o.Amont))
```
Cross-source computing between external data sources can also be easily performed in SPL. For example, the following code is to left join on csv file and RESTful:
```
join@1(json(httpfile("http://127.0.0.1:6868/api/orders").read()):o,SellerId; T("d:/Emp.csv"):e,EId)
```
It is easier to read in multi-step form:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=Orders=json(httpfile("http://127.0.0.1:6868/api/orders").read())</td>
  </tr>
  <tr>
   <td>2</td>
   <td>=Employees=T("d:/Emp.csv")</td>
  </tr>
  <tr>
   <td>3</td>
   <td>=join@1(Orders:o,SellerId;Employees:e,EId)</td>
  </tr>
 </tbody>
</table>

In short, we can implement cross-source computing in SPL only, without resorting to Java or command line, the SPL code is short and easy to understand, and the development efficiency of SPL is much higher than that of SQL. 

**Persisting data to any data source**

In addition to supporting the persistence of data to its own formats, SPL also supports the persistence of data to other data sources. Likewise, SPL uses table sequence as medium. For example:

```
file("d:/Orders.csv").export@t(A2)			//csv file
file("d:/Orders.xlsx").xlsexport@t(A2)			//xls file
file("d:/Orders.json").write(json(A2))			//json file
```
In particular, SPL supports the persistence of data to any database. Let's take Oracle as an example:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=connect("orcl")</td>
   <td>/Connect to external oracle</td>
  </tr>
  <tr>
   <td>2</td>
   <td>=T=A1.query("select * from salesR where SellerID=?",10)</td>
   <td>/Batch query, table sequence T</td>
  </tr>
  <tr>
   <td>3</td>
   <td>=NT=T.derive()</td>
   <td>/Copy and generate new table sequence NT</td>
  </tr>
  <tr>
   <td>4</td>
   <td>=NT.field("SELLERID",9)</td>
   <td>/Batch modify new table sequence</td>
  </tr>
  <tr>
   <td>5</td>
   <td>=A1.update(NT:T,sales;ORDERID)</td>
   <td>/Persist the modification to database</td>
  </tr>
 </tbody>
</table>

Persisting data to database still uses table sequence as medium, whichhas very obvious advantages: the function updatecan automatically compare the table sequence before and after modifications (inserting, deleting and updating), making it easy to persist batch data.

### Computing ability

SPL supports ordered computing, set computing, stepwise computing and association computing. By means of these abilities, complex structured data computation can be simplified.

For a simple example: find out the top 3 orders by sales for each customer:

```
Orders.group(Client).(~.top(3;Amount))
```
ThisSPL code is intuitive, it first groups by Client, then calculates the TopNof each group (represented by the symbol ~). The reason why SPL code is simple is apparently because SPLdirectly supports the top function that SQL doesn’t provide, butthe essential reason is that SPL has real row number field, in other words, SPL supports the ordered set. Another reason is that the set orientation operations in SPL is more thorough, which can implement real grouping (grouping only, not aggregating). In this way, the in-group data can be calculated intuitively.

For more complex calculations, it is also not difficult to implement in SPL. For example, calculate the maximum consecutive days that a stock keeps rising:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=tbl.sort(day)</td>
  </tr>
  <tr>
   <td>2</td>
   <td>=t=0,A1.max(t=if(price&gt;price[-1],t+1,0))</td>
  </tr>
 </tbody>
</table>

It is easy to express consecutive rising concept in SPL, which takes only two steps: sort by date, then traverse the records. If it is found the stock price rises, increment the counter by 1. In this code, both the loop function maxand the ordered set are utilized, and [-1] represents the previous record, which is the representation method of relative position, and price[-1]represents the stock price of the previous trading day, which is more intuitive than shifting the whole row (lag function).

Another example: find out the top n customers whose cumulative sales account for half of the total sales:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>2</td>
   <td>=sales.sort(amount:-1)</td>
   <td>/Sort records by sales in descending order (can be done in SQL)</td>
  </tr>
  <tr>
   <td>3</td>
   <td>=A2.cumulate(amount)</td>
   <td>/Get a sequence of cumulative amounts</td>
  </tr>
  <tr>
   <td>4</td>
   <td>=A3.m(-1)/2</td>
   <td>/Calculate the final accumulative amount, i.e., the total</td>
  </tr>
  <tr>
   <td>5</td>
   <td>=A3.pselect(~&gt;=A4)</td>
   <td>/Get position where the amount reaches half of the total</td>
  </tr>
  <tr>
   <td>6</td>
   <td>=A2(to(A5))</td>
   <td>/Get records by position</td>
  </tr>
 </tbody>
</table>

The set orientation in SPL is more thorough, as it can use variables to express the set conveniently, and continue to use variables to reference the set in the subsequent calculation, therefore, SPL is particularly suitable for multi-step calculation. Dividing a big problem into multiple small steps can easily achieve complex calculation objective, and the code is not only short, but easy to understand. In addition, multi-step calculation naturally supports debugging, which virtually improves development efficiency.

This code utilizes SPL’s abilities of ordered computing, set computing and stepwise computing. By means of these abilities, SPL is able to implement both the simple and complex calculations very well. Moreover, SPL supports discrete records, and can use the dot notation to reference the associated table intuitively, thereby simplifying complex association calculations.

SPL also offers richer date and string functions, far exceeding conventional database in terms of number and functionality.

It is worth mentioning that in order to further improve development efficiency, SPL invents unique function syntax. 

### Flow processing

SPL comes with flow control statements. Using such statements together with the table sequence objects built in SPL can conveniently achieve complete business logic.

Branch structure:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>2</td>
   <td>…</td>
   <td></td>
  </tr>
  <tr>
   <td>3</td>
   <td>if T.AMOUNT&gt;10000</td>
   <td>=T.BONUS=T.AMOUNT*0.05</td>
  </tr>
  <tr>
   <td>4</td>
   <td>else if T.AMOUNT&gt;=5000 &amp;&amp; T.AMOUNT&lt;10000</td>
   <td>=T.BONUS=T.AMOUNT*0.03</td>
  </tr>
  <tr>
   <td>5</td>
   <td>else if T.AMOUNT&gt;=2000 &amp;&amp; T.AMOUNT&lt;5000</td>
   <td>=T.BONUS=T.AMOUNT*0.02</td>
  </tr>
 </tbody>
</table>

Loop structure:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=db=connect("db")</td>
   <td></td>
  </tr>
  <tr>
   <td>2</td>
   <td colspan="2">=T=db.query@x("select * from sales where SellerID=? order by OrderDate",9)</td>
  </tr>
  <tr>
   <td>3</td>
   <td>for T</td>
   <td>=A3.BONUS=A3.BONUS+A3.AMOUNT*0.01</td>
  </tr>
  <tr>
   <td>4</td>
   <td></td>
   <td>=A3.CLIENT=CONCAT(LEFT(A3.CLIENT,4), "co.,ltd.")</td>
  </tr>
  <tr>
   <td>5</td>
   <td></td>
   <td>…</td>
  </tr>
 </tbody>
</table>

In addition to the above code, SPL has also more flow processing functions for structured data, which can further improve the development efficiency. For example, taking a batch of records rather than one record in each round of loop; loop one round when the value of a certain field changes.

The above business logic can be saved as script file, and placed outside the application, and called as a stored procedure:

```
Class.forName("com.esproc.jdbc.InternalDriver");
Connection conn =DriverManager.getConnection("jdbc:esproc:local://");
CallableStatement statement = conn.prepareCall("{call queryOrders()}");
statement.execute();
```
SPL is an interpreted code, and can run directly after modification without compiling or restarting application, making it possible to effectively reduce the maintenance cost. The external SPL script can not only effectively reduce the system coupling, but also has the characteristics of hot swap. In contrast, SQLite doesn't support stored procedures, so the business logic cannot be placed outside main application, resulting in tight coupling and poor application framework.
SPL is significantly better than SQLite in Java application. But for non-Java applications, it becomes a bit troublesome. In that case, we have to resort to independent ODBC or HTTP server, which will make the framework heavy and reduce the integration. It should be noted that SPL can run normally on android, which belongs to the Java system, but SPL doesn’t support iOS till now due to the absence of a relative mature JVM environment on it. 