MongoDB is a typical NoSQL database. Its document-oriented structure makes both storage and access convenient and efficient. But the database has rather weak computing ability. Computations on MongoDB data, particularly complex ones, are hard to handle. A data computing engine having powerful computing capability is needed to work with MongoDB to achieve relevant computing tasks.

The open-source esProc SPL is a specialized structured data computation engine. It supplies rich class libraries and all-around, database-independent computational capabilities. SPL has an independent procedural syntax that is particularly good at handling complex computations. It can help MongoDB increase its ability to compute, accomplish grouping & aggregation, joins, subqueries, and all the other computing tasks effortlessly.

## Regular queries

It is easy to achieve JOINs MongoDB finds it difficult to handle in SPL:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=mongo_open("mongodb://127.0.0.1:27017/raqdb")</td>
   <td>/Connect   to MongDB</td>
  </tr>
  <tr>
   <td>2</td>
   <td>=mongo_shell(A1,"c1.find()").fetch()</td>
   <td>/Fetch   data from MongoDB</td>
  </tr>
  <tr>
   <td>3</td>
   <td>=mongo_shell(A1,"c2.find()").fetch()</td>
   <td></td>
  </tr>
  <tr>
   <td>4</td>
   <td>=A2.join(user1:user2,A3:user1:user2,output)</td>
   <td>/Perform   join</td>
  </tr>
  <tr>
   <td>5</td>
   <td>>A1.close()</td>
   <td>/Close   connection to MongoDB</td>
  </tr>
 </tbody>
</table>

 

SPL can reuse the result of handling data of a table that is repeatedly involved in computations:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=mongo_open("mongodb://127.0.0.1:27017/raqdb")</td>
   <td></td>
  </tr>
  <tr>
   <td>2</td>
   <td>=mongo_shell(A1,“course.find(,{_id:0})”).fetch()</td>
   <td>/Fetch   data from MongoDB</td>
  </tr>
  <tr>
   <td>3</td>
   <td>=A2.group(Sno).((avg   = ~.avg(Grade), ~.select(Grade>avg))).conj()</td>
   <td>/Get   documents where grading level is above average</td>
  </tr>
  <tr>
   <td>4</td>
   <td>>A1.close()</td>
   <td></td>
  </tr>
 </tbody>
</table>

 

Perform IN conditional query in SPL:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=mongo_open("mongodb://localhost:27017/test")</td>
   <td></td>
  </tr>
  <tr>
   <td>2</td>
   <td>=mongo_shell(A1,"orders.find(,{_id:0})")</td>
   <td>/Fetch   data from MongoDB</td>
  </tr>
  <tr>
   <td>3</td>
   <td>=mongo_shell(A1,"employee.find({STATE:'California'},{_id:0})").fetch()</td>
   <td>/Select   certain employee documents</td>
  </tr>
  <tr>
   <td>4</td>
   <td>=A3.(EID).sort()</td>
   <td>/Get   EID field and sort it</td>
  </tr>
  <tr>
   <td>5</td>
   <td>=A2.select(A4.pos@b(SELLERID)).fetch()</td>
   <td>/Perform   binary search</td>
  </tr>
  <tr>
   <td>6</td>
   <td>>A1.close()</td>
   <td></td>
  </tr>
 </tbody>
</table>

 

SPL’s technique to turn foreign key values to objects – the object-referencing foreign key – creates efficient foreign key pointers:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=mongo_open("mongodb://localhost:27017/local")</td>
   <td></td>
  </tr>
  <tr>
   <td>2</td>
   <td>=mongo_shell(A1,"Progress.find({},   {_id:0})").fetch()</td>
   <td>/Fetch   Progress data</td>
  </tr>
  <tr>
   <td>3</td>
   <td>=A2.groups(courseid;   count(userId):popularityCount)</td>
   <td>/Group   and count by course </td>
  </tr>
  <tr>
   <td>4</td>
   <td>=mongo_shell(A1,"Course.find(,{title:1})").fetch()</td>
   <td>/Get   Course data</td>
  </tr>
  <tr>
   <td>5</td>
   <td>=A3.switch(courseid,A4:_id)</td>
   <td>/Foreign-key-based   join</td>
  </tr>
  <tr>
   <td>6</td>
   <td>=A5.new(popularityCount,courseid.title)</td>
   <td>/Create   result set</td>
  </tr>
  <tr>
   <td>7</td>
   <td>=A1.close()</td>
   <td></td>
  </tr>
 </tbody>
</table>

 

SPL achieves APPLY algorithm in a simple way:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=mongo_open("mongodb://127.0.0.1:27017/raqdb")</td>
   <td></td>
  </tr>
  <tr>
   <td>2</td>
   <td>=mongo_shell(A1,"users.find()").fetch()</td>
   <td>/Fetch   users data</td>
  </tr>
  <tr>
   <td>3</td>
   <td>=mongo_shell(A1,"workouts.find()").fetch()</td>
   <td>/Fetch   workouts data</td>
  </tr>
  <tr>
   <td>4</td>
   <td>=A2.conj(A3.select(A2.workouts.pos(_id)).derive(A2.name))</td>
   <td>/Get   matching _id values from the sequence of workouts documents </td>
  </tr>
  <tr>
   <td>5</td>
   <td>>A1.close()</td>
   <td></td>
  </tr>
 </tbody>
</table>

 

SPL’s way of performing set-oriented calculations – intersection, union, difference and concatenation: 

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=mongo_open("mongodb://127.0.0.1:27017/raqdb")</td>
   <td></td>
  </tr>
  <tr>
   <td>2</td>
   <td>=mongo_shell(A1,"emp1.find()").fetch()</td>
   <td></td>
  </tr>
  <tr>
   <td>3</td>
   <td>=mongo_shell(A1,"emp2.find()").fetch()</td>
   <td></td>
  </tr>
  <tr>
   <td>4</td>
   <td>=[A2,A3].conj()</td>
   <td>/Concatenation   of sequences</td>
  </tr>
  <tr>
   <td>5</td>
   <td>=[A2,A3].merge@ou()</td>
   <td>/Union   by whole row comparison</td>
  </tr>
  <tr>
   <td>6</td>
   <td>=[A2,A3].merge@ou(_id,   NAME)</td>
   <td>/Union   by key value comparison</td>
  </tr>
  <tr>
   <td>7</td>
   <td>=[A2,A3].merge@oi()</td>
   <td>/Intersection   by whole row comparison</td>
  </tr>
  <tr>
   <td>8</td>
   <td>=[A2,A3].merge@oi(_id,   NAME)</td>
   <td>/Intersection   by key value comparison</td>
  </tr>
  <tr>
   <td>9</td>
   <td>=[A2,A3].merge@od()</td>
   <td>/Difference   by whole row comparison</td>
  </tr>
  <tr>
   <td>10</td>
   <td>=[A2,A3].merge@od(_id,   NAME)</td>
   <td>/Difference   by key value comparison</td>
  </tr>
  <tr>
   <td>11</td>
   <td>>A1.close()</td>
   <td></td>
  </tr>
 </tbody>
</table>

 

Get sequence number of a member in a sequence in SPL:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=mongo_open("mongodb://localhost:27017/local)</td>
   <td></td>
  </tr>
  <tr>
   <td>2</td>
   <td>=mongo_shell(A1,"users.find({name:'jim'},{name:1,friends:1,_id:0})").fetch()</td>
   <td></td>
  </tr>
  <tr>
   <td>3</td>
   <td>=A2.friends.pos("luke")</td>
   <td>/Get   sequence numbers of members in sequence friends</td>
  </tr>
  <tr>
   <td>4</td>
   <td>=A1.close()</td>
   <td></td>
  </tr>
 </tbody>
</table>

 

Perform intersection of multi-member collections in SPL:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>[Chemical,   Biology, Math]</td>
   <td>/Courses</td>
  </tr>
  <tr>
   <td>2</td>
   <td>=mongo_open("mongodb://127.0.0.1:27017/raqdb")</td>
   <td></td>
  </tr>
  <tr>
   <td>3</td>
   <td>=mongo_shell(A2,"student.find()").fetch()</td>
   <td>/Fetch   student data</td>
  </tr>
  <tr>
   <td>4</td>
   <td>=A3.select(Lesson^A1!=[])</td>
   <td>/Get   documents where at least one course is selected</td>
  </tr>
  <tr>
   <td>5</td>
   <td>=A4.new(_id,   Name, ~.Lesson^A1:Lession)</td>
   <td>/Get   the final result</td>
  </tr>
  <tr>
   <td>6</td>
   <td>>A2.close()</td>
   <td></td>
  </tr>
 </tbody>
</table>

## Complex queries

Getting TopN in SPL:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
   <td>B</td>
   <td></td>
  </tr>
  <tr>
   <td>1</td>
   <td>=mongo_open("mongodb://127.0.0.1:27017/test")</td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td>2</td>
   <td>=mongo_shell(A1,"last3.find(,{_id:0};{variable:1})")</td>
   <td>/Get   last3 data and sort it by variable</td>
   <td></td>
  </tr>
  <tr>
   <td>3</td>
   <td>for   A2;variable</td>
   <td>=A3.top(3;-timestamp)</td>
   <td>/Get   the three documents having the latest timestamps</td>
  </tr>
  <tr>
   <td>4</td>
   <td></td>
   <td>=@|B3</td>
   <td>/Append   the selected documents to B4</td>
  </tr>
  <tr>
   <td>5</td>
   <td>=B4.minp(~.timestamp)     </td>
   <td>/ Get   documents with earliest timestamp</td>
   <td></td>
  </tr>
  <tr>
   <td>6</td>
   <td>>mongo_close(A1)</td>
   <td></td>
   <td></td>
  </tr>
 </tbody>
</table>

 

Summarize a nested-structure collection in SPL:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=mongo_open("mongodb://127.0.0.1:27017/raqdb")</td>
  </tr>
  <tr>
   <td>2</td>
   <td>=mongo_shell(A1,"computer.find()").fetch()</td>
  </tr>
  <tr>
   <td>3</td>
   <td>=A2.new(_id:ID,income.array().sum():INCOME,output.array().sum():OUTPUT)</td>
  </tr>
  <tr>
   <td>4</td>
   <td>>A1.close()</td>
  </tr>
 </tbody>
</table>

 

Combine subdocuments made up of multiple attributes in SPL:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
   <td>B</td>
   <td>C</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=mongo_open("mongodb://localhost:27017/local")</td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td>2</td>
   <td>=mongo_shell(A1,"c1.find(,{_id:0};{name:1})")</td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td>3</td>
   <td>=create(_id,   readUsers)</td>
   <td></td>
   <td>/Create   result table sequence</td>
  </tr>
  <tr>
   <td>4</td>
   <td>for   A2;name</td>
   <td>=A4.conj(acls.read.users|acls.append.users|acls.edit.users|acls.fullControl.users).id()</td>
   <td>/Get   all users fields</td>
  </tr>
  <tr>
   <td>5</td>
   <td></td>
   <td>>A3.insert(0,   A4.name, B4)</td>
   <td>/Insert   the current group of data to the result set</td>
  </tr>
  <tr>
   <td>6</td>
   <td>=A1.close()</td>
   <td></td>
   <td></td>
  </tr>
 </tbody>
</table>

 

Query nested List subdocument in SPL:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=mongo_open("mongodb://localhost:27017/local")</td>
   <td></td>
  </tr>
  <tr>
   <td>2</td>
   <td>=mongo_shell(A1,"Cbettwen.find(,{_id:0})").fetch()</td>
   <td></td>
  </tr>
  <tr>
   <td>3</td>
   <td>=A2.conj((t=~.objList.data.dataList,t.select((s=float(~.split@c1()(1)),   s>6154 && s<=6155))))</td>
   <td>/ Get   eligible strings</td>
  </tr>
  <tr>
   <td>4</td>
   <td>=A1.close()</td>
   <td></td>
  </tr>
 </tbody>
</table>

 

SPL Cross-sector aggregation:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=mongo_open("mongodb://localhost:27017/local")</td>
  </tr>
  <tr>
   <td>2</td>
   <td>=mongo_shell(A1,"student.find()").fetch()</td>
  </tr>
  <tr>
   <td>3</td>
   <td>=A2.group(school)</td>
  </tr>
  <tr>
   <td>4</td>
   <td>=A3.new(school:school,~.align@a(5,sub1).(~.len()):sub1,~.align@a(5,sub2).(~.len()):sub2)</td>
  </tr>
  <tr>
   <td>5</td>
   <td>=A4.new(school,sub1(5):sub1-5,sub1(4):sub1-4,sub1(3):sub1-3,sub1(2):sub1-2,sub1(1):sub1-1,sub2(5):sub2-5,sub2(4):sub2-4,sub2(3):sub2-3,sub2(2):sub2-2,sub2(1):sub2-1)</td>
  </tr>
  <tr>
   <td>6</td>
   <td>=A1.close()</td>
  </tr>
 </tbody>
</table>

 

SPL segment-based grouping:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>[3000,5000,7500,10000,15000]</td>
   <td>/Intervals   of Sales for segmentation</td>
  </tr>
  <tr>
   <td>2</td>
   <td>=mongo_open("mongodb://127.0.0.1:27017/raqdb")</td>
   <td></td>
  </tr>
  <tr>
   <td>3</td>
   <td>=mongo_shell(A2,"sales.find()").fetch()</td>
   <td></td>
  </tr>
  <tr>
   <td>4</td>
   <td>=A3.groups(A1.pseg(~.SALES):Segment;count(1):   number)</td>
   <td>/Group   data and count employees by SALES intervals</td>
  </tr>
  <tr>
   <td>5</td>
   <td>>A2.close()</td>
   <td></td>
  </tr>
 </tbody>
</table>

 

SPL class-based grouping:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=mongo_open("mongodb://127.0.0.1:27017/raqdb")</td>
   <td></td>
  </tr>
  <tr>
   <td>2</td>
   <td>=mongo_shell(A1,"books.find()")</td>
   <td></td>
  </tr>
  <tr>
   <td>3</td>
   <td>=A2.groups(addr,book;count(book):Count)</td>
   <td>/ Grouping   & count</td>
  </tr>
  <tr>
   <td>4</td>
   <td>=A3.groups(addr;sum(Count):Total)</td>
   <td>/ Grouping   & sum</td>
  </tr>
  <tr>
   <td>5</td>
   <td>=A3.join(addr,A4:addr,Total)</td>
   <td>/ Join   operation</td>
  </tr>
  <tr>
   <td>6</td>
   <td>>A1.close()</td>
   <td></td>
  </tr>
 </tbody>
</table>

 

## Data writing

Export data as CSV in SPL:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=mongo_open("mongodb://localhost:27017/raqdb")</td>
   <td></td>
  </tr>
  <tr>
   <td>2</td>
   <td>=mongo_shell(A1,"carInfo.find(,{_id:0})")</td>
   <td></td>
  </tr>
  <tr>
   <td>3</td>
   <td>=A2.conj((t=~,cars.car.new(t.id:id,t.cars.name,   ~:car)))</td>
   <td>/Split   each car field value into multiple rows</td>
  </tr>
  <tr>
   <td>4</td>
   <td>=file("D:\\data.csv").export@tc(A3)</td>
   <td>/Export   as csv</td>
  </tr>
  <tr>
   <td>5</td>
   <td>>A1.close()</td>
   <td></td>
  </tr>
 </tbody>
</table>

 

SPL database update (from MongoDB to MySQL):

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=mongo_open("mongodb://localhost:27017/raqdb")</td>
   <td>/Connect   to MongDB</td>
  </tr>
  <tr>
   <td>2</td>
   <td>=mongo_shell(A1,"course.find(,{_id:0})").fetch()</td>
   <td></td>
  </tr>
  <tr>
   <td>3</td>
   <td>=connect("myDB1")</td>
   <td>/Connect   to mysql</td>
  </tr>
  <tr>
   <td>4</td>
   <td>=A3.query@x("select   * from course2").keys(Sno, Cno)</td>
   <td></td>
  </tr>
  <tr>
   <td>5</td>
   <td>>A3.update(A2:A4,course2,Sno,Cno,   Grade; Sno,Cno)</td>
   <td>/Update   data into mysql</td>
  </tr>
  <tr>
   <td>6</td>
   <td>>A1.close()</td>
   <td></td>
  </tr>
 </tbody>
</table>

 

SPL database update (from MySQL to MongoDB):

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=connect("mysql")</td>
   <td>/Connect   to mysql</td>
  </tr>
  <tr>
   <td>2</td>
   <td>=A1.query@x("select   * from course2")</td>
   <td>/Get   data of course2 table</td>
  </tr>
  <tr>
   <td>3</td>
   <td>=mongo_open("mongodb://localhost:27017/raqdb")</td>
   <td>/Connect   to MongDB</td>
  </tr>
  <tr>
   <td>4</td>
   <td>=mongo_insert(A3,   "course",A2)</td>
   <td>/Insert   records of MySQL table course2 into the MongoDB collection</td>
  </tr>
  <tr>
   <td>5</td>
   <td>>A3.close()</td>
   <td></td>
  </tr>
 </tbody>
</table>

 

## Mixed computations

SPL enables convenient mixed computation between MongoDB and another data source:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=mongo_open("mongodb://localhost:27017/test")</td>
   <td>/Connect to MongDB</td>
  </tr>
  <tr>
   <td>2</td>
   <td>=mongo_shell(A1,"emp.find({'$and':[{'Birthday':{'$gte':'"+string(begin)+"'}},{'Birthday':{'$lte':'"+string(end)+"'}}]},{_id:0})").fetch()</td>
   <td>/Get records within a specified time   interval</td>
  </tr>
  <tr>
   <td>3</td>
   <td>=A1.close()</td>
   <td>/ Close MongoDB connection</td>
  </tr>
  <tr>
   <td>4</td>
   <td>=myDB1.query("select * from   cities")</td>
   <td>/ Get data of cities table in mysql</td>
  </tr>
  <tr>
   <td>5</td>
   <td>=A2.switch(CityID,A4:CityID)</td>
   <td>/ Foreign-key-based join</td>
  </tr>
  <tr>
   <td>6</td>
   <td>=A5.new(EID,Dept,CityID.CityName:CityName,Name,Gender)</td>
   <td>/ Create result set</td>
  </tr>
  <tr>
   <td>7</td>
   <td>return A6</td>
   <td>/ Return the result set</td>
  </tr>
 </tbody>
</table>

 

## SQL support

Besides the native syntax, SPL offers support of SQL92 standard. You can use SQL to query MongoDB. To achieve the above join operation, for instance:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=mongo_open("mongodb://127.0.0.1:27017/test")</td>
  </tr>
  <tr>
   <td>2</td>
   <td>=mongo_shell(A1,"c1.find()").fetch()</td>
  </tr>
  <tr>
   <td>3</td>
   <td>=mongo_shell@x(A1,"c2.find()").fetch()</td>
  </tr>
  <tr>
   <td>4</td>
   <td>$select   s.* from {A2} as s left join {A3} as r on s.user1=r.user1 and s.user2=r.user2   where r.income>0.3</td>
  </tr>
 </tbody>
</table>

## Integration into application

SPL provides standard JDBC/ODBC drivers through which SPL can be conveniently integrated into an application or invoked by it. To invoke SPL code through JDBC, for instance:

```
…
Class.forName("com.esproc.jdbc.InternalDriver");
Connection conn = DriverManager.getConnection("jdbc:esproc:local://");
PrepareStatement st=con.prepareStatement("call splScript(?)"); // splScript is the name of SPL script file
st.setObject(1,"California");
st.execute();
ResultSet rs = st.getResultSet();
…
```


With all those functionalities, you’ll sure to be impressed by MongoDB’s strikingly boosted computing ability. Try your hand now.

<a href="http://c.raqsoft.com/article/1595817756260">Download SPL</a>

<a href="https://github.com/SPLWare/esProc">SPL source code</a>


