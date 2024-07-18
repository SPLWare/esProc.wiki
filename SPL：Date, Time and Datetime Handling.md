SPL offers a wealth of functions for date, time and datetime handling, including calculating the current time/date, extracting a component from a date/time/datetime, combining components to generate a date/time/datetime, format conversion, precision tuning, getting a related date, calculating the time interval, calculating the relative date, equivalence comparison, workday-related calculations, evenly spaced time series handling, etc. These functions can be divided into two categories – basic handling and computations. 

 

## 1.   Basic handling

### 1.1   Calculating the current time/date

<table>
 <tbody>
  <tr>
   <td>Task
</td>
   <td>Code
</td>
   <td>Return value
</td>
  </tr>
  <tr>
   <td>Return the current time, accurate to millisecond
</td>
   <td>now()
</td>
   <td>
</td>
  </tr>
  <tr>
   <td>Return the current date
</td>
   <td>now@d()
</td>
   <td>
</td>
  </tr>
  <tr>
   <td>Return the current time
</td>
   <td>now@t()
</td>
   <td>
</td>
  </tr>
  <tr>
   <td>Return the current time, accurate to minute
</td>
   <td>now@m()
</td>
   <td>
</td>
  </tr>
  <tr>
   <td>Return the current time, accurate to second
</td>
   <td>now@s()
</td>
   <td>
</td>
  </tr>
 </tbody>
</table>
 

### 1.2   Extracting component

Extract the year, month, date, hour, minute, second and week from date, time or datetime objects or strings.

In the following table, *dt* is a datetime object, such as datetime("2018-08-15 16:07:58:327","yyyy-MM-dd HH:mm:ss:SSS").

<table>
 <tbody>
  <tr>
   <td>Task
</td>
   <td>Code 
</td>
   <td>Return value
</td>
  </tr>
  <tr>
   <td>Get the year
</td>
   <td>year(dt)
</td>
   <td>2018
</td>
  </tr>
  <tr>
   <td>Get the month
</td>
   <td>month(dt)
</td>
   <td>8
</td>
  </tr>
  <tr>
   <td>Get the year and month
</td>
   <td>month@y(dt)
</td>
   <td>201808
</td>
  </tr>
  <tr>
   <td>Get the day
</td>
   <td>day(dt)
</td>
   <td>15
</td>
  </tr>
  <tr>
   <td>Get the day of the week for the current date
</td>
   <td>day@w(dt)
</td>
   <td>4(Sunday is 1, Monday is 2)
</td>
  </tr>
  <tr>
   <td>Get the hour
</td>
   <td>hour(dt)
</td>
   <td>16
</td>
  </tr>
  <tr>
   <td>Get the minute
</td>
   <td>minute(dt)
</td>
   <td>7
</td>
  </tr>
  <tr>
   <td>Get the second
</td>
   <td>second(dt)
</td>
   <td>58
</td>
  </tr>
  <tr>
   <td>Get the millisecond
</td>
   <td>millisecond(dt)
</td>
   <td>327
</td>
  </tr>
  <tr>
   <td>Get the date part in a datetime 
</td>
   <td>date(dt)
</td>
   <td>date("2018-08-15")
</td>
  </tr>
  <tr>
   <td>Get the time part in a datetime 
</td>
   <td>time(dt)
</td>
   <td>time("16:07:58")
</td>
  </tr>
  <tr>
   <td>Get the time part in a datetime ,   accurate to minute
</td>
   <td>time@m(dt)
</td>
   <td>time("16:07:00")
</td>
  </tr>
 </tbody>
</table>
 

### 1.3   Combining components

Generate a date, time or datetime object using a year value, a month value, an hour value, a minute value, a second value, a long integer, or a datetime string.

In the following table, *dt* is a datetime object, such as datetime("2018-08-15 16:07:58:327","yyyy-MM-dd HH:mm:ss:SSS").

<table>
 <tbody>
  <tr>
   <td>Task
</td>
   <td>Code
</td>
   <td>Return value
</td>
  </tr>
  <tr>
   <td>Generate a date using the year, month and day components
</td>
   <td>date(2018,8,15)
</td>
   <td>
</td>
  </tr>
  <tr>
   <td>Generate a time using the hour, minute and second components
</td>
   <td>time(16,7,58)
</td>
   <td>
</td>
  </tr>
  <tr>
   <td>Generate a datetime using the year,   month, day, hour, minute, second components
</td>
   <td>datetime(2018,8,15,16,7,58)
</td>
   <td>
</td>
  </tr>
  <tr>
   <td>Generate a datetime using the date and time components
</td>
   <td>datetime(date("2018-08-15"),   time("16:07:58"))
</td>
   <td>
</td>
  </tr>
 </tbody>
</table>
 

### 1.4   Conversion

In the following table, *d* is a date object, such as date("2018-08-15");

*t* is a time object, such as time("16:07:58:327","HH:mm:ss:SSS");

*dt *is datetime object, such as datetime("2018-08-15 16:07:58:327","yyyy-MM-dd HH:mm:ss:SSS").

<table>
 <tbody>
  <tr>
   <td>Task
</td>
   <td>Code
</td>
   <td>Return value
</td>
  </tr>
  <tr>
   <td>Adjust datetime precision, accurate to day
</td>
   <td>datetime(dt)
</td>
   <td>2018-08-15 00:00:00
</td>
  </tr>
  <tr>
   <td>Adjust datetime precision, accurate to minute
</td>
   <td>datetime@m(dt)
</td>
   <td>2018-08-15 16:07:00
</td>
  </tr>
  <tr>
   <td>Adjust datetime precision, accurate to second
</td>
   <td>datetime@s(dt)
</td>
   <td>2018-08-15 16:07:58
</td>
  </tr>
  <tr>
   <td>Convert a string to date of default   format
</td>
   <td>date("2018-08-15")
</td>
   <td>
</td>
  </tr>
  <tr>
   <td>Convert a string to date according to the specified format
</td>
   <td>date("08/15/2018","MM/dd/yyyy")
</td>
   <td>
</td>
  </tr>
  <tr>
   <td>Convert a string to date according to the specified format
</td>
   <td>date("201808","yyyyMM")
</td>
   <td>2018-08-01
</td>
  </tr>
  <tr>
   <td>Convert a string to time of default   format
</td>
   <td>time("16:07:58")
</td>
   <td>
</td>
  </tr>
  <tr>
   <td>Convert a string to time according to the specified format
</td>
   <td>time("4:07 PM","h:mm   a")
</td>
   <td>16:07:00
</td>
  </tr>
  <tr>
   <td>Convert a string to datetime according to the specified format
</td>
   <td>datetime("2018-08-15   16:07:58")
</td>
   <td>
</td>
  </tr>
  <tr>
   <td>Convert a string to datetime according to the specified format
</td>
   <td>datetime("08/15/2018 4:07 PM",   "MM/dd/yyyy h:mm a")
</td>
   <td>
</td>
  </tr>
  <tr>
   <td>Convert to default date format string
</td>
   <td>string(d)
</td>
   <td>2018-08-15
</td>
  </tr>
  <tr>
   <td>Convert to the specified date format string
</td>
   <td>string(dt,"MM/dd/yyyy")
</td>
   <td>08/15/2018
</td>
  </tr>
  <tr>
   <td>Convert to the specified date format string
</td>
   <td>string(dt,"yyyyMM")
</td>
   <td>201808
</td>
  </tr>
  <tr>
   <td>Convert to default time format string
</td>
   <td>string(t)
</td>
   <td>16:07:58
</td>
  </tr>
  <tr>
   <td>Convert to the specified time format string
</td>
   <td>string(dt,"h:mm a")
</td>
   <td>4:07 PM
</td>
  </tr>
  <tr>
   <td>Convert to default datetime format string
</td>
   <td>string(dt)
</td>
   <td>2018-08-15 16:07:58
</td>
  </tr>
  <tr>
   <td>Convert to the specified datetime format string
</td>
   <td>string(dt,"MM/dd/yyyy h:mm a")
</td>
   <td>08/15/2018 4:07 PM
</td>
  </tr>
  <tr>
   <td>Convert to a long integer to datetime
</td>
   <td>datetime(321656865654)
</td>
   <td>1980-03-12 05:07:45
</td>
  </tr>
  <tr>
   <td>Convert to a long integer (represented as the number of  milliseconds since January 1, 1970, 00:00:00 GMT)
</td>
   <td>long(dt) 
</td>
   <td>1534320478000
</td>
  </tr>
 </tbody>
</table>
 

## 2.  Computations

### 2.1  Calculating a related date

In the following table, *dt* is a date object, such as date("2020-04-16").

<table>
 <tbody>
  <tr>
   <td>Task
</td>
   <td>Code
</td>
   <td>Return value
</td>
  </tr>
  <tr>
   <td>Get the first day (Sunday) of the week given in the specified date 
</td>
   <td>pdate@w(dt)
</td>
   <td>2020-04-12
</td>
  </tr>
  <tr>
   <td>Get the first day of the month given in the specified date 
</td>
   <td>pdate@m(dt)
</td>
   <td>2020-04-01
</td>
  </tr>
  <tr>
   <td>Get the first day of the quarter given in the specified date
</td>
   <td>pdate@q(dt)
</td>
   <td>2020-04-01
</td>
  </tr>
  <tr>
   <td>Get the first day of the year given in the specified date
</td>
   <td>pdate@y(dt)
</td>
   <td>2020-01-01
</td>
  </tr>
  <tr>
   <td>Get the last day (Saturday) of the week given in the specified date
</td>
   <td>pdate@we(dt)
</td>
   <td>2020-04-18
</td>
  </tr>
  <tr>
   <td>Get the last day of the month given in the specified date
</td>
   <td>pdate@me(dt)
</td>
   <td>2020-04-30
</td>
  </tr>
  <tr>
   <td>Get the last day of the quarter given in the specified date
</td>
   <td>pdate@qe(dt)
</td>
   <td>2020-06-30
</td>
  </tr>
  <tr>
   <td>Get the last day of the year given in the specified date
</td>
   <td>pdate@ye(dt)
</td>
   <td>2020-12-31
</td>
  </tr>
  <tr>
   <td>Count the days of the month given in the specified date
</td>
   <td>days(dt)
</td>
   <td>30
</td>
  </tr>
  <tr>
   <td>Count the days of the quarter given in the specified date
</td>
   <td>days@q(dt)
</td>
   <td>91
</td>
  </tr>
  <tr>
   <td>Count the days of the year given in the specified date
</td>
   <td>days@y(dt)
</td>
   <td>366
</td>
  </tr>
 </tbody>
</table>
 

### 2.2   Calculating the time interval

Calculate the time interval between two time points.

In the following table, *dt1* and *dt2* are datetime("2008-08-08 20:00:00") and datetime("2018-05-28 10:27:15") respectively.

<table>
 <tbody>
  <tr>
   <td>Task
</td>
   <td>Code
</td>
   <td>Return value
</td>
  </tr>
  <tr>
   <td>Get the number of full years between the given datetime and the current datetime
</td>
   <td>age(dt1)
</td>
   <td>13
</td>
  </tr>
  <tr>
   <td>Get the number of full years between two given datetimes
</td>
   <td>age(dt1,dt2)
</td>
   <td>9
</td>
  </tr>
  <tr>
   <td>Get the number of years between the years that two given datetimes belong to
</td>
   <td>age@y(dt1,dt2)
</td>
   <td>10
</td>
  </tr>
  <tr>
   <td>Get the number of years between the months that two given datetimes belong to
</td>
   <td>age@m(dt1,dt2)
</td>
   <td>9
</td>
  </tr>
  <tr>
   <td>Get the difference between two given datetimes in terms of years
</td>
   <td>interval@y(dt1,dt2)
</td>
   <td>10
</td>
  </tr>
  <tr>
   <td>Get the difference between two given datetimes in terms of quarters
</td>
   <td>interval@q(dt1,dt2)
</td>
   <td>40
</td>
  </tr>
  <tr>
   <td>Get the difference between two given datetimes in terms of months
</td>
   <td>interval@m(dt1,dt2)
</td>
   <td>117
</td>
  </tr>
  <tr>
   <td>Get the difference between two given datetimes in terms of seconds
</td>
   <td>interval@s(dt1,dt2)
</td>
   <td>309277635
</td>
  </tr>
  <tr>
   <td>Get the difference between two given datetimes in terms of milliseconds
</td>
   <td>interval@ms(dt1,dt2)
</td>
   <td>309277635000
</td>
  </tr>
  <tr>
   <td>Get the number of Sundays between two given datetimes
</td>
   <td>interval@7(dt1,dt2)
</td>
   <td>512
</td>
  </tr>
  <tr>
   <td>Get the number of Mondays between two given datetimes
</td>
   <td>interval@1(dt1,dt2)
</td>
   <td>512
</td>
  </tr>
  <tr>
   <td>Get the difference between two given datetimes in terms of days and return an integer
</td>
   <td>interval(dt1,dt2)
</td>
   <td>3580
</td>
  </tr>
  <tr>
   <td>Get the difference between two given datetimes in terms of days and return an integer
</td>
   <td>dt2-dt1
</td>
   <td>3580
</td>
  </tr>
  <tr>
   <td>Get the difference between two given datetimes in terms of days and return a real number
</td>
   <td>interval@r(dt1,dt2)
</td>
   <td>3579.6022569444444
</td>
  </tr>
 </tbody>
</table>
 

### 2.3   Calculating a relative datetime

elapse(dt,k)

The function calculates a new datetime when a specified number of days, years, quarters, months, seconds or milliseconds *k* is added to or subtracted from a given datetime *dt*. The new date is in the future when* k* is a positive number and in the past when it is a negative number. If the original datetime is in the last day a month, the function, by default, will adjust the result datetime to the last day of the current month.

In the following table, *dt* is datetime("2017-02-28 10:27:15"), which is in the last day of February.

<table>
 <tbody>
  <tr>
   <td>Task
</td>
   <td>Code
</td>
   <td>Return value
</td>
  </tr>
  <tr>
   <td>Get the datetime three days after the given datetime
</td>
   <td>dt+3
</td>
   <td>2017-03-03 10:27:15
</td>
  </tr>
  <tr>
   <td>Get the datetime three days after the given datetime
</td>
   <td>elapse(A2,3)
</td>
   <td>2017-03-03 10:27:15
</td>
  </tr>
  <tr>
   <td>Get the datetime three years after the given datetime (adjust the result to the last day of the current month)
</td>
   <td>elapse@y(A2,3)
</td>
   <td>2020-02-29 10:27:15
</td>
  </tr>
  <tr>
   <td>Get the datetime three years after the given datetime (do not adjust the result to the last day of the current month)
</td>
   <td>elapse@ye(A2,3)
</td>
   <td>2020-02-28 10:27:15
</td>
  </tr>
  <tr>
   <td>Get the datetime three quarters after the given datetime (adjust the result to the last day of the current month)
</td>
   <td>elapse@q(A2,3)
</td>
   <td>2017-11-30 10:27:15
</td>
  </tr>
  <tr>
   <td>Get the datetime three quarters after the given datetime (do not adjust the result to the last day of the current month)
</td>
   <td>elapse@qe(A2,3)
</td>
   <td>2017-11-28 10:27:15
</td>
  </tr>
  <tr>
   <td>Get the datetime four months before the given datetime (adjust the result to the last day of the current month)
</td>
   <td>elapse@m(A2,-4)
</td>
   <td>2016-10-31 10:27:15
</td>
  </tr>
  <tr>
   <td>Get the datetime four months before the given datetime (do not adjust the result to the last day of the current month)
</td>
   <td>elapse@me(A2,-4)
</td>
   <td>2016-10-28 10:27:15
</td>
  </tr>
  <tr>
   <td>Get the datetime 100 seconds after the given datetime
</td>
   <td>elapse@s(A2,100)
</td>
   <td>2017-02-28 10:28:55
</td>
  </tr>
  <tr>
   <td>Get the datetime 368 milliseconds after the given datetime
</td>
   <td>elapse@ms(A2,368)
</td>
   <td>2017-02-28 10:27:15:368
</td>
  </tr>
 </tbody>
</table>
 

### 2.4   Equivalence comparison

