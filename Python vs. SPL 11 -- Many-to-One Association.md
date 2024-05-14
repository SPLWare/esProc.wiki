In [Python vs. SPL 10 -- One-to-N Association](https://c.scudata.com/article/1646185669535), we introduce one-to-one and one-to-N association. And this article will compare the computational abilities of Python and SPL in many-to-one association.

 

## Foreign key association

When some fields of table A are associated with the primary key of table B, the associative fields of table A can be many, and the associative field of table B is distinct. Such scenario is a many-to-one association, also known as foreign key association, that is, table A is a fact table, and table B is a dimension table. The fields of table A associated with the primary key of table B are called the foreign keys of A to B, and table B is also called the foreign key table of A. For example:

 

There is a sale record table and a product information table. The calculation task is to aggregate the sale amount of each kind of product. 

 

Some of the data in sale record table, and product information table are as follows:

 

sale record table (fact table):

<table>
 <tbody>
  <tr class="firstRow">
   <td>recordid</td>
   <td>product</td>
   <td>sale_city</td>
   <td>amount</td>
   <td>…</td>
  </tr>
  <tr>
   <td>sr100001</td>
   <td>p1003</td>
   <td>c104</td>
   <td>380</td>
   <td>…</td>
  </tr>
  <tr>
   <td>sr100002</td>
   <td>p1005</td>
   <td>c103</td>
   <td>400</td>
   <td>…</td>
  </tr>
  <tr>
   <td>sr100003</td>
   <td>p1003</td>
   <td>c104</td>
   <td>626</td>
   <td>…</td>
  </tr>
  <tr>
   <td>…</td>
   <td>…</td>
   <td>…</td>
   <td>…</td>
   <td>…</td>
  </tr>
 </tbody>
</table>
 

Product information table (dimension table):

<table>
 <tbody>
  <tr class="firstRow">
   <td>productid</td>
   <td>pclass</td>
   <td>…</td>
  </tr>
  <tr>
   <td>p1001</td>
   <td>A</td>
   <td>…</td>
  </tr>
  <tr>
   <td>p1002</td>
   <td>A</td>
   <td>…</td>
  </tr>
  <tr>
   <td>p1003</td>
   <td>B</td>
   <td>…</td>
  </tr>
  <tr>
   <td>…</td>
   <td>…</td>
   <td>…</td>
  </tr>
 </tbody>
</table>
 

### Python

<table>
 <tbody>
  <tr class="firstRow">
   <td>import pandas as pd<br>
sr_file1="D:\data\SaleRecord.csv"<br>
pt_file1="D:\data\Product.csv"<br>
record1=pd.read_csv(sr_file1)<br>
product1=pd.read_csv(pt_file1)<br>
r_pt=pd.merge(record1,product1,left_on="product",right_on="productid")<br>
pclass_sale=r_pt.groupby('pclass',as_index=False).amount.sum()<br>
print(pclass_sale)</td>
   <td> <br>
 <br>
 <br>
Fact table<br>
 <br>
Dimension table<br>
Associate fact table with the foreign keys of dimension table<br>
 </td>
  </tr>
 </tbody>
</table>
 

The merge function in Python associates two tables; sale record table “record1” is the fact table, and product information table “product1” is the dimension table. Many records in “record1” correspond to one record in “product1”, and the names of associative fields in two tables are different, so left_on and right_on mark the associative field of two tables respectively so that the two tables are associated as a wide table, then group and aggregate the records to get the final result.

 

### SPL

<table>
 <tbody>
  <tr class="firstRow">
   <td><br></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>D:\data\SaleRecord.csv</td>
   <td><br></td>
  </tr>
  <tr>
   <td>2</td>
   <td>D:\data\Product.csv</td>
   <td><br></td>
  </tr>
  <tr>
   <td>3</td>
   <td>=file(A1).import@tc()</td>
   <td><br></td>
  </tr>
  <tr>
   <td>4</td>
   <td>=file(A2).import@tc()</td>
   <td><br></td>
  </tr>
  <tr>
   <td>5</td>
   <td>=A3.switch(product,A4:productid)</td>
   <td>/convert foreign keys to records of dimension table</td>
  </tr>
  <tr>
   <td>6</td>
   <td>=A5.groups(product.pclass;sum(amount):amount)</td>
   <td><br></td>
  </tr>
 </tbody>
</table>
 

The switch function in SPL converts the foreign keys to corresponding records of the dimension table, and since they are records now, they can certainly reference to fields which can be used to perform grouping and aggregation operations during grouping.

 

## One fact table &amp; multiple dimension tables

One fact can be associated with multiple dimension tables, for example:

 

We continue to use the sale record table (fact table) and product information table (dimension table 1), and a new city information table (dimension table 2) is added. The calculation task is to count the sale amount of each kind of product in each province.

 

City information table (dimension table 2):

<table>
 <tbody>
  <tr class="firstRow">
   <td>cityid</td>
   <td>name</td>
   <td>province</td>
   <td>…</td>
  </tr>
  <tr>
   <td>c101</td>
   <td>Beijing</td>
   <td>Beijing</td>
   <td>…</td>
  </tr>
  <tr>
   <td>c102</td>
   <td>Tianjin</td>
   <td>Tianjin</td>
   <td>…</td>
  </tr>
  <tr>
   <td>c103</td>
   <td>Harbin</td>
   <td>Heilongjiang</td>
   <td>…</td>
  </tr>
  <tr>
   <td>…</td>
   <td>…</td>
   <td>…</td>
   <td>…</td>
  </tr>
 </tbody>
</table>
 

### Python

<table>
 <tbody>
  <tr class="firstRow">
   <td>#continue to use sr_file1 and pt_file1<br>
 <br>
ct_file1="D:\data\City.csv"<br>
ct1=pd.read_csv(ct_file1)<br>
r_ct=pd.merge(record1,ct1,left_on="sale_city",right_on="cityid")<br>
r_ct_pdt=pd.merge(r_ct,product1,left_on="product",right_on="productid")<br>
ct_pdt_sale=r_ct_pdt.groupby(['province','pclass'],as_index=False).amount.sum()<br>
print(ct_pdt_sale)</td>
   <td> <br>
 <br>
 <br>
Associate fact table with dimension table 2<br>
Associate fact table with dimension table 1<br>
Group and aggregate</td>
  </tr>
 </tbody>
</table>
 

When associating multiple dimension tables, Python usually associates one table first and then the other table. After executing the merge function twice, a big wide table is generated which is used to perform the grouping and aggregate operations.

 

### SPL

<table>
 <tbody>
  <tr class="firstRow">
   <td><br></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>…</td>
   <td>/A3 is sale record table, and A4 is product information table</td>
   <td><br></td>
  </tr>
  <tr>
   <td>8</td>
   <td>D:\data\City.csv</td>
   <td><br></td>
  </tr>
  <tr>
   <td>9</td>
   <td>=file(A8).import@tc()</td>
   <td><br></td>
  </tr>
  <tr>
   <td>10</td>
   <td>=A3.switch(product,A4:productid;sale_city,A9:cityid)</td>
   <td>/set primary key</td>
  </tr>
  <tr>
   <td>11</td>
   <td>=A10.groups(sale_city.province,product.pclass;sum(amount):amount)</td>
   <td>/group and aggregate</td>
  </tr>
 </tbody>
</table>
 

The switch function in SPL can create many foreign key associations simultaneously such as the ID number of product “product” and the “productid” in product information table, and ID number of city “sale_city” and “cityid” in city information table. More associations can be created if needed, and the fields of records can be used to perform grouping and aggregate operations after being associated. Different from Python, SPL can parse multiple associative relations at a time, which makes the association explicit and more efficient.

 

## Reuse dimension table

One fact table may use the same dimension table multiple times, for example:

 

Based on sale record table and city information table, select the sale record whose sale city and producing city are the same one.

 

sale record table 2 (fact table):

<table>
 <tbody>
  <tr class="firstRow">
   <td>recordid</td>
   <td>product</td>
   <td>product_city</td>
   <td>sale_city</td>
   <td>amount</td>
   <td>…</td>
  </tr>
  <tr>
   <td>sr100001</td>
   <td>p1006</td>
   <td>c105</td>
   <td>c103</td>
   <td>603</td>
   <td>…</td>
  </tr>
  <tr>
   <td>sr100002</td>
   <td>p1005</td>
   <td>c105</td>
   <td>c102</td>
   <td>1230</td>
   <td>…</td>
  </tr>
  <tr>
   <td>sr100003</td>
   <td>p1003</td>
   <td>c102</td>
   <td>c102</td>
   <td>885</td>
   <td>…</td>
  </tr>
  <tr>
   <td>…</td>
   <td>…</td>
   <td>…</td>
   <td>…</td>
   <td>…</td>
   <td>…</td>
  </tr>
 </tbody>
</table>

City information table 2 (dimension table):

<table>
 <tbody>
  <tr class="firstRow">
   <td>cityid</td>
   <td>name</td>
   <td>province</td>
   <td>…</td>
  </tr>
  <tr>
   <td>c101</td>
   <td>Beijing</td>
   <td>Beijing</td>
   <td>…</td>
  </tr>
  <tr>
   <td>c102</td>
   <td>Tianjin</td>
   <td>Tianjin</td>
   <td>…</td>
  </tr>
  <tr>
   <td>c103</td>
   <td>Harbin</td>
   <td>Heilongjiang</td>
   <td>…</td>
  </tr>
  <tr>
   <td>…</td>
   <td>…</td>
   <td>…</td>
   <td>…</td>
  </tr>
 </tbody>
</table>
 

### Python

<table>
 <tbody>
  <tr class="firstRow">
   <td>sr_file2="D:\data\SaleRecord2.csv"<br>
ct_file2="D:\data\City2.csv"<br>
record2=pd.read_csv(sr_file2)<br>
ct2=pd.read_csv(ct_file2)<br>
r_ct2=pd.merge(record2,ct2,left_on="sale_city",right_on="cityid")<br>
r_ct_ct=pd.merge(r_ct2,ct2,left_on="product_city",right_on="cityid",suffixes=('_s',   '_p'))<br>
r_ct_p_ct= r_ct_ct[r_ct_ct['province_s']==r_ct_ct['province_p']].recordid<br>
print(r_ct_p_ct)</td>
   <td> <br>
    <br>
    <br>
    <br>
Associate fact table with dimension table for the first time<br>
Associate fact table with dimension table for the second time<br>
<br>
<br>
 </td>
  </tr>
 </tbody>
</table>
 

The sale records in the example include the ID numbers of sale city and producing city, both of which can be associated with the “cityid” of city information table. Python still uses the same method, executing the merge function twice, and merge function will generate the same field names in the second time, but Python can handle such a problem successfully by adding a different suffix.

 

### SPL

<table>
 <tbody>
  <tr class="firstRow">
   <td><br></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>…</td>
   <td>…</td>
   <td><br></td>
  </tr>
  <tr>
   <td>13</td>
   <td>D:\data\SaleRecord2.csv</td>
   <td><br></td>
  </tr>
  <tr>
   <td>14</td>
   <td>D:\data\City2.csv</td>
   <td><br></td>
  </tr>
  <tr>
   <td>15</td>
   <td>=file(A13).import@tc()</td>
   <td><br></td>
  </tr>
  <tr>
   <td>16</td>
   <td>=file(A14).import@tc()</td>
   <td><br></td>
  </tr>
  <tr>
   <td>17</td>
   <td>=A15.switch(sale_city,A16:cityid;product_city,A16:cityid)</td>
   <td>/associate fact table with dimension table</td>
  </tr>
  <tr>
   <td>18</td>
   <td>=A17.select(sale_city.province==product_city.province).(recordid)</td>
   <td><br></td>
  </tr>
 </tbody>
</table>
 

SPL uses the switch function to associate the same dimension table, but with different foreign keys (sale_city and product_city), and then uses the associated record fields to select the target result.

 

## Multi-layer dimension table

Foreign key association may involve more than one layer of dimension table. In other words, there are scenarios of multiple layers of the dimension table. For example:

 

Based on the sale record table, product information table, and city information table, select the sale record whose sale city and producing city are in the same province.

 

Sale record table (fact table):

<table>
 <tbody>
  <tr class="firstRow">
   <td>recordid</td>
   <td>product</td>
   <td>sale_city</td>
   <td>amount</td>
   <td>…</td>
  </tr>
  <tr>
   <td>sr100001</td>
   <td>p1003</td>
   <td>c104</td>
   <td>380</td>
   <td>…</td>
  </tr>
  <tr>
   <td>sr100002</td>
   <td>p1005</td>
   <td>c103</td>
   <td>400</td>
   <td>…</td>
  </tr>
  <tr>
   <td>sr100003</td>
   <td>p1003</td>
   <td>c104</td>
   <td>626</td>
   <td>…</td>
  </tr>
  <tr>
   <td>…</td>
   <td>…</td>
   <td>…</td>
   <td>…</td>
   <td>…</td>
  </tr>
 </tbody>
</table>
 

City information table (dimension table 1):

<table>
 <tbody>
  <tr class="firstRow">
   <td>cityid</td>
   <td>name</td>
   <td>province</td>
   <td>…</td>
  </tr>
  <tr>
   <td>c101</td>
   <td>Beijing</td>
   <td>Beijing</td>
   <td>…</td>
  </tr>
  <tr>
   <td>c102</td>
   <td>Tianjin</td>
   <td>Tianjin</td>
   <td>…</td>
  </tr>
  <tr>
   <td>c103</td>
   <td>Harbin</td>
   <td>Heilongjiang</td>
   <td>…</td>
  </tr>
  <tr>
   <td>…</td>
   <td>…</td>
   <td>…</td>
   <td>…</td>
  </tr>
 </tbody>
</table>
 

Product information table (dimension table 2):

<table>
 <tbody>
  <tr class="firstRow">
   <td>productid</td>
   <td>product_city</td>
   <td>…</td>
  </tr>
  <tr>
   <td>p1001</td>
   <td>c104</td>
   <td>…</td>
  </tr>
  <tr>
   <td>p1002</td>
   <td>c103</td>
   <td>…</td>
  </tr>
  <tr>
   <td>p1003</td>
   <td>c102</td>
   <td>…</td>
  </tr>
  <tr>
   <td>…</td>
   <td>…</td>
   <td>…</td>
  </tr>
 </tbody>
</table>
 

### Python

<table>
 <tbody>
  <tr class="firstRow">
   <td>sr_file3="D:\data\SaleRecord3.csv"<br>
ct_file3="D:\data\City3.csv"<br>
pt_file3="D:\data\Product3.csv"<br>
record3=pd.read_csv(sr_file3)<br>
product3=pd.read_csv(pt_file3)<br>
ct3=pd.read_csv(ct_file3)<br>
pdt_ct=pd.merge(product3,ct3,left_on="product_city",right_on="cityid")<br>
r_pdt_ct=pd.merge(record3,pdt_ct,left_on="product",right_on="productid")<br>
r_pdt_ct_ct=pd.merge(r_pdt_ct,ct3,left_on="sale_city",right_on="cityid",suffixes=('_s',   '_p'))<br>
r_ct_p_ct2=r_pdt_ct_ct[r_pdt_ct_ct['province_s']==r_pdt_ct_ct['province_p']].recordid<br>
print(r_ct_p_ct2)</td>
   <td> <br>
    <br>
    <br>
    <br>
    <br>
    <br>
Associate producing city with city<br>
Associate sale record with product<br>
Associate sale city with city<br>
<br>
 </td>
  </tr>
 </tbody>
</table>
 

The city information is the dimension table of both product and sale record; product information is also the dimension table of sale record, which constitutes multiple layers of dimension tables together, and there is dimension table that is associated multiple times. Python uses the merge function three times for three associations.

 

### SPL

<table>
 <tbody>
  <tr class="firstRow">
   <td><br></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>…</td>
   <td>…</td>
   <td><br></td>
  </tr>
  <tr>
   <td>20</td>
   <td>D:\data\SaleRecord3.csv</td>
   <td><br></td>
  </tr>
  <tr>
   <td>21</td>
   <td>D:\data\City3.csv</td>
   <td><br></td>
  </tr>
  <tr>
   <td>22</td>
   <td>D:\data\Product3.csv</td>
   <td><br></td>
  </tr>
  <tr>
   <td>23</td>
   <td>=file(A20).import@tc()</td>
   <td><br></td>
  </tr>
  <tr>
   <td>24</td>
   <td>=file(A21).import@tc()</td>
   <td><br></td>
  </tr>
  <tr>
   <td>25</td>
   <td>=file(A22).import@tc()</td>
   <td><br></td>
  </tr>
  <tr>
   <td>26</td>
   <td>=A25.switch(product_city,A24:cityid)</td>
   <td>/associate producing city with city</td>
  </tr>
  <tr>
   <td>27</td>
   <td>=A23.switch(sale_city,A24:cityid;product,A26:productid)</td>
   <td>/associate sale record with city and product</td>
  </tr>
  <tr>
   <td>28</td>
   <td>=A27.select(sale_city.province==product.product_city.province).(recordid)</td>
   <td><br></td>
  </tr>
 </tbody>
</table>
 

Once an association is created, SPL can use it all the time, even when the association is created again. For example, we create associations on producing city and city in A26, and on sale record and product in A27; besides, the association between producing city and city still exists. Therefore, we can have reference of product.product_city.province in A28, which is quite convenient for multiple table association.

 

## Self-association

Sometimes we may also encounter a scenario where a table is both a fact table and a dimension table, i.e., the table associates with itself. For example:

 

There is an employee information table, and the calculation task is to list names of all employees and their superiors.

 

Some of the employee information table are as follows:

<table>
 <tbody>
  <tr class="firstRow">
   <td>empid</td>
   <td>name</td>
   <td>superior</td>
   <td>…</td>
  </tr>
  <tr>
   <td>7902</td>
   <td>FORD</td>
   <td>7566</td>
   <td>…</td>
  </tr>
  <tr>
   <td>7788</td>
   <td>SCOTT</td>
   <td>7566</td>
   <td>…</td>
  </tr>
  <tr>
   <td>7900</td>
   <td>JAMES</td>
   <td>7698</td>
   <td>…</td>
  </tr>
  <tr>
   <td>…</td>
   <td>…</td>
   <td>…</td>
   <td>…</td>
  </tr>
 </tbody>
</table>
 

### Python

<table>
 <tbody>
  <tr class="firstRow">
   <td>emp_file="D:\data\Employee_.csv"<br>
emp=pd.read_csv(emp_file)<br>
emp_s=pd.merge(emp,emp,left_on="superior",right_on="empid",suffixes=('',  '_m'),how="left")<br>
emp_s_name=emp_s[['name','name_m']]<br>
print(emp_s_name)</td>
   <td> <br>
    <br>
Self associate<br>
<br>
<br>
 </td>
  </tr>
 </tbody>
</table>
 

The operation of Python is still two-table association essentially.

 

### SPL

<table>
 <tbody>
  <tr class="firstRow">
   <td><br></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>…</td>
   <td>…</td>
   <td><br></td>
  </tr>
  <tr>
   <td>30</td>
   <td>D:\data\Employee_.csv</td>
   <td><br></td>
  </tr>
  <tr>
   <td>31</td>
   <td>=file(A30).import@tc()</td>
   <td><br></td>
  </tr>
  <tr>
   <td>32</td>
   <td>=A31.switch(superior,A31:empid)</td>
   <td>/self associate</td>
  </tr>
  <tr>
   <td>33</td>
   <td>=A32.new(name,superior.name:s_name)</td>
   <td><br></td>
  </tr>
 </tbody>
</table>
 

SPL also follows the same operation logic, using switch function to associate “superior” and “empid”.

 

## Circle association

When associative relation is complex, circle association may occur. For example:

 

There is an employee information table and a department information table, and the calculation task is to select Beijing employees of Beijing manager.

 

Employee information tale:

<table>
 <tbody>
  <tr class="firstRow">
   <td>empid</td>
   <td>name</td>
   <td>dept</td>
   <td>province</td>
   <td>…</td>
  </tr>
  <tr>
   <td>1</td>
   <td>Rebecca</td>
   <td>6</td>
   <td>Beijing</td>
   <td>…</td>
  </tr>
  <tr>
   <td>2</td>
   <td>Ashley</td>
   <td>2</td>
   <td>Tianjin</td>
   <td>…</td>
  </tr>
  <tr>
   <td>3</td>
   <td>Rachel</td>
   <td>7</td>
   <td>Heilongjiang</td>
   <td>…</td>
  </tr>
  <tr>
   <td>…</td>
   <td>…</td>
   <td>…</td>
   <td>…</td>
   <td>…</td>
  </tr>
 </tbody>
</table>
 

Department information table:

<table>
 <tbody>
  <tr class="firstRow">
   <td>deptid</td>
   <td>name</td>
   <td>manager</td>
   <td>…</td>
  </tr>
  <tr>
   <td>1</td>
   <td>Administration</td>
   <td>20</td>
   <td>…</td>
  </tr>
  <tr>
   <td>2</td>
   <td>Finance</td>
   <td>2</td>
   <td>…</td>
  </tr>
  <tr>
   <td>3</td>
   <td>HR</td>
   <td>162</td>
   <td>…</td>
  </tr>
  <tr>
   <td>…</td>
   <td>…</td>
   <td>…</td>
   <td>…</td>
  </tr>
 </tbody>
</table>
 

### Python

<table>
 <tbody>
  <tr class="firstRow">
   <td>emp_file2="D:\data\Employee_2.csv"<br>
dept_file2="D:\data\Department2.csv"<br>
emp2=pd.read_csv(emp_file2)<br>
dept2=pd.read_csv(dept_file2)<br>
d_emp=pd.merge(dept2,emp2,left_on="manager",right_on="empid")<br>
emp_d_emp=pd.merge(emp2,d_emp,left_on="dept",right_on="deptid",suffixes=('',  '_m'))<br>
beijing_emp_m=emp_d_emp[(emp_d_emp['province']=="Beijing") &amp; (emp_d_emp['province_m']=="Beijing")].name<br>
print(beijing_emp_m)</td>
   <td> <br>
    <br>
    <br>
    <br>
Associate department table with employee table<br>
Associate employee table with department table<br>
<br>
Select<br>
 </td>
  </tr>
 </tbody>
</table>
 

The above two associations are relatively independent from each other in Python. These two associations constitute a circle association to generate a wide table, and then the target result is selected.

 

### SPL

<table>
 <tbody>
  <tr class="firstRow">
   <td><br></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>…</td>
   <td>…</td>
   <td><br></td>
  </tr>
  <tr>
   <td>35</td>
   <td>D:\data\Employee_2.csv</td>
   <td><br></td>
  </tr>
  <tr>
   <td>36</td>
   <td>D:\data\Department2.csv</td>
   <td><br></td>
  </tr>
  <tr>
   <td>37</td>
   <td>=file(A35).import@tc()</td>
   <td><br></td>
  </tr>
  <tr>
   <td>38</td>
   <td>=file(A36).import@tc()</td>
   <td><br></td>
  </tr>
  <tr>
   <td>39</td>
   <td>=A38.switch(manager,A37:empid)</td>
   <td>/associate department table with employee table</td>
  </tr>
  <tr>
   <td>40</td>
   <td>=A37.switch(dept,A38:deptid)</td>
   <td>/associate employee table with department table</td>
  </tr>
  <tr>
   <td>41</td>
   <td>=A40.select(province=="Beijing"&amp;&amp;dept.manager.province=="Beijing").(name)</td>
   <td>/select</td>
  </tr>
 </tbody>
</table>
 

SPL handles such association in three steps: first, it creates association on department and employee; second, it creates association on employee and department; third, it directly selects the target result using the created associations. The association operations in the previous examples are all done with the switch function which possesses a feature: the original field values will be replaced with the associated records once the association is done, and the original record values will not exist any longer. If we want to keep the original record values, the join function can be used to perform the association. For example, A40 in the example can be written as:

A40=A37.join(dept,A38:deptid,~:dpt). At this time, “dept” is the associated records which can be referenced to perform the subsequent operations. And the switch function in the previous examples can all be used in this way.

 

## Mixed association

During data analysis, we may encounter mixed associations where homo-dimension, primary-sub, and foreign key associations occur at the same time, and it is when the associative relations are very complex and need to be clearly sorted out. For example:

 

Based on the order table, order detail table, product information table, employee information table, travel information table, client information table, and city information table, the task is to calculate the sale amount of Heilongjiang products sold in each province by post-90s salesman who travel for more than 10 days.

 

The associative relations are shown below:

<img alt=".." src="http://img.raqsoft.com.cn/docx/1646635129608100.png">

 

### Python 

<table>
 <tbody>
  <tr class="firstRow">
   <td>emp4 = pd.read_csv("D:\data\Employee4.csv")<br>
trv4 = pd.read_csv("D:\data\Travel4.csv")<br>
emp_inf = pd.merge(emp4,trv4,on=["empid","name"])<br>
years = pd.to_datetime(emp_inf.birthday).dt.year<br>
emp_inf_c = emp_inf[(years&gt;=1990) &amp; (years&lt;2000)&amp;(emp_inf.time&gt;=10)]<br>
clt4 = pd.read_csv("D:\data\Client4.csv")<br>
city4 = pd.read_csv("D:\data\City4.csv")<br>
sale_location = pd.merge(clt4,city4,left_on='city',right_on='cityid')<br>
pdt4 =   pd.read_csv("D:\data\Product4.csv")<br>
pdt_location = pd.merge(pdt4,city4,left_on='city',right_on='cityid')<br>
detail4 = pd.read_csv("D:\data\Detail4.csv")<br>
order4 = pd.read_csv("D:\data\Order4.csv")<br>
detail_pdt = pd.merge(detail4,pdt_location,on='productid',how="left")<br>
order_sale_location = pd.merge(order4,sale_location,on='clientid',how="left")<br>
order_sale_location_emp = pd.merge(order_sale_location,emp_inf_c,left_on='saleid',right_on='empid',how="left",suffixes=('_c', '_e'))<br>
order_inf = order_sale_location_emp[order_sale_location_emp.empid.notnull()]<br>
order_detail = pd.merge(order_inf,detail_pdt,on='orderid',how="left",suffixes=('_s', '_p'))<br>
order_detail_Hljp = order_detail[order_detail.province_p=="Heilongjiang"]<br>
res = order_detail_Hljp.groupby(['empid','name_e','province_s'],as_index=False).price.sum()<br>
print(res)</td>
   <td> <br>

Employee table and travel table<br>

Select the post-90s employees<br>

<br>
Client table and city table<br>

Product table and city table<br>

<br>
Order detail and producing city<br>
Order and sale city<br>
<br>
Order and employee<br>
<br>

Order and order detail<br>
Select<br>
<br>
Group and aggregate</td>
  </tr>
 </tbody>
</table>
 

There are many tables in this example with complex associative relations which are homo-dimension association (one-to-one), primary-sub association (one-to-many), and foreign key association (many-to-one), respectively. If there exists an association of many-to-many, it is most likely wrong, and the association needs to be rechecked, otherwise, many-to-many association probably leads to memory explosion. As for such complex associations, the best method provided in Python is to use the merge function to associate every two tables and parse each association step by step, which may be a bit troublesome but less prone to errors.

 

### SPL

<table>
 <tbody>
  <tr class="firstRow">
   <td><br></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>…</td>
   <td>…</td>
   <td><br></td>
  </tr>
  <tr>
   <td>43</td>
   <td>=file("D:/data/Employee4.csv").import@tc()</td>
   <td><br></td>
  </tr>
  <tr>
   <td>44</td>
   <td>=file("D:/data/Travel4.csv").import@tc()</td>
   <td><br></td>
  </tr>
  <tr>
   <td>45</td>
   <td>=A44.join(empid,A43:empid,birthday)</td>
   <td><br></td>
  </tr>
  <tr>
   <td>46</td>
   <td>=A45.select((y=year(birthday),y&gt;=1990&amp;&amp;y&lt;2000&amp;&amp;time&gt;=10))</td>
   <td><br></td>
  </tr>
  <tr>
   <td>47</td>
   <td>=file("D:/data/Client4.csv").import@tc()</td>
   <td><br></td>
  </tr>
  <tr>
   <td>48</td>
   <td>=file("D:/data/City4.csv").import@tc()</td>
   <td><br></td>
  </tr>
  <tr>
   <td>49</td>
   <td>=A47.join(city,A48:cityid,province)</td>
   <td><br></td>
  </tr>
  <tr>
   <td>50</td>
   <td>=file("D:/data/Product4.csv").import@tc()</td>
   <td><br></td>
  </tr>
  <tr>
   <td>51</td>
   <td>=A50.join(city,A48:cityid,province)</td>
   <td><br></td>
  </tr>
  <tr>
   <td>52</td>
   <td>=file("D:/data/Detail4.csv").import@tc()</td>
   <td><br></td>
  </tr>
  <tr>
   <td>53</td>
   <td>=file("D:/data/Order4.csv").import@tc()</td>
   <td><br></td>
  </tr>
  <tr>
   <td>54</td>
   <td>=A52.join(productid, A51:productid,province:product_province)</td>
   <td><br></td>
  </tr>
  <tr>
   <td>55</td>
   <td>=A54.group(orderid)</td>
   <td><br></td>
  </tr>
  <tr>
   <td>56</td>
   <td>=A53.switch(orderid, A55:orderid;saleid, A46:empid;clientid, A49:clientid)</td>
   <td><br></td>
  </tr>
  <tr>
   <td>57</td>
   <td>=A56.select(saleid).new(saleid.empid:empid,saleid.name:sale_name,clientid.province:sale_location,orderid.select(product_province=="Heilongjiang").sum(price):price)</td>
   <td><br></td>
  </tr>
  <tr>
   <td>58</td>
   <td>=A57.groups(empid,sale_name,sale_location;sum(price):price).select(price)</td>
   <td><br></td>
  </tr>
 </tbody>
</table>
 

SPL is quite capable to handle such complex associations, in which the homo-dimension, primary-sub, and foreign key associations are all very clear. SPL can also associate two associations simultaneously, which is very fast and less error-prone.

 

## Summary

When performing foreign key association, Python still copies data, and only parses one association at a time. In addition, every association is independent, so the association created previously can not be reused later, instead, it has to be re-associated, which results in low efficiency in association.

 

On the contrary, SPL can reuse the associations that created previously, making the operation much more effective.

  