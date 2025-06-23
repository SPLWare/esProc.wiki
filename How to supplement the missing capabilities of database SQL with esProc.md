Some database SQL lacks necessary capabilities and usually requires writing large sections of code to indirectly implement similar functions. In some cases, stored procedures are even used to drive architecture changes. Common examples include: generating time series, retaining grouped subsets, dynamic row column conversion, natural numbering, relative position, generating multiple records by sequence and set, cumulative calculation, conditional grouping, cross database calculation, set calculation, sequence calculation, self-association structure, recursive calculation, aligned association, etc. Use the following examples to quickly experience it.

Generate time series: The Time field of a certain database table is time, and the time interval is sometimes greater than 1 minute.

| Time | Value |
| --- | --- |
| 10:10:05 | 3 |
| 10:11:06 | 4 |
| 10:13:13 | 5 |
| 10:13:19 | 9 |
| 10:13:32 | 8 |
| 10:14:35 | 2 |

Now we need to divide the data into windows every minute, fill in the missing windows, and count four values for each window: the last start_value of the previous window; The last item in this window; The minimum value of this window; The maximum value of this window. The start value in the first minute is based on the first record in this window; If data for a certain window is missing, replace it with the last record of the previous window.

| start | end | start_value | end_value | min | max |
| --- | --- | --- | --- | --- | --- |
| 10:10:00 | 10:11:00 | 3 | 3 | 3 | 3 |
| 10:11:00 | 10:12:00 | 3 | 4 | 4 | 4 |
| 10:12:00 | 10:13:00 | 4 | 4 | 4 | 4 |
| 10:13:00 | 10:14:00 | 4 | 8 | 5 | 9 |
| 10:14:00 | 10:15:00 | 8 | 2 | 2 | 2 |

The SQL of many databases does not have a convenient way to generate a month sequence, and many databases require multiple nested queries and window functions to indirectly implement it.

Retain grouped subsets: A table stores events that occur for multiple accounts on multiple dates.

| Row | Account Number | Date |
| --- | --- | --- |
| 1 | 1001 | 2011-01-10 |
| 2 | 1001 | 2011-02-01 |
| 3 | 1001 | 2011-02-20 |
| 4 | 1001 | 2011-02-22 |
| 5 | 2001 | 2011-04-11 |
| 6 | 2001 | 2012-01-01 |
| 7 | 2001 | 2012-01-30 |
| 8 | 2001 | 2012-02-09 |

Now we need to find a pair of events that meet the criteria under each account, namely: event a with the earliest date, and event b with the earliest date among events that are more than 30 days away from event a.

| Row | Account Number | Date |
| --- | --- | --- |
| 1 | 1001 | 2011-01-10 |
| 3 | 1001 | 2011-02-20 |
| 5 | 2001 | 2011-04-11 |
| 6 | 2001 | 2012-01-01 |

After SQL grouping, it must aggregate immediately, making it difficult to filter records based on condition b. It can only be indirectly implemented using a join statement in conjunction with multiple CTE clauses.



Dynamic row column conversion: A certain database table records the monthly sales of different products, where the values of the products are unknown.

| product | month | amount |
| --- | --- | --- |
| AA | 1 | 100 |
| AA | 1 | 150 |
| AA | 2 | 200 |
| AA | 2 | 120 |
| BB | 2 | 180 |
| BB | 2 | 220 |
| CC | 3 | 80 |

Now we need to group by product and month, sum up sales amount, and then convert products from rows to columns.

| month | AA | BB | CC |
| --- | --- | --- | --- |
| 1 | 250 |||
| 2 | 320 || 400 |
| 3 |  |  | 80 |

Some databases lack dynamic row column conversion capability in SQL, and column names must be written when converting rows to columns. Many databases can only use stored procedures instead.



esProc SPL has a rich built-in calculation library that can supplement the missing SQL capabilities of these databases, such as the three examples above:

<a href="https://c.esproc.com/article/1742378003626" target="_blank">"https://c.esproc.com/article/1742378003626"</a>



<a href="https://c.scudata.com/article/1735173106193" target="_blank">"https://c.scudata.com/article/1735173106193"</a>



<a href="https://c.esproc.com/article/1741597722712" target="_blank">"https://c.esproc.com/article/1741597722712"</a>

Next, let's try how to integrate esProc into an application.

Download esProc first, recommend standard edition:<a href="https://www.esproc.com/download-esproc/" target="_blank">https://www.esproc.com/download-esproc/</a> <a href="https://www.raqsoft.com.cn/download/download-jsq" target="_blank"></a>




After installation, try to see if esProc IDE can access the database normally. First, place the JDBC Driver of the database in the directory "[installation directory] \ common \ jdbc", which is one of the class paths of esProc. For example, JDBC for mySQL:


![Picture1png](https://img.scudata.com.cn/file/2025/04/a5b9aea043b848db861e771c00cf73ae_Picture1.png)
Open esProc IDE, find the menu "Tool ->Connect to Data Source", create a new JDBC data source, and fill in the specific database connection information. Here is a data source for mySQL:

![Picture2png](https://img.scudata.com.cn/file/2025/04/e8830185278e4063834cb5d313ff1a1e_Picture2.png)
Return to the data source interface and try to connect to the data source. When performing cross database operations, multiple data sources can be connected simultaneously. If the data source name turns pink, it indicates successful configuration.

![Picture3png](https://img.scudata.com.cn/file/2025/04/2244a8af52a643af9c0078ffa9c3ab96_Picture3.png)
Create a new script in the IDE, write SPL statements, connect to the MySQL database, and load the data from the first example:
```
=connect("mysql").query@x("select * from main")
```
Press ctrl-F9 to execute, and you can see the execution result on the right side of the IDE, presented in the form of a data table, which is very convenient for debugging SPL code.

![Picture4png](https://img.scudata.com.cn/file/2025/04/c6903f6f7c4646bb9f0b0c8c5d23b6b8_Picture4.png)
After loading the data normally, you can write the formal SPL code. Example 1:

|  | 　A |
| --- | --- |
| 1 | =connect("mysql").query@x("select * from main where time&gt;? and time&lt;=?",arg1,arg2) |
| 2 | =A1.run(Time=time@m(Time)) |
| 3 | =list=periods@s(A2.min(Time),A2.max(Time),60) |
| 4 | =A2.align@a(list,Time) |
| 5 | =A4.new(list(#):start, elapse@s(start,60):end, sv=ifn(end_value[-1],~.Value):start_value, ifn(~.m(-1).Value, sv):end_value, ifn(~.min(Value),sv):min, ifn(~.max(Value),sv):max) |

First, filter with parameters; Then change the time to full minutes; Generate a continuous time series of minutes; Align the data in time series, with each group of data corresponding to a one minute window; Generate a new record using each group of data as required.



Save the above script in a directory, such as D: \ data \ procMain.splx. After running it, you can see the result:


![Picture5png](https://img.scudata.com.cn/file/2025/04/7d0f76d3f0a34b0b939a723aa883e51d_Picture5.png)
The second example:

|  | 　A |
| --- | --- |
| 1 | =connect("mysql").query@x("select * from ventas") |
| 2 | =A1.group(#2) |
| 3 | =A2.conj(~1 | ~.select@1((#3 - A2.~1.#3)&gt;30)) |

Load data; Group by two fields, but do not aggregate; Select the first record of each group, and then filter out records that are more than 30 days away from the first record, and also select the first record; Merge these two records and finally merge the processing results of each group.



Save as D: \ data \ proc2.splx, execute and see the result:


![Picture6png](https://img.scudata.com.cn/file/2025/04/341876e42d8144aeabad2337174828cd_Picture6.png)
The third example:
```
=connect("mysql").query@x("select * from ventas").pivot@s(month;product,sum(amount))
```
Dynamic transposition after loading data, execution result:

![Picture7png](https://img.scudata.com.cn/file/2025/04/7d3bcb6b722b48f3b3b2e6355037bb77_Picture7.png)
After debugging in the IDE, you can integrate the esProc into the Java environment.
Find the esProc JDBC related jar package from the directory "[Installation directory] \ esProc \ lib": esproc-bin-xxxx.jar, icu4j_60.3.jar.

![Picture8png](https://img.scudata.com.cn/file/2025/04/614b0f13c8264d72b722c3c16a61c790_Picture8.png)
Deploy these two jars to the class path of the Java development environment.
Find the esProc configuration file raqsoftConfig. xml from the directory "[Installation directory] \ esProc \ config" and deploy it to the Java development environment's class path.

![Picture9png](https://img.scudata.com.cn/file/2025/04/c00f18fff54841849b988cf04f9701c1_Picture9.png)
The configuration item to be changed in the configuration file is mainPath, which represents the default path for scripts and other files. Note that the information of the data source is also in the configuration file.
Next, you can write Java code to call SPL scripts through esProc JDBC. Example 1:
```
Class.forName("com.esproc.jdbc.InternalDriver");
Connection con= DriverManager.getConnection("jdbc:esproc:local://");
PreparedStatement st = con.prepareCall("call procMain(?,?)");
st.setTime(1,Time.valueOf("10:00:00"));
st.setTime(2,Time.valueOf("11:00:00"));
ResultSet rs = st.executeQuery();
```
As can be seen, the process of calling SPL scripts is the same as calling stored procedures. The calculated result is as follows:

![Picture10png](https://img.scudata.com.cn/file/2025/04/1095d3ddb6e04a57b87ae17550f5e9db_Picture10.png)
Script files are not a must, SPL scripts can be converted into SPL code and embedded in Java like SQL. First, open the script file of Example 2 in the IDE, select cells A1-A3 with code, and then click the menu "Edit ->Copy ->Code copy". This will convert the grid code of multiple rows and columns into single line SPL code, which will be temporarily stored in the clipboard.

![Picture11png](https://img.scudata.com.cn/file/2025/04/1f75a3954472425f84a751a014f12210_Picture11.png)
Copy the converted SPL code into Java code:
```
Connection con= DriverManager.getConnection("jdbc:esproc:local://");
PreparedStatement st = con.prepareStatement("==connect(\"mysql\").query@x(\"select * from ventas\")\n=A1.group(#2) \n=A2.conj(~1 | ~.select@1((#3 - A2.~1.#3)>30))");
ResultSet rs = st.executeQuery();
```
As can be seen, the process of calling SPL code in Java is the same as calling SQL code. After running, you can see the result:

![Picture12png](https://img.scudata.com.cn/file/2025/04/08673851a95a4352b6e805236f47eabb_Picture12.png)
Some SPL code is relatively simple and does not need to be written and debugged using esProc IDE, so it can be directly written in Java. For example, in Example 3, embedding SPL code directly in Java:
```
Connection con= DriverManager.getConnection("jdbc:esproc:local://");
PreparedStatement st = con.prepareStatement("=connect(\"mysql\").query@x(\"select * from ventas\").pivot@s(month;product,sum(amount))");
ResultSet rs = st.executeQuery();
```
The execution result looks like the following:

![Picture13png](https://img.scudata.com.cn/file/2025/04/805305ff9d0340438aa3ced91360102a_Picture13.png)
There are many examples on the esProc official website to supplement the SQL missing capabilities, and developers can look for solutions when encountering problems.

