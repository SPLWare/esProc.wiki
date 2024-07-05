      
esProc provides its own JDBC driver to become integration-friendly with a reporting tool. Here we take the development environment of BIRT4.6.0 as an example to explain how to call SPL in BIRT.

## Integrating esProc JDBC 

Put simply, to integrate esProc JDBC with BIRT report designer is to put the necessary jars and configuration files for loading esProc JDBC in BIRT’s corresponding directory. esProc JDBC requires JDK 1.8 or a higher version.

### 1. Load driver jars

esProc JDBC is like a database JDBC driver without physical tables. It can be regarded simply as a database that only supports the stored procedure. It is a stand-alone computing engine that can perform all calculations independently. A database’s JDBC, however, functions only as an interface and an extra database server is needed to perform calculations.

esProc JDBC has two basic jars, which are all situated in \[installation directory\]\esProc\lib:
```xml
esproc-bin-xxxx.jar    esProc computing engine and JDBC driver
icu4j-60.3.jar   Handle internationalization
```
Copy these jars into BIRT’s _\[installation directory\]\\plugins\org.eclipse.birt.report.data.oda.jdbc_4.6.0.v20160607212\\driver_. The _driver_ directory has slightly different higher directory names in different versions of BIRT.

Besides, there are jars for realizing specific functionalities:

To use databases as the data sources in esProc JDBC, their driver jars are required.

To read and write an Office file, _poi*.jar_ and _xmlbeans-4.0.0.jar_ are needed.

To use the graphic function in esProc JDBC, jars for SVG-typed image processing are required, including _batik*.jar_, _js-1.0.jar_, _pdf-transcoder-1.0.jar_, _xalan-2.7.0.jar_, _xercesImpl-2.12.1.jar_, _xml-apis-xerces-2.7.1.jar_ and _xml-apis-ext-2.5.0.jar_.

### 2. Deploy the configuration file

 _raqsoftConfig.xml_ is an important configuration file for deploying esProc JDBC, which is located in _\[installation directory\]\\esProc\\config_. It contains esProc main path, _dfx_ file’s search path, and other information. It should be copied and placed under BIRT’s _\[__installation directory\]\\plugins\\org.eclipse.birt.report.data.oda.jdbc_4.6.0.v20160607212\\driver_.

Its name must not be changed.


## Calling SPL in BIRT 

Here is the process of calling SPL in BIRT. esProc JDBC is the data source over which SQL-like SPL queries are executed and return a result set. Then the reporting tool calls the result set to build a report.

### 1. Create a new report and add esprocJDBC data source

Create a new report and add JDBC Data Source type under DataSources and name the new data source esprocJDBC.

![imagepng](http://img.raqsoft.com/file/2018/12/5cccab1c94cb46618518b37debef07d8_image.png)


Click Next button to edit the data source. Select **com.esproc.jdbc.InternalDriver ( v1.0)** after Driver Class, and enter **jdbc:esproc:local://** after Database URL. Leave both user name and password blank.


![imagepng](http://img.raqsoft.com/file/2018/12/12f65fbc554d4ed4b718dcc77430011d_image.png)


 Click Test Connection button and, if the prompt shows _Connection successful!_, the data source is connected. Then Click OK to finish the data source creation.

### 2. Create and call a data set

Create a new data set on New Data Set window. Select the esProcJDBC data source. The data set type is SQL Select Query and data set name is SPLData.


![imagepng](http://img.raqsoft.com/file/2018/12/418e41a0e5b84aad897bae804651d451_image.png)


Click Next to enter the esProc SPL query.

#### Call SPL queries

Create a data table with two fields – _baseNum_ and _square2_, insert 100 records made up of natural numbers less than and equal to 100 and their squares into it, and return the table as result set. The SPL query is: =100.new(~:baseNum,~*~:square2), like the following shows:

![imagepng](http://img.raqsoft.com/file/2018/12/be34a8b503684b30962c8decb52ed9dc_image.png)


Click Preview Results on the left to preview the data set:


![imagepng](http://img.raqsoft.com/file/2018/12/c9e952301fae4712b9e84f7a2a2206ed_image.png)


Click OK to finish data source creation.

Call the data set from the reporting tool:


![imagepng](http://img.raqsoft.com/file/2018/12/b1b77b12bfbb4d7cbf732a633fa9471e_image.png)


View the report on the web:


![imagepng](http://img.raqsoft.com/file/2018/12/484c7093816b4f41a39f14827da275d1_image.png)


#### Access a local file from SPL

You can access a local file from SPL. esProc supports multiple file types, such as TXT, Excel, JSON, CSV and CTX. Both absolute path and relative path can be used to find a file. A relative path is relative to the main directory set in the configuration file. First, let’s look at how to configure the main directory.

Add the following node under < Esproc></ Esproc > in _raqsoftConfig.xml_:
```xml
 <!--esProc main directory, which is an absolute path -->
<mainPath>D:\mainFile</mainPath>
```
Put a to-be-called file, like _employee.txt_, into the main directory. See the above for how to create a new report and add data source. Here the query is:
```
 =file("employee.txt").import@t()
```

![imagepng](http://img.raqsoft.com/file/2018/12/276a7e751a2140ab80b84ce07f6d78ca_image.png)


 Preview the result set:


![imagepng](http://img.raqsoft.com/file/2018/12/96abf9c8fe294d1a9bc0f1d84eb8b1b9_image.png)


As the calculation is simple, you can also use esProc simple SQL syntax to do it:
```sql
 $()select * from employee.txt
```

![imagepng](http://img.raqsoft.com/file/2018/12/e8ad71de75ed40b9a03be6c14e16ce50_image.png)


 The symbol $() means accessing a local file system. The two queries get same result.

#### Call SPL statements that use parameters

Parameters are an important part of a SQL statement. So are they in SPL statements. To query records in _employee.txt_ according to the condition that salary is within a range of \[12000, 20000\] and sort them by salary in ascending order.

Add two parameters _param1_ and _param2_ and set their data types as Integer:

![imagepng](http://img.raqsoft.com/file/2018/12/59fa0ce5061840f88ac00a108be8f873_image.png)


![imagepng](http://img.raqsoft.com/file/2018/12/6f3845803fc24736827bdbb9edec2319_image.png)


Create the data set. The data set type is SQL Stored Procedure Query. The query is: 
```sql
$()select * from employee.txt where SALARY > ? and SALARY< ? order by SALARY
```
![imagepng](http://img.raqsoft.com/file/2018/12/b2c09c3a5e3749a1a20cf1b55de21d7f_image.png)

Configure parameters for the data set:


![imagepng](http://img.raqsoft.com/file/2018/12/e74b5f69ebfd4e109485c361af00b541_image.png)

Preview the data set, where the parameters are by default those set in the above:

![imagepng](http://img.raqsoft.com/file/2018/12/307bcd164f34473084ecd144158d40ab_image.png)


 Call the data set from the reporting tool. Configure the parameters before viewing the finished report on the web:


![imagepng](http://img.raqsoft.com/file/2018/12/4d9c0e887b1941aa88895d7c2f6b106e_image.png)


Here’s the finished report:


![imagepng](http://img.raqsoft.com/file/2018/12/438afe855e3a42428ae2012d26d2a30f_image.png)


#### Call SPL statements that connect to data sources

As a computing engine, one of the most important data sources of esProc JDBC is the database. Let’s look at how to call a SPL statement that connects to the database.

 First, put in place corresponding database driver jars; then set data source information in _raqsoftConfig.xml_. Suppose the data source name used in an SPL statement is _demo_ and the database type is HSQL, then you can configure it like this:

First, put HSQL database driver jar _hsqldb-2.2.8.jar_ under BIRT’s _\[installation directory\]\\plugins\org.eclipse.birt.report.data.oda.jdbc_4.6.0.v20160607212\\driver_;

Second, set data source information in the node < Runtime>< /Runtime> in _raqsoftConfig.xml_.
```xml
<DBList>
<DB name="demo"> <!—data source name-->
<property name="url" value="jdbc:hsqldb:hsql://127.0.0.1/demo" /> <!—url connection-->
<property name="driver" value="org.hsqldb.jdbcDriver" /> <!—database driver-->
<property name="type" value="13" /> <!—database type-->
<property name="user" value="sa" /> <!—user name-->
<property name="password" /> <!--password-->
<property name="batchSize" value="1000" />
<property name="autoConnect" value="true" /><!--Automatically connect or not. If the value is true, use a SQL statement starting with $ to access the database; if it is false, there will be no automatic connection; establish the connection with connect(db) statement before you can access the database -->
<property name="useSchema" value="false" />
<property name="addTilde" value="false" />
<property name="dbCharset" value="UTF-8" />
<property name="clientCharset" value="UTF-8" />
<property name="needTransContent" value="false" />
<property name="needTransSentence" value="false" />
<property name="caseSentence" value="false" />
</DB>
</DBList>
```
Now we’ll query _SALES_ table from _demo_ in SPL to find records whose SELLERID is 3 and ORDERDATE is from 2014-11-01 to 2014-12-12:

 Set three parameters:

![imagepng](http://img.raqsoft.com/file/2018/12/36276a8afac4474ab1aacf9ced5be5b8_image.png)

![imagepng](http://img.raqsoft.com/file/2018/12/cf61a90a403f4b309a2822aa9e603b29_image.png)

![imagepng](http://img.raqsoft.com/file/2018/12/e3236e1c903845f5ace1d4a7a26767eb_image.png)


Create the data set. The data set type is SQL Stored Procedure Query. The query is:
```xml
 $(demo)select * from SALES where SELLERID = ? and ORDERDATE>? and ORDERDATE<?
```

![imagepng](http://img.raqsoft.com/file/2018/12/2e0d0708e54d49d8bb138c544d468bd6_image.png)
 

Configure parameters for the data set:

![imagepng](http://img.raqsoft.com/file/2018/12/0db5b1495b334f099f03f43f1a0f016c_image.png)


 Preview the data set:


![imagepng](http://img.raqsoft.com/file/2018/12/28f1d531a0344f4aaff7a64e10e27850_image.png)


 Call the data set from the reporting tool. Configure the parameters before viewing the finished report on the web:


![imagepng](http://img.raqsoft.com/file/2018/12/b737597050634d8ba7110075e248fe02_image.png)


Here’s the final report:


![imagepng](http://img.raqsoft.com/file/2018/12/8c9feb54e06a4e38bc3ec5a932fe6e8b_image.png)


#### Call SPL script

By integrating esProc JDBC, BIRT can call and execute a single SPL statement as well as the complicated SPL script (whose extension is _dfx_).

| | A | B | C |
| --- | --- | --- | --- |
| 1 | =demo.query("select NAME as CITY, STATEID as STATE from   CITIES") | [] |  |
| 2 | for A1 | =demo.query("select * from STATES where   STATEID=?",A2.STATE) |  |
| 3 |  | if left(B2.ABBR,1)==arg1 | >A2.STATE=B2.NAME |
| 4 |  |  | >B1=B1|A2 |
| 5 | return B1 |  | |


**Explanation:**

There are two tables – CITIES and STATES. Traverse records in CITIES and find corresponding STATES record by CITIES. STATES, during which if the first letter of STATES.ABBR is equal to parameter _arg1_, then assign STATES.NAME to CITIES.STATE, and add this record in CITIES to B1. The final result set returned is B1’s value.

The above cellset file receives data from the data source _demo_ and uses parameter _arg1_:


![imagepng](http://img.raqsoft.com/file/2018/12/8174d61d76454d4e83db06a17ea99888_image.png)


 See the above instances for the data source configuration. The cellset file is saved as _city.dfx_. A _dfx_ file can be saved in the BIRT’s class path or in the main directory set in _raqsoftConfig.xml_. If there are many _dfx_ files, we can put them in the _dfx_’s search path for easy management and maintenance. Here’s how to configure a search path:

 Add the following content under < Esproc>  <\\Esproc> in _raqsoftConfig.xml_:
```xml
<dfxPathList>
 <dfxPath>D:\dfxFile</dfxPath>
 <!--Configure dfx file’s search path, which is an absolute path; multiple paths are allowed and separated by the semicolon -->
 </dfxPathList>
```
 Create a report parameter:

![imagepng](http://img.raqsoft.com/file/2018/12/38bbc9a80af840279708f1d8608e77fb_image.png)


Create the data set. The data set type is SQL Stored Procedure Query. The query is:{call city(?)}

![imagepng](http://img.raqsoft.com/file/2018/12/567c002d1d1e4863984a2a51199bea8e_image.png)


Configure a parameter for the data set:


![imagepng](http://img.raqsoft.com/file/2018/12/0aaab219043240d3b9f52985f5dea8c6_image.png)


Preview the data set:

![imagepng](http://img.raqsoft.com/file/2018/12/13498ceb55114e7fa1fa671d9f2748fa_image.png)


Call the data set from the reporting tool. Configure the parameters before viewing the finished report on the web:

![imagepng](http://img.raqsoft.com/file/2018/12/edaf43c9098549ad8d3b066e6200aad1_image.png)


Here’s the final report:

![imagepng](http://img.raqsoft.com/file/2018/12/69dc22387bdf4676bbec0ab11240007f_image.png)