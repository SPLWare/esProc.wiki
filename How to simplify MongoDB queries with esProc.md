
The native query syntax of MongoDB is quite cumbersome, and simple tasks require long code. Complex calculations are even more difficult to implement, such as:

<a href="https://c.esproc.com/article/1741759546129" target="_blank">SPL assists MongoDB: Only keep the running total for the last item in the partition</a>

<a href="https://c.esproc.com/article/1741658603058" target="_blank">SPL assists MongoDB: Replace substring in array of objects with nested objects</a>

<a href="https://c.esproc.com/article/1741314956132" target="_blank">SPL assists MongoDB: Find multiple latest by filter criteria</a>

esProc provides a MongoDB API with built-in powerful calculation functions that simplify MongoDB queries.

Next, let's try how to integrate esProc into an application.

Download and install esProc first, recommend standard version:

<a href="https://www.esproc.com/download-esproc/" target="_blank">https://www.esproc.com/download-esproc/</a>


![Picture2_ENpng](https://img.scudata.com.cn/file/2025/04/271b85973f5249cd9fe38caad3ec255f_Picture2_EN.png)
Then download the esProc external library to access external data sources such as MongoDB, also from the above address.
Extract the zip file of the external library to any directory, such as d:\esProcSTD\extlib
Start the esProc IDE, open the menu "Tools ->Options", find the configuration item "External library directory", and navigate to the directory you just found.

![Picture3png](https://img.scudata.com.cn/file/2025/04/9616ff493b33436883bc979b9d5ea866_Picture3.png)
After navigating to the external library directory, a list of data sources will be displayed, and check MongoCli in the list.

![Picture4png](https://img.scudata.com.cn/file/2025/04/b87c6596ab354f92b3d7b4dab8fa23fb_Picture4.png)
Restart the IDE, create a new script, write the following code, and load the data from Example 1:

|  | A |
| --- | --- |
| 1 | =mongo_open("mongodb://127.0.0.1:27017/local") |
| 2 | =mongo_shell@d(A1, "{'find':'grp_score','projection':{'_id':0}}") |
| 3 | =mongo_close(A1) |

Press ctrl-F9 to execute, and you can see the execution result of A2 on the right side of the IDE, presented in the form of a data table, which is very convenient for debugging SPL code.


![Picture5png](https://img.scudata.com.cn/file/2025/04/36dc6776d46f4391bb8d3050721d62d1_Picture5.png)
<a target="_blank">After simply loading data from MongoDB, SPL can be used to simplify complex MongoDB queries. The complete code for the first example is:</a>

|  | A |
| --- | --- |
| 1 | =mongo_open("mongodb://127.0.0.1:27017/local") |
| 2 | =mongo_shell@d(A1, "{'find':'grp_score','projection':{'_id':0}}") |
| 3 | =mongo_close(A1) |
| 4 | =A2.select(seq>=arg1 && seq<=arg2) |
| 5 | =A4.group(grp;(a=~.sort(seq),a.m(-1).x=a.sum(score))) |
| 6 | =json(A4) |

Filter the data through parameters first, and then write the aggregation value on the last record of this group. After running, you can see the result:


![Picture6png](https://img.scudata.com.cn/file/2025/04/a39aaaf04f2740f08202a0470a2ec9e9_Picture6.png)
Save the above script in a directory, such as D:\data\grp_score.splx, which will be used in subsequent Java code.



Example 1 above is single-layer data, and Example 2 below is multi-layer data:

|  | A |
| --- | --- |
| 1 | =mongo_open("mongodb://127.0.0.1:27017/local") |
| 2 | =mongo_shell@d(A1, "{'find':'meetings','projection':{'_id':0}}") |
| 3 | =mongo_close(A1) |
| 4 | =A2.run(organizer.run(avatar="https://new.com/"+mid(avatar,17)), meetings.run(owner.run(avatar="https://new.com/"+mid(avatar,17)), participants.run(avatar="https://new.com/"+mid(avatar,17)) ) ) |

On the right side of the IDE, you can expand and observe multiple layers of data layer by layer, where the structure of A2 is as follows:


![Picture7png](https://img.scudata.com.cn/file/2025/04/a9064aef12084d2d8ca77bb0e9ebcffe_Picture7.png)
Similarly, save the above script in a directory, such as D:\data\meetings.splx.
After debugging in the IDE, configure the Java application environment.
Find the esProc JDBC related jars from the directory "[Installation directory]\esProc\lib": esproc-bin-xxxx.jar, icu4j_60.3.jar.

![Picture8png](https://img.scudata.com.cn/file/2025/04/e80f93ccd85349dc80165e915738c44c_Picture8.png)

Deploy these two jars to the class path of the Java development environment. The jars of external libraries will be dynamically loaded through configuration files and do not require manual deployment.
Find the esProc configuration file raqsoftConfig.xml from the directory "[Installation directory]\esProc\config" and deploy it to the Java development environment's class path.

![Picture9png](https://img.scudata.com.cn/file/2025/04/eff93bc27ed740e6a677d6fa1b7dba6d_Picture9.png)
There are two important configuration items: mainPath, this is the default path for scripts and other files; importLibs->lib, this is the enabled external library. It can be manually modified in the configuration file or through the configuration interface in the IDE.
Next, you can write Java code to execute SPL through esProc JDBC. Let's try Example 1 first:
```
Class.forName("com.esproc.jdbc.InternalDriver");
Connection con= DriverManager.getConnection("jdbc:esproc:local://");
PreparedStatement st = con.prepareCall("call grp_score(?,?)");
st.setInt(1,1);
st.setInt(2,4);
ResultSet rs = st.executeQuery();
```
After running, you can see the result:

![Picture10png](https://img.scudata.com.cn/file/2025/04/e10b2325f82d4d3fb4eb968b2ee99c44_Picture10.png)
As can be seen, the process of esProc JDBC calling SPL scripts is the same as that of database JDBC calling stored procedures.
Example 2 is similar, calling SPL script with file name in Java:
```
Class.forName("com.esproc.jdbc.InternalDriver");
Connection con= DriverManager.getConnection("jdbc:esproc:local://");
PreparedStatement st = con.prepareCall("call meetings()");
ResultSet rs = st.executeQuery();
```
The execution result looks like the following:

![Picture11png](https://img.scudata.com.cn/file/2025/04/cb6ae3f2649a47e2ac46a430b0890c50_Picture11.png)
esProc also supports simple SQL, making it convenient for database programmers to use. For example, loading the data from Example 1 and then executing SQL, the script can be written as follows:

|  | A |
| --- | --- |
| 1 | =mongo_open("mongodb://127.0.0.1:27017/local") |
| 2 | =mongo_shell@d(A1, "{'find':'grp_score','projection':{'_id':0}}") |
| 3 | =mongo_close(A1) |
| 4 | $select case grp when 'A' then 'Class 1' when 'B' then 'Class 2' else 'others' end level,sum(score) as subtotal from {A2} where seq>=? and seq<=? group by grp ;arg1,arg2 |
| 5 | return A4 |

Save the script file as grp_scoreSQL.splx, and the result after execution is as follows:


![Picture12png](https://img.scudata.com.cn/file/2025/04/5d8aa0acebe54cdc801f4b6b70ade307_Picture12.png)
There are many examples of simplifying MongoDB queries on the esProc official website. Those interested can take a look.
