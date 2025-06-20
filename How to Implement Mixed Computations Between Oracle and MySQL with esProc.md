Logical data warehouses can implement multi-source mixed computations, but require configuring views and preprocessing data, resulting in an overly heavyweight architecture. DuckDB offers a lightweight solution but lacks a native Oracle connector, rendering custom development too complex. esProc, as another lightweight solution, supports the common JDBC interface, enabling mixed computations between any RDBs.

First, download and install esProc (Standard Edition recommended): <a href="https://www.esproc.com/download-esproc/" target="_blank">https://www.esproc.com/download-esproc/</a>

Place the database’s JDBC driver in the directory ‘[Installation Directory]\common\jdbc,’ which is one of esProc’s classpath directories. The following are the JDBC drivers for MySQL and Oracle:


![Picture1png](https://img.scudata.com.cn/file/2025/04/4967e9853beb4a509cc26b94d3d5b7c2_Picture1.png)
Open the esProc IDE. From the menu bar, select Tool -> Connect to Data Source to create new JDBC data sources. Enter the connection information for MySQL and Oracle.

![Picture2png](https://img.scudata.com.cn/file/2025/04/ddb1939a92ef4fcc88dc1789230bbf0a_Picture2.png)

![Picture3png](https://img.scudata.com.cn/file/2025/04/20b5333412fb4644a250081efd9d272c_Picture3.png)
Return to the data source interface and connect to the two data source we just configured. If the data source names turn pink, the configuration is successful.

![Picture4png](https://img.scudata.com.cn/file/2025/04/99cef01042f44336ad8041bf287dccd1_Picture4.png)
Create a new script in the IDE, write SPL statements, connect to Oracle, and load the data using a simple SQL query:
```
=connect("orcl_21c").query@x("select * from ALifeSurvey")
```
Press Ctrl+F9 to execute the script. The execution results will appear as a data table on the right side of the IDE, which is convenient for debugging SPL code.

![Picture5png](https://img.scudata.com.cn/file/2025/04/14207d4339bb43249095a9a116372798_Picture5.png)
Once the data is loaded successfully, we can begin to develop the cross-database mixed computation code:

|  | A |  |
| --- | --- | --- |
| 1 | =connect("orcl_21c").query@x("select telNo,age,marital from ALifeSurvey") | =connect("mysql").query@x("select telNo,price from AVehicleSurvey where purchase_year>=? and purchase_year<=?",arg1,arg2) |
| 2 | =join(A1:L, long(TELNO); B1:V, telNo) |
| 3 | =A2.groups(L.AGE, L.MARITAL; avg(V.price):avgPrice) |

Filter the MySQL vehicle insurance survey table using parameters, then perform an inner join with the Oracle life insurance survey table based on phone number. Group the results by age and marital status from the life insurance survey table, and calculate the average vehicle purchase price from the vehicle insurance survey table for each group.

Save the above script to a directory (e.g., D:\data\SurveyCross.splx). Run the script to see the results:


![Picture6png](https://img.scudata.com.cn/file/2025/04/b428e99594a946fb86b14b8825894449_Picture6.png)
The above code loads the data into memory before joining, which is suitable for small data-volume scenarios. For large data-volume scenarios, the data should first be sorted in SQL, and then retrieved and joined simultaneously, which is known as merge and association. The code is:

|  | A |  |
| --- | --- | --- |
| 1 | =now() |
| 2 | =connect("orcl_21c").cursor@x("select telNo,age,marital from ALifeSurveyB order by telNo") | =connect("mysql").cursor@x("select telNo,price from AVehicleSurveyB order by telNo") |
| 3 | =joinx(A2:L, long(TELNO); B2:V, telNo) |
| 4 | =A3.groups(L.AGE, L.MARITAL; avg(V.price):avgPrice) |
| 5 | =output("time cost(seconds):",interval@s(A1,now())) |

The code changes little. It uses the cursor function to retrieve data and the joinx function to merge and associate data, and adds time statistics in A1 and A5.


![Picture7png](https://img.scudata.com.cn/file/2025/04/5366a0ef92604d73bf431638d22049c9_Picture7.png)

The execution time is displayed in the log window in the lower right corner. This shows that for two tables with data volumes exceeding ten million rows, cross-database mixed computation takes approximately 100 seconds.
Having completed debugging in the IDE, the next step is to configure the Java application environment.
Locate the esProc JDBC-related jars, esproc-bin-xxxx.jar and icu4j_60.3.jar, in the [installation directory]\esProc\lib directory.

![Picture8png](https://img.scudata.com.cn/file/2025/04/3dce029d2db44c48ab8aa5efeaa8bae5_Picture8.png)
Place the two jars and the database’s JDBC driver in the classpath of the Java development environment.
Next, locate the esProc configuration file, raqsoftConfig.xml, in the [installation directory]\esProc\config directory. Also, place it in the classpath of the Java development environment.

![Picture9png](https://img.scudata.com.cn/file/2025/04/e45f91d4daa6446c9f75b39af790f496_Picture9.png)
In the configuration file, modify the mainPath setting, which specifies the default path for scripts and other files. Note that the data source information is also in this configuration file.
Now, we can write Java code and use esProc JDBC to execute the SPL script:
```
Class.forName("com.esproc.jdbc.InternalDriver");
Connection con= DriverManager.getConnection("jdbc:esproc:local://");
PreparedStatement st = con.prepareCall("call SurveyCross(?,?)");
st.setInt(1,10);
st.setInt(2,20);
ResultSet rs = st.executeQuery();
```
After execution, the results are visible:

![Picture10png](https://img.scudata.com.cn/file/2025/04/7da19473daf94f10a04a0a41518fe38c_Picture10.png)
As you can see, calling an SPL script with esProc JDBC is the same as calling a stored procedure with a database JDBC driver.
SPL scripts are not mandatory; you can convert them to SPL code and embed them in Java, much like SQL. To do this, open the script file in the IDE, select the cells containing the code (A1-B3), and then click “Edit -> Copy -> Code copy”. This will convert the multi-row, multi-column cellset code to single-line SPL code, which is temporarily stored on the clipboard.

![Picture11png](https://img.scudata.com.cn/file/2025/04/1f32d3d75f20486eb9c613c2d83bd371_Picture11.png)
Copy the converted SPL code into the Java code, replace parameter names with question marks, and then execute the code:
```
PreparedStatement st = con.prepareStatement("==connect(\"orcl_21c\").query@x(\"select telNo,age,marital from ALifeSurvey\")\t=connect(\"mysql\").query@x(\"select telNo,price from AVehicleSurvey where purchase_year>=? and purchase_year<=?\",?,?)\n=join(A1:L, long(TELNO); B1:V, telNo)\t\n=A2.groups(L.AGE, L.MARITAL; avg(V.price):avgPrice)\t");
st.setInt(1,5);
st.setInt(2,10);
ResultSet rs = st.executeQuery();
```
It can be seen that calling SPL code in Java is just like calling SQL code. The results are then visible upon execution:

![Picture12png](https://img.scudata.com.cn/file/2025/04/cd88996452644350986c467af2bab22e_Picture12.png)
esProc offers extensive data source support, including not only RDB but also NoSQL, BigData, cloud storage, message queues, and local files, all of which can be used in mixed computations. Visit the official website for more information.


