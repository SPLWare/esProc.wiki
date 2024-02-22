It is common that a contemporary information system has multiple or diverse data sources, especially an analytic application, which often needs to perform data analysis on several sources, sometimes of different types, through mixed computation. There are a variety of data sources, including RDB, NoSQL, files like CSV and Excel, JSON, XML, HDFS, Elasticsearch, Kafka, etc. Implementing a mixed computation on heterogeneous sources is not easy because they vary greatly in their computing ability. RDBs boast powerful ability on which computations can rely on, while NoSQL databases have rather weak computing ability and files do not have any. It is thus believed that a unified technology having independent computing capacity is necessary for dealing with the cross-data-source mixed computation problems.

The well-known cross-data-source computation tools in the industry have various drawbacks. DBLink, a representative of cross-database query solution, is unstable and inefficient and relies solely on databases; Scala is difficult to master and demands all-in-memory computation; Calcite is poor in both functionalities and performance. None is the ideal tool for the cross-data-source job.

Is there a technology that can effectively handle the multiple/diverse mixed computation issue?

Of course. The open-source esProc SPL is exactly what we need.

As a special **open-source** data computing engine, SPL has an independent computational capability that not only does not rely on any data sources but can access them directly and perform mixed computations.

## Diverse data source support and mixed computation ability

SPL supports dozens of data sources directly (the list is growing longer…), and is able to connect to and compute them no matter whether they have any computing ability.

<img src="http://img.raqsoft.com.cn/docx/1647501211489100.png">

*Some of data sources SPL supports*

SPL is good at giving full play to each data source’s strengths. On many occasions, it lets the computation-capable RDB handle part of the computation before SPL takes over; it makes use of the NoSQL and file’s high IO efficiency to retrieve data directly from them for computation. it is convenient to use the multilevel MongoDB data; to name a few.

Most importantly, SPL can achieve mixed computations directly based on any data sources. Below is one of the commonly seen cross-database (mixex) computation scenarios:

<table>
 <tbody>
  <tr>
   <td><br></td>
   <td>A</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=oracle.query("select EId,Name from employees")</td>
  </tr>
  <tr>
   <td>2</td>
   <td>=mysql.query("select SellerId, sum(Amount) subtotal from Orders group by SellerId")</td>
  </tr>
  <tr>
   <td>3</td>
   <td>=join(A1:O,SellerId; A2:E,EId)</td>
  </tr>
  <tr>
   <td>4</td>
   <td>=A3.new(O.Name,E.subtotal)</td>
  </tr>
 </tbody>
</table>

And the example of full data T+0 query based on the separation of cold data and hot data (mixed computation on file and database):

<table>
 <tbody>
  <tr>
   <td><br></td>
   <td>A</td>
   <td><br></td>
  </tr>
  <tr>
   <td>1</td>
   <td>=cold=file(“/data/orders.ctx”).open().cursor(area,customer,amount)</td>
   <td>/Retrieve data of and before yesterday (cold data) from the file system (high performance SPL storage format)</td>
  </tr>
  <tr>
   <td>2</td>
   <td>=hot=db.cursor(“select area,customer,amount from orders where odate>=?”,date(now()))</td>
   <td>/Retrieve  data of today (hot data) from the production database</td>
  </tr>
  <tr>
   <td>3</td>
   <td>=[cold,hot].conjx()</td>
   <td><br></td>
  </tr>
  <tr>
   <td>4</td>
   <td>=A3.groups(area,customer;sum(amout):amout)</td>
   <td>/Perform mixed computation to achieve T+0 query</td>
  </tr>
 </tbody>
</table>

Example of join query between multilevel JSON/XML data and the database:

<table>
 <tbody>
  <tr>
   <td><br></td>
   <td>A</td>
   <td><br></td>
  </tr>
  <tr>
   <td>1</td>
   <td>=json(file("/data/EO.json").read())</td>
   <td>Get JSON data</td>
  </tr>
  <tr>
   <td>2</td>
   <td>=A1.conj(Orders)</td>
   <td><br></td>
  </tr>
  <tr>
   <td>3</td>
   <td>=A2.select(Amount>1000 && Amount<=3000 && like@c(Client,"*s*"))</td>
   <td>Perform conditional filtering</td>
  </tr>
  <tr>
   <td>4</td>
   <td>=db.query@x(“select ID,Name,Area from Client”)</td>
   <td>Get database data</td>
  </tr>
  <tr>
   <td>5</td>
   <td>=join(A3:o,Client;A4:c,ID)</td>
   <td>Perform join operation</td>
  </tr>
 </tbody>
</table>

Example of computing data coming from a NoSQL database like MongoDB:

