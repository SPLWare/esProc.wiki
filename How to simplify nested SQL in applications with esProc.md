In data analysis or reporting applications, various complex SQL statements are sometimes encountered: nested in multiple layers, self-join, dynamically transposing, …

Here are some exmaples:

<a href="https://c.esproc.com/article/1741597722712" target="_blank">From SQL to SPL：Create columns from distinct values of a column</a>

<a href="https://c.esproc.com/article/1742378003626" target="_blank">From SQL to SPL: Statistics by time window</a>

<a href="https://c.esproc.com/article/1737104385896" target="_blank">From SQL to SPL: Align the existing data to the corresponding position and fill in any missing data with 0</a>

For the same task, the code of esProc SPL is simpler and easier to understand than SQL.

Next, let's try how to integrate esProc in applications and simplify these complex SQL statements.

Download esProc first, recommend standard edition: <a href="https://www.esproc.com/download-esproc/" target="_blank">https://www.esproc.com/download-esproc/</a>

After installing esProc, try to see if the esProc IDE can access the database normally. First, place the JDBC driver of the database in the directory "[installation directory] \ common \ jdbc", which is one of the class paths of esProc. For example, JDBC for PostgreSQL:


![Picture1png](https://img.scudata.com.cn/file/2025/03/b6abf9fcf0a949a98a64ecd22c0782ba_Picture1.png)
Start esProc IDE, find the menu "Tool ->Connect to Data Source", create a new JDBC data source, fill in the specific database connection information, and note that the data source name will be used in future code.

![Picture2png](https://img.scudata.com.cn/file/2025/03/3309279a9cb74c19ad53be5f2e7e7db6_Picture2.png)
Return to the data source dialog and connect to the data source that was just configured. If the data source name turns pink, it indicates successful configuration.

![Picture3png](https://img.scudata.com.cn/file/2025/03/3671869c95264671bcce76dec7c9be41_Picture3.png)
Create a new script in the IDE, write SPL statements, connect to the PostgreSQL database, and load the data from the first example using simple SQL:
```
=connect("pg16").query@x("select * from ventas")
```
Press ctrl-F9 to execute, and you can see the execution result on the right side of the IDE, presented in the form of a data table, which is very convenient for debugging SPL code.

![Picture4png](https://img.scudata.com.cn/file/2025/03/2b28e066ad4a4ffbb6eb084d8816fb69_Picture4.png)
After simply loading data from the database, SPL can be used to simplify complex SQL. For example, the complete code for the first example is:
```
=connect("pg16").query@x("select * from ventas where month>=? and month<=?",arg1,arg2).pivot@s(month;product,sum(amount))
```
First filter with parameters, then transpose the grouped summary, and the result is on the right:

![Picture5png](https://img.scudata.com.cn/file/2025/03/0814e5fb6ff84700a338649b9864ee8b_Picture5.png)
The first example has less code and can be written entirely in one cell. Some operations have more code and are suitable for step-by-step writing in multiple cells for easy debugging. For example, the second example: Statistics by time window.

|  | A |
| --- | --- |
| 1 |  =connect("pg16").query@x("select * from main where time>? and time<=?",arg1,arg2) |
| 2 |  =A1.run(time=time@m(time)) |
| 3 |  =list=periods@s(A2.min(time),A2.max(time),60) |
| 4 |  =A2.align@a(list,time) |
| 5 |  =A4.new(list(#):start, elapse@s(start,60):end, sv=ifn(end_value[-1],~.value):start_value, ifn(~.m(-1).value, sv):end_value, ifn(~.min(value),sv):min, ifn(~.max(value),sv):max) |

Save the above script as a file, such as D:\data\mainProc.splx. After running it, you can see the result:


![Picture6png](https://img.scudata.com.cn/file/2025/03/ecb269d339654f60a1473cb158e65ca5_Picture6.png)

After debugging in the IDE, configure the Java application environment.
Find the esProc JDBC related jar files from the directory "[Installation directory]\esProc\lib": esproc-bin-xxxx.jar, icu4j_60.3.jar.
![Picture7png](https://img.scudata.com.cn/file/2025/03/4a3c463336914783b4c2e2423a03e75f_Picture7.png)

Deploy these two jars to the class path of the Java development environment.
Find the esProc configuration file raqsoftConfig. xml from the directory "[Installation directory]\esProc\config" and deploy it to the Java development environment's class path.
![Picture8png](https://img.scudata.com.cn/file/2025/03/daf5cd86eef94346ba654a44409b30cf_Picture8.png)

The configuration item to be changed in the configuration file is mainPath, which represents the default path for scripts and other files. Note that the information of the data source is also in the configuration file.
Next, you can write Java code to execute SPL through esProc JDBC. Let's try Example 2 first:
```
Class.forName("com.esproc.jdbc.InternalDriver");
Connection con= DriverManager.getConnection("jdbc:esproc:local://");
PreparedStatement st = con.prepareCall("call mainProc(?,?)");
st.setTime(1,Time.valueOf("10:00:00"));
st.setTime(2,Time.valueOf("11:00:00"));
ResultSet rs = st.executeQuery();
```
After running, you can see the result:

![Picture9png](https://img.scudata.com.cn/file/2025/03/18fb734c73d0421a8c721da7c04a9c01_Picture9.png)
As can be seen, the process of esProc JDBC calling SPL scripts is the same as that of database JDBC calling stored procedures.
Example 1 has relatively short code, so you can directly embed SPL code into Java without saving the code in a script file.
```
PreparedStatement st = con.prepareStatement("=connect(\"pg16\").query@x(\"select * from ventas where month>=? and month<=?\",?,?).pivot@s(month;product,sum(amount))");
st.setInt(1,2);
st.setInt(2,4);
ResultSet rs = st.executeQuery();
```
After execution, you can see the calculation result:

![Picture10png](https://img.scudata.com.cn/file/2025/03/8e97f90c7f5540eb94f52cb9979d2754_Picture10.png)
As can be seen, the process of embedding SPL into Java is the same as embedding SQL into Java.
SPL scripts can be converted into SPL code, for example, in Example 2, first open the script file in the IDE, select cells A1-A5 with code, and then click the menu "Edit ->Copy ->Code copy". This converts the grid code of multiple rows and columns into single line SPL code, which is temporarily stored in the clipboard.


![Picture11png](https://img.scudata.com.cn/file/2025/03/ec7a8dc145cb4570a9e0c45807d52300_Picture11.png)
Copy the converted SPL code into Java code, replace parameter names with question marks, and execute. The result is as follows:

![Picture12png](https://img.scudata.com.cn/file/2025/03/125f8cfaccac4b428d8b4c52879c5049_Picture12.png)
There are many examples of simplified SQL on the esProc official website that database programmers should not miss.

