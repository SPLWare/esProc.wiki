![image](https://www.scudata.com/images/reporting/0.png)

<div style=" background: #3276e1; color: #fff; padding:20px; text-align:center; font-size:24px; font-weight:bold; ">
    <h2 style=" border-bottom:0;">esProc Reporting Solution</h2>
</div>

<div style="text-align: center;">
    <h3> Technical Architecture</h3>
</div>

<div style="text-align: center;">
    <img src="https://www.scudata.com/images/reporting/1.png" width="70%" />
</div>

---

<div style="text-align: center;">
    <h3>Seamless integration with reporting tools/Java applications</h3>
</div>


<table style=" border:0; width:100%">
    <tr>
        <td>
            <img src="https://www.scudata.com/images/reporting/2.png" width="400px" />
        </td> 
        <td>
        <h5>esProcPure Java </h5>
        <ul>
            <li> ✓ Lightweight</li>
            <li> ✓ Embedded, no independent server</li>
            <li> ✓ JVM，JDK1.8 or above</li>
            <li> ✓ VM/Container/Android</li>
        </td> 
    </tr>
</table> 

<div style=" background: #3276e1; color: #fff; padding:20px; text-align:center; font-size:24px; font-weight:bold; ">
    <h2 style=" border-bottom:0;">Development Efficiency Improvement</h2>
</div>
 
<div style="text-align: center;">
    <h3>Easy to develop and debug grid programming</h3>
</div>

<div style="text-align: center;">
    <img src="https://www.scudata.com/images/reporting/3.png" width="70%" />
</div>

<div style="text-align: center;">
    <h3>Simplify complex SQL of report</h3>
</div>


> **Report objective: To query the status of major customers and orders that account for half of the total sales revenue**

#### SQL
```sql
SELECT CUSTOMER, AMOUNT, SUM_AMOUNT
  FROM (SELECT CUSTOMER, AMOUNT,
    SUM(AMOUNT) OVER(ORDER BY AMOUNT DESC) SUM_AMOUNT
      FROM (SELECT CUSTOMER, SUM(AMOUNT) AMOUNT
           FROM ORDERS GROUP BY CUSTOMER))
           WHERE 2 * SUM_AMOUNT < (SELECT SUM(AMOUNT) TOTAL FROM ORDERS)
```
#### SPL

| | A | B |
| --- | --- | --- |
| 1 | =db.query("select customer,amount from orders order by amount desc") ||
| 2 | =A1.sum(amount)/2	 | =0 |
| 3 | =A1.pselect((B1+=amount)>=A2)	| return A1.to(A3) |

### More complex SQL

> **Report objective: To track the retention of new users for the next day on a daily basis**

#### SQL
```sql
WITH first_login AS ( 
    SELECT userid, MIN(TRUNC(ts)) AS first_login_date  FROM login_data GROUP BY userid),
next_day_login AS (
    SELECT DISTINCT(fl.userid), fl.first_login_date, TRUNC(ld.ts) AS next_day_login_date
    FROM first_login fl LEFT JOIN login_data ld ON fl.userid = ld.userid WHERE TRUNC(ld.ts) = fl.first_login_date + 1),
day_new_users AS (
    SELECT first_login_date,COUNT(*) AS new_user_num FROM first_login GROUP BY first_login_date),
next_new_users AS (
    SELECT next_day_login_date, COUNT(*) AS next_user_num FROM next_day_login GROUP BY next_day_login_date),
all_date AS (
    SELECT DISTINCT(TRUNC(ts)) AS login_date FROM login_data)
SELECT all_date.login_date+1 AS dt,dn. new_user_num,nn. next_user_num,
      (CASE  WHEN nn. next_day_login_date IS NULL THEN 0  ELSE nn.next_user_num END)/dn.new_user_num AS ret_rate
FROM all_date JOIN day_new_users dn ON all_date.login_date=dn.first_login_date
    LEFT JOIN next_new_users nn ON dn.first_login_date+1=nn. next_day_login_date
ORDER BY all_date.login_date;
```

#### SPL

| | A |
| --- | --- |
| 1 | =file("login_data.csv").import@tc() |
| 2 | =A1.group(userid;fst=date(ts):fst\_login,~.(date(ts)).pos(fst+1)>0:w\_sec_login) |
| 3 | =A2.groups(fst_login+1:dt;count(w_sec_login)/count(1):ret_rate) |


### Enrich report formats

<div align="center">
    <img src="https://www.scudata.com/images/reporting/6.png"  width="400px">
</div>

![image](https://www.scudata.com/images/reporting/6.png =400x){:.center-image}

![image](https://www.scudata.com/images/reporting/6-1.png)

:::info
Creating complex reports is simpler than BIRT/JasperReport
:::

## Multi Data Source Computing

### Multi data source report

| |   |
| --- | --- |
| ![image](https://www.scudata.com/images/reporting/7.png)  | ✓ Access data sources directly through the native interface, without predefined mapping, while preserving their features<br> ✓ Lightweight, avoiding heavy logical data warehouses|

![image](https://www.scudata.com/images/reporting/7-2.png) 

### Application of multi source mixed computing - Real-time report

| |   |
| --- | --- |
| ✓ AHistorical cold data is calculated and read from the AP database<br> ✓ Transaction hot data is read from the TP database in real time<br> ✓ Mixed computing to implement real-time report of whole dat  | ![image](https://www.scudata.com/images/reporting/8.png) |


### Cross database migration

![image](https://www.scudata.com/images/reporting/9.png)

:::info
One SQL statement that works across all databases, allowing migration without altering the report.
:::

### Cross database migration – Conversion example

|  | |
| --- | --- |
| **SQL** | SELECT EID, NAME, BIRTHDAY, ==**ADDMONTHS(BIRTHDAY,10)**== DAY10 FROM EMP |
| | **⇩ esProc conversion ⇩** | 
| **ORACLE** | SELECT EID, NAME, BIRTHDAY, ==**BIRTHDAY+NUMTOYMINTERVAL(10,'MONTH')**== DAY10 FROM EMP| 
| **SQLSVR** | SELECT EID, NAME, BIRTHDAY, ==**DATEADD(MM,10,BIRTHDAY)**== DAY10 FROM EMP| 
| **DB2** | SELECT EID, NAME, BIRTHDAY, ==**BIRTHDAY+10 MONTHS**== DAY10 FROM EMP| 
| **MYSQL** | SELECT EID, NAME, BIRTHDAY, ==**BIRTHDAY+INTERVAL 10 MONTH**== DAY10 FROM EMP| 
| **POSTGRES** | SELECT EID, NAME, BIRTHDAY, ==**BIRTHDAY+interval '10 months'**== DAY10 FROM EMP| 
| **TERADATA** | SELECT EID, NAME, BIRTHDAY, ==**ADD_MONTHS(BIRTHDAY, 10)**== DAY10 FROM EMP| 

### The file data source

|  |  |
| --- | --- |
| ![image](https://www.scudata.com/images/reporting/11.png =400x) | $select * from **Orders.csv** where Client like '%bro%’ ;<br><br>$select o.OrderId,o.Client,e.Name e.Dept,e.EId from **Orders.txt** o<br>left join **Employee.txt** e on o.SellerId=e.Eid;<br><br>$select * from {file("**Orders.txt**").import@t(;":")}<br>where Amount>=100 and Client like 'bro' or OrderDate is null;<br><br>$select * from **Orders.xlsx**<br>where Amount>=100 and Client like 'bro' or OrderDate is null<br><br>$select * from {json(file("**data.json**").read())}<br>where Amount>=100 and Client like 'bro' or OrderDate is null<br><br>$select * from { httpfile("**http://127.0.0.1:6868/Orders.csv**").import@tc() }<br>where Amount>=100 and Client like 'bro' or OrderDate is null|



 