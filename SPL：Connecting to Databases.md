SPL offers two ways to connect to databases: direct connection via JDBC/ODBC and JNDI connection pooling.

Suppose there is *employees* table (below) in *MyCompany* database in *Mysql*. Let’s use the two ways to connect to it.


![imagepng](https://img.scudata.com.cn/file/2023/08/d4121b17612242bba9d6fde5ee89a00c_image.png)

 
## Direct connection

### JDBC

Download the corresponding JDBC driver, such as Mysql-connector-java-***.jar, from MySQL official website, put it under *{SPL installation directory}/common/jdbc/*, and start the SPL Desktop. 

#### Quick connection

Directly connect to MyCompany database by using Mysql driver class to connect to the URL in a SPL script:

| | A| 
| --- | --- | 
| 1	| =connect("com.Mysql.jdbc.Driver","jdbc:Mysql://127.0.0.1:3306/MyCompany?user=root&password=123456")| 
| 2	| =A1.query("select * from employees")| 
| 3	| >A1.close()| 

After execution, A2 retrieves data from *employees* table: 
 

![1png](https://img.scudata.com.cn/file/2023/08/f835540924d7458fa286ea9ea4d30cac_1.png)


#### Data source configuration

Though quick connection is convenient, it is not good for achieving unified data source management. Following shows how to preconfigure the data source.

Select “Tool –> Connect to Data Source” on the menu bar:
 

![2png](https://img.scudata.com.cn/file/2023/08/ad23eef0daae442dba22e8e50013df87_2.png)


On “Datasource” window, click “New” button:
 

![3png](https://img.scudata.com.cn/file/2023/08/bcdae72d62c147068560446f1d8d3cb6_3.png)


Select JDBC database type:


![4png](https://img.scudata.com.cn/file/2023/08/cbc49602a4b3453296adc73dc5e711cf_4.png)


 
On the configuration page, name the new data source connection “jdbcCompany”, select “Mysql” database, and enter JDBC properties: driver, URL, User and Password:
 

![5png](https://img.scudata.com.cn/file/2023/08/1ed3d637dae643078ca7381970a86f8a_5.png)



Once the new data source is successfully created, the name “jdbcCompany” appears in the data source list. Click “Connect”, and we can see that the connection is successfully established:
 

![6png](https://img.scudata.com.cn/file/2023/08/18dc0e7f8e984d5e9e95b4032e6e9d53_6.png)


Now we can use the “jdbcCompany” data source in a SPL script:
	
| | A| 
| --- | --- | 
| 1	| =connect("jdbcCompany")| 
| 2	| =A1.query("select * from employees")| 
| 3	| >A1.close()| 

After execution, A2 retrieves data from *employees* table:
 

![7png](https://img.scudata.com.cn/file/2023/08/419a3f64912e449ab13903ec9bddf5d9_7.png)


### ODBC

After Mysql’s ODBC driver is installed, create “MyCompany” data source in Windows’ ODBC Data Source Administrator:
 

![8jpg](https://img.scudata.com.cn/file/2023/08/1e6b2ae7c2fe4ed1bc947035096fd78f_8.jpg)


Create ODBC database type in SPL Desktop:
 

![9png](https://img.scudata.com.cn/file/2023/08/c6898502b8524905bb87318852385c82_9.png)


On the detailed configuration page, name the new data source “odbcCompany”, select Windows system’s “MyCompany” data source, and enter Username and Password:
 

![10png](https://img.scudata.com.cn/file/2023/08/7effb304841947c4b6f50a9f121b0a20_10.png)


Once the new data source is successfully created, click “Connect” and we can see that the connection is successfully established:
 

![11png](https://img.scudata.com.cn/file/2023/08/862f3d3e8d0b42c7b794b41d7c8c8488_11.png)


Connect to “odbcCompany” in a SPL script and we can also retrieve data from “employees” table:
	
| | A| 
| --- | --- | 
| 1	| =connect("odbcCompany")| 
| 2	| =A1.query("select * from employees")| 
| 3	| >A1.close()| 
 
![12png](https://img.scudata.com.cn/file/2023/08/dd1ad8b4c7e94058bc9b3447fc52895f_12.png)


### Configuration file 

Both the above two direct connection ways are configured via the SPL Desktop interface. The detailed configurations is stored in *{SPL installation directory}/esProc/config/raqsoftConfig.xml*. Under Config -> Runtime -> DBList tag, we can see the two data sources: jdbcCompany” and odbcCompany:
 
![imagepng](https://img.scudata.com.cn/file/2023/08/79dd78adf98d4e9c902a80eb93337b6d_image.png)

You can manage data sources in SPL by editing *raqsoftConfig.xml* manually or on SPL Desktop interface.

## JNDI connection pooling

When there is JNDI connection pool in user’s own WEB system, they can connect to a database in the connection pool through the SPL script embedded in the WEB system. Configure multiple JNDI data sources under *raqsoftConfig.xml*’s Config -> Server -> JNDIList:
 
![imagepng](https://img.scudata.com.cn/file/2023/08/0355a183f74b4955b188cb137655731c_image.png)

Note that the connection will be successfully established only when the lookup value is correctly configured. Different WEB servers require different prefixes for Jndi lookup. Tomcat and Resion require that the prefix should be java:com/env; Jboss requires that it should be Java; while both Weblogic and Websphere do not set rules for the prefix.

The successfully configured jndiCompany data source can be used in the SPL script. As the script is executed in Java code under WEB environment, we can print the query result to the console, which is convenient for observation. A2 uses output function to output a description statement; A4 outputs data queried from Mysql:

	
| | A| 
| --- |  --- |
| 1	| =connect("jndiCompany")| 
| 2	| =output("-----jndiCompany connected-----")| 
| 3	| =A1.query("select * from employees")| 
| 4	| =output(A3)| 

Save the script as *testJndi.dfx*, write a *testJndi.jsp* file, and call the script file through SPL’s built-in JDBC:

```
<%@ page contentType="text/html;charset=UTF-8" %>
<%@ page import="java.util.*"%>
<%@ page import="java.sql.*"%>
Test SPL Jndi in Tomcat!~~
<%
Class.forName("com.esproc.jdbc.InternalDriver");
Connection con= DriverManager
.getConnection("jdbc:esproc:local:/?config=e:/raqsoftConfig.xml");
con.createStatement().execute("call testJndi");
%>
```
Find more details and methods of calling SPL scripts in Java in [How to Call SPL Scripts in Java](http://c.raqsoft.com/article/1544066331124). 

Access *testJndi.jsp* and on the console we can see data is retrieved:
 

![imagepng](https://img.scudata.com.cn/file/2023/08/83423cdbdc8a4222825b9fe7c82f7502_image.png)