<table>
 <tbody>
  <tr>
   <td>Task
</td>
   <td>Code
</td>
   <td>Return value
</td>
  </tr>
  <tr>
   <td>Compare whether two dates are equal
</td>
   <td>deq("1988-12-08","1988-12-07")
</td>
   <td>false
</td>
  </tr>
  <tr>
   <td>Compare whether the years in the two given dates are equal
</td>
   <td>deq@y(date("1988-11-08"),date("1988-09-12"))
</td>
   <td>true
</td>
  </tr>
  <tr>
   <td>Compare whether the months in the two given dates are equal
</td>
   <td>deq@m(date("1988-11-08"),date("1988-09-12"))
</td>
   <td>false
</td>
  </tr>
  <tr>
   <td>Compare whether the quarters in the two given dates are equal
</td>
   <td>deq@q(date("1988-12-08"),date("1988-10-12"))
</td>
   <td>true
</td>
  </tr>
  <tr>
   <td>Compare whether the ten-day periods in the two given dates are equal
</td>
   <td>deq@t(date("1988-10-08"),date("1988-10-12"))
</td>
   <td>false
</td>
  </tr>
  <tr>
   <td>Compare whether the weeks in the two given dates are equal
</td>
   <td>deq@w(date("1988-10-05"),date("1988-10-08"))
</td>
   <td>true
</td>
  </tr>
 </tbody>
</table>
 

### 2.5   Workday-related calculations

workday(dt,k,h)  Calculates the workday *k* days after the given date *dt*.

workdays(dt1,dt2,h)  Returns a sequence of workdays between date *dt1* and date *dt2*.

h is a sequence of holidays or non-holidays, whose member (members) is (are) treated as a holiday (holidays) if they are not weekends, and as a non-holiday (non-holidays) if they are weekends.

<table>
 <tbody>
  <tr>
   <td>Task
</td>
   <td>Code
</td>
   <td>Return value
</td>
  </tr>
  <tr>
   <td rowspan="2">Get the workday two workdays of the given date
</td>
   <td>workday(date("2020-04-29"),2,[date("2020-05-01")])
</td>
   <td>2020-05-04
</td>
  </tr>
  <tr>
   <td>2020-05-01is Friday, which is a public holiday
</td>
   <td>
</td>
  </tr>
  <tr>
   <td rowspan="2">Get the workday two workdays of the given date
</td>
   <td>workday(date("2020-09-25"),2,[date("2020-09-27")])
</td>
   <td>2020-09-28
</td>
  </tr>
  <tr>
   <td>2020-09-27 is a Sunday, which is a   workday in lieu
</td>
   <td>
</td>
  </tr>
  <tr>
   <td>Get a sequence of workdays between two   given dates
</td>
   <td>=workdays(date("2020-09-24"),date("2020-09-29"),[date("2020-09-27")])
</td>
   <td>[2020-09-24,2020-09-25,2020-09-27,2020-09-28,2020-09-29]
</td>
  </tr>
 </tbody>
</table>
 

### 2.6   Evenly-spaced time series

periods(s,e,i)

*s* and *e* are time variables; *i* is an integer. The function returns a sequence of dates/times that are a certain time period (*i*) apart between two given time points *s* (inclusive) and *e* (inclusive). The default unit of *i* is day, and its default value is 1. We can use @x option in the function to exclude the endpoints.

<table>
 <tbody>
  <tr>
   <td>Task
</td>
   <td>Code
</td>
   <td>Return value
</td>
  </tr>
  <tr>
   <td>Get a sequence of dates that are three days apart between two given time points
</td>
   <td>periods("2018-09-25","2018-10-06",3)
</td>
   <td>[2018-09-25,2018-09-28,<br>  2018-10-01,2018-10-04,<br>  2018-10-06]
</td>
  </tr>
  <tr>
   <td>Get a sequence of dates that are three years apart between two given time points<br>(Adjust to full years apart)
</td>
   <td>periods@y("2010-09-25","2018-10-06",3)
</td>
   <td>[2010-09-25,2013-01-01,<br>  2016-01-01,2018-10-06]
</td>
  </tr>
  <tr>
   <td>Get a sequence of dates that are three years apart between two given time points <br>(Do not adjust to full years apart)
</td>
   <td>periods@yo("2010-09-25","2018-10-06",3)
</td>
   <td>[2010-09-25,2013-09-25,<br>  2016-09-25,2018-10-06]
</td>
  </tr>
  <tr>
   <td>Get a sequence of dates that are three quarters apart between two given time points<br>(Adjust to full quarters apart)
</td>
   <td>periods@q("2010-09-25","2012-05-06",3)
</td>
   <td>[2010-09-25,2011-04-01,<br>  2012-01-01,2012-05-06]
</td>
  </tr>
  <tr>
   <td>Get a sequence of dates that are three quarters apart between two given time points<br>(Do not adjust to full quarters apart)
</td>
   <td>periods@qo("2010-09-25","2012-05-06",3)
</td>
   <td>[2010-09-25,2011-06-25,<br>  2012-03-25,2012-05-06]
</td>
  </tr>
  <tr>
   <td>Get a sequence of dates that are three months apart between two given time points<br>(Adjust to full months apart)
</td>
   <td>periods@m("2010-09-25","2011-04-06",3)
</td>
   <td>[2010-09-25,2010-12-01,<br>  2011-03-01,2011-04-06]
</td>
  </tr>
  <tr>
   <td>Get a sequence of dates that are three months apart between two given time points<br>(Do not adjust to full months apart)
</td>
   <td>periods@mo("2010-09-25","2011-04-06",3)
</td>
   <td>[2010-09-25,2010-12-25,<br>  2011-03-25,2011-04-06]
</td>
  </tr>
  <tr>
   <td>Get a sequence of dates that are two ten-day periods apart between two given time points
</td>
   <td>periods@t("2010-09-25","2010-11-06",2)
</td>
   <td>[2010-09-25,2010-10-11,<br>  2010-11-01,2010-11-06]
</td>
  </tr>
  <tr>
   <td>Get a sequence of times that are three seconds apart between two given time points
</td>
   <td>periods@s("08:25:30","08:25:39",3)
</td>
   <td>[08:25:30,08:25:33,<br>  08:25:36,08:25:39]
</td>
  </tr>
 </tbody>
</table>
 

range(s,e,k:n)

Both *s* and *e* are time variables. The function divides the time interval between *s* and *e* evenly into *n* segments, and returns the time range of the *k^th^* segment. The result’s degree of precision is determined by the data type of *s* and *e*. Accurate to day when they are date type, and to second when they are datetime type.

<table>
 <tbody>
  <tr>
   <td>Task
</td>
   <td>Code
</td>
   <td>Return value
</td>
  </tr>
  <tr>
   <td>Get the segment points after the interval between two given dates are trisected
</td>
   <td>range(date("2018-08-09"),date("2020-02-20"),3)
</td>
   <td>[2018-08-09,2019-02-12,<br>  2019-08-18,2020-02-20]
</td>
  </tr>
  <tr>
   <td>Get the range of the 2^nd^   segment after the interval between two given dates are trisected
</td>
   <td>range(date("2018-08-09"),date("2020-02-20"),2:3)
</td>
   <td>[2019-02-12,2019-08-18]
</td>
  </tr>
  <tr>
   <td>Get the range of the 2^nd^ segment after the interval between two given datetimes are trisected
</td>
   <td>range(datetime("2018-01-01     10:20:30"),<br>datetime("2020-01-01     10:00:00"),2:3)
</td>
   <td>[2018-09-01 18:13:40,<br>  2019-05-03 02:06:50]
</td>
  </tr>
 </tbody>
</table>
 

 Find more date/time/datetime operations in <a href="https://doc.scudata.com/esproc/func/date.html" rel="nofollow" target="_blank">date()</a>, <a href="https://doc.scudata.com/esproc/func/time.html" rel="nofollow" target="_blank">time()</a>, and <a href="https://doc.scudata.com/esproc/func/datetime.html" rel="nofollow" target="_blank">datetime()</a> functions in SPL <a href="https://doc.scudata.com/esproc/func/" rel="nofollow" target="_blank">Function Reference</a>.