<table>
 <tbody>
  <tr>
   <td><br></td>
   <td>A</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=mongo_open("mongodb://127.0.0.1:27017/mongo")</td>
  </tr>
  <tr>
   <td>2</td>
   <td>=mongo_shell(A1,"test1.find()")</td>
  </tr>
  <tr>
   <td>3</td>
   <td>=A2.new(Orders.OrderID,Orders.Client,Name,Gender,Dept).fetch()</td>
  </tr>
  <tr>
   <td>4</td>
   <td>=mongo_close(A1)</td>
  </tr>
  <tr>
   <td>5</td>
   <td>=db.query@x(“select ID,Name,Area from Client”)</td>
  </tr>
  <tr>
   <td>6</td>
   <td>=join(A3:o, Orders.Client;A4:c,ID)</td>
  </tr>
 </tbody>
</table>

Example of mixed computation on RESTful data and text data:

<table>
 <tbody>
  <tr>
   <td><br></td>
   <td>A</td>
   <td><br></td>
  </tr>
  <tr>
   <td>1</td>
   <td>=httpfile("http://127.0.0.1:6868/api/getData").read()</td>
   <td>Get RESTful data</td>
  </tr>
  <tr>
   <td>2</td>
   <td>=json(A1)</td>
   <td><br></td>
  </tr>
  <tr>
   <td>3</td>
   <td>=T(“/data/Client.csv”)</td>
   <td>Get text data</td>
  </tr>
  <tr>
   <td>4</td>
   <td>=join(A2:o,Client;A3:c,ClientID)</td>
   <td>Perform join operation</td>
  </tr>
 </tbody>
</table>

SPL performs computations in a uniform way after it connects to data sources and retrieves data from them. That’s the strength of the unified computing capability. Besides the native syntax, SPL also supports the SQL syntax of SQL92 standard to perform cross-data-source computations in SQL.

To compute data coming from both a CSV file and an Excel file in SQL:


    $select o.OrderId,o.Client,e.Name e.Dept
    from d:/Orders.csv o
    inner join d:/Employees.xls e on o.SellerId=e.Eid

And to perform a mixed computation on the MongoDB database and the RDB in SQL:

<table>
 <tbody>
  <tr>
   <td><br></td>
   <td>A</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=mongo_open("mongodb://127.0.0.1:27017/mongo")</td>
  </tr>
  <tr>
   <td>2</td>
   <td>=mongo_shell@x(A1,"detail.find()").fetch()</td>
  </tr>
  <tr>
   <td>3</td>
   <td>=db.query@x("select * from main")</td>
  </tr>
  <tr>
   <td>4</td>
   <td>$select d.title, m.path,sum(d.amount) from {A2} as d left join {A3} as m on d.cat=m.cat group by d.title, m.path</td>
  </tr>
 </tbody>
</table>

SPL allows the unrestricted use of both its native syntax and the SQL syntax it supports on any data source, creating universal syntax.

## Powerful computational capability and consistent syntax

SPL offers the all-around computing capabilities for handling all structured data computations successfully and rich class libraries, as well as supporting procedural programming. These enable the language to achieve computations in very simple ways.

<img src="http://img.raqsoft.com.cn/docx/1647501211802100.png">

Powered by SPL’s great computational capabilities and consistent syntax, programmers can process data sources in a unified way. Not only can they achieve computations in the same way technologically, but they are able to develop and maintain programs conveniently. There is no specific way of handling a certain type of data source, so the learning cost is reduced. A unified way makes code highly migratable. A data source switch-over involves the modification of retrieval code only, without affecting the main computing logic. 

## Integration-friendly

SPL provides the standard driver (JDBC/ODBC/RESTful) to be conveniently integrated into an application. SPL can be integrated into a Java application as an embedded engine, supplying the application with diverse data source mixed computing ability.

Below is an example of invoking the SPL code through JDBC:

 
```java
…
Class.forName("com.esproc.jdbc.InternalDriver");
Connection conn =DriverManager.getConnection("jdbc:esproc:local://");
CallableStatement st = conn.prepareCall("{call splscript(?, ?)}");
st.setObject(1, 3000);
st.setObject(2, 5000);
ResultSet result=st.execute();
…
```


The interpreted execution SPL supports hot-swap, is integration and development-friendly, and is convenient to be incorporated into the popular microservice framework for data processing – which reduces Java’s computing workload.

<img src="http://img.raqsoft.com.cn/docx/1647501211981100.png">

In summary, SPL is versatile, light-weighted and outperforms all other strategies for diverse source mixed computations. It is the most suitable tool for dealing with the contemporary diverse data source computing scenarios.
