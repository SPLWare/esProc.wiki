ClickHouse has been popular in recent years as an analytic database. It is noted for the high speed and is often used as the benchmark by vendors of many other analytic databases whose selling points are high performance. Many users will consider turning to ClickHouse when they encounter database performance problems.

ClickHouse has an outstanding feature. Its column-oriented wide table runs fast, thanks to the excellent compression probably. However, it does not have any other merits. Users who hope to use it to solve database performance problems will likely feel disappointed.

We compare the TPC-H 100G performance of ClickHouse with that of Oracle in the same hardware environment. Below only lists the test results (Time unit: second). Find complete test report [HERE](https://blog.scudata.com/spl-computing-performance-test-series-tpch/).

  
| TPC-H No. | ClickHouse | Oracle |
| --- | --- | --- |
| 1 | 15.4 | 114.3 |
| 2 | 17.3 | 1.9 |
| 3 | Memory overflow | 165.8 |
| 4 | Memory overflow | 158.4 |
| 5 | Memory overflow | 174.5 |
| 6 | 4.8 | 126.7 |
| 7 | Memory overflow | 181.5 |
| 8 | Memory overflow | 209.7 |
| 9 | Memory overflow | 256.0 |
| 10 | 58.3 | 195.6 |
| 11 | 6.7 | 8.7 |
| 12 | 10.7 | 186.0 |
| 13 | 134.1 | 33.3 |
| 14 | 10.2 | 170.0 |
| 15 | 11.2 | 161.8 |
| 16 | 4.0 | 10.8 |
| 17 | 44.6 | 156.5 |
| 18 | Memory overflow | 416.8 |
| 19 | >600 | 144.1 |
| 20 | 31.2 | 171.0 |
| 21 | Syntactic error | 360.7 |
| 22 | 8.4 | 37.7 |
| Total | - | 3441.8 |

TPC-H database performance test is relatively basic and – generally speaking, not complicated. But not all tests are simple single table traversal, there are also JOINs and subqueries. In those cases, ClickHouse’s performance is very poor. There are quite a few computing tasks that can’t be finished at all; SQL statements of a few tasks are even considered too complicated to be executed. ClickHouse is not even as good as Oracle in handling them. Oracle is not a specialized analytic database and is much slower, but it can complete all tasks.

The specific reason is probably as mentioned above. ClickHouse only does a good job in data storage compression, which makes simple traversal very fast; but for slightly more complex computations, it has rather limited optimization capabilities and just cannot finish the execution.

So, users who want to use ClickHouse to solve performance problems should first examine the complexity of their computing tasks by comparing them with TPC-H.

Now we still use the TPC-H data to generate a table having a lot of columns and perform the multi-dimensional analysis ClickHouse is best at. Results are listed below (Time unit: second). Find complete test report [HERE](https://blog.scudata.com/spl-computing-performance-test-series-associate-tables-and-wide-table/).

  
| | Wide table | Two-table join | Seven-table join |
| --- | --- | --- | --- |
| 4C16G | 74.3 | 204.1 | Memory overflow |
| 8C32G | 33.2 | 89.3 | Memory overflow |

ClickHouse is good at handling scenarios involving wide table traversal and has the highest performance. Its performance, however, drops sharply once a join is involved. More complicated joins will cause memory overflow, which once again verifies the above cause analysis.

**It seems that ClickHouse is fast only when it handles the simple single table traversals that do not involve any associations. But such "fast speed" ClickHouse can achieve applies too narrow application scenarios.** Is it worthwhile to introduce a database specifically to do just such a simple job?

Unlike ClickHouse that has an exaggerated fame, esProc SPL mentioned in the above test report is the real performance champion.

esProc SPL is also open-source. It is developed in Java, but it can far outperform the C++ developed ClickHouse in many performance optimization scenarios.

Strictly speaking, esProc isn’t an analytic database. But it offers high-performance storage schemas (column-oriented storage, compression, etc.) and corresponding algorithm libraries, which enables it to completely replace the analytic database’s computing functionality.

Unlike ClickHouse’s other database competitors, esProc does not adopt the SQL syntax, but uses the more concise SPL (Structured Process Language) instead. The design can overcome SQL’s defects and help achieve high-performance algorithms SQL finds it difficult to or cannot implement. Find easy to understand illustrations [HERE](https://blog.scudata.com/how-the-performance-improvement-by-orders-of-magnitude-happened/).  If the database based on the SQL system is still used, the product will still have the SQL limits and cannot make the most use of the hardware resources to obtain the best performance possible, even if it can surpass ClickHouse in certain aspects.

Let’s compare the esProc performances in the above test report with those of ClickHouse:

  
| TPC-H No. | esProc SPL | ClickHouse | Oracle |
| --- | --- | --- | --- |
| 1 | 9.7 | 15.4 | 114.3 |
| 2 | 1.3 | 17.3 | 1.9 |
| 3 | 8.8 | Memory overflow | 165.8 |
| 4 | 4.9 | Memory overflow | 158.4 |
| 5 | 8.9 | Memory overflow | 174.5 |
| 6 | 4.5 | 4.8 | 126.7 |
| 7 | 10.5 | Memory overflow | 181.5 |
| 8 | 6.9 | Memory overflow | 209.7 |
| 9 | 16.8 | Memory overflow | 256.0 |
| 10 | 8.3 | 58.3 | 195.6 |
| 11 | 0.9 | 6.7 | 8.7 |
| 12 | 4.9 | 10.7 | 186.0 |
| 13 | 12.1 | 134.1 | 33.3 |
| 14 | 3.3 | 10.2 | 170.0 |
| 15 | 4.7 | 11.2 | 161.8 |
| 16 | 2.7 | 4.0 | 10.8 |
| 17 | 5.3 | 44.6 | 156.5 |
| 18 | 6.4 | Memory overflow | 416.8 |
| 19 | 5.8 | >600 | 144.1 |
| 20 | 5.2 | 31.2 | 171.0 |
| 21 | 11.9 | Syntactic error | 360.7 |
| 22 | 2.5 | 8.4 | 37.7 |
| Total | 146.3 | - | 3441.8 |

esProc SPL noticeably outstrips ClickHouse in performance as it executes all tasks very fast. It has comprehensive, overwhelming advantages over ClickHouse.

<table><thead><tr><th></th><th colspan="2">4C16G</th><th colspan="2">8C32G</th></tr><tr><th></th><th>esProc SPL</th><th>ClickHouse</th><th>esProc SPL</th><th>ClickHouse</th></tr></thead><tbody><tr><td>Wide table</td><td>114.2</td><td>74.3</td><td>57.7</td><td>33.2</td></tr><tr><td>Two-table join</td><td>21.5</td><td>204.1</td><td>11.5</td><td>89.3</td></tr><tr><td>Seven-table join</td><td>55.6</td><td>Memory overflow</td><td>30.6</td><td>Memory overflow</td></tr></tbody></table>
 
When data volume grows, ClickHouse is indeed better and faster than esProc SPL in handling traversal of a single wide table it is good at. Yet, as wide tables are used in most cases to avoid low-speed join operations (by increasing data volume and performing more complicated data preparations), they become unnecessary when esProc SPL’s unique join optimization strategy enables higher speed than ClickHouse wide tables. Wide tables do not have any merits any longer and become useless once they lose the performance advantages.

Though ClickHouse is faster in handling simple, non-association summarization on single tables, it isn’t orders of magnitude faster than esProc (after all, CPU and hard disk merely have this speed). In this case, even if task characteristics can be used to perform optimization, we will still find it difficult to work it out based on ClickHouse. Many optimization logics cannot be achieved in SQL and C++ programming is needed in the higher level to complete the goal. This is complicated and difficult. SPL, however, has much more powerful programming ability and can make good use of the task characteristics to write optimization code.

For example, contemporary multi-dimensional analyses almost always involve multi-index summarization. We can write multi-purpose traversal algorithm in SPL to compute multiple aggregate values during one traversal. Even if SPL is slightly slower than ClickHouse in handling the single-index computation, it can significantly surpass it when dealing with the multi-index summarization:

<table><thead><tr><th></th><th colspan="3">4C16G</th><th colspan="3">8C32G</th></tr><tr><th>Number of summarization indexes</th><th>1</th><th>2</th><th>3</th><th>1</th><th>2</th><th>3</th></tr></thead><tbody><tr><td>ClickHouse wide table</td><td>77.4</td><td>156.0</td><td>249.6</td><td>34.7</td><td>69.0</td><td>106.4</td></tr><tr><td>esProc SPL wide table</td><td>114.2</td><td>119.5</td><td>124.1</td><td>57.7</td><td>61.6</td><td>64.6</td></tr><tr><td>esProc SPL join</td><td></td><td></td><td>100.5</td><td></td><td></td><td>49.5</td></tr></tbody></table>
 

(Find the complete test report [HERE](https://blog.scudata.com/spl-computing-performance-test-series-multi-index-aggregating/))

For more complicated computations, such as funnel analysis, they are too complex to be tested using the ClickHouse. But esProc SPL can test them. Find related information [HERE](https://blog.scudata.com/spl-computing-performance-test-series-funnel-analysis/).

In a nutshell, **esProc SPL has complete and comprehensive performance advantages, but ClickHouse’s performance advantages only apply in a very narrow range of applications**.

Here is one real-world use case. A space-time collision problem involves about 25 billion rows of data. It seems that the SQL statement is not complicated:
 

```
WITH DT AS ( SELECT DISTINCT id, ROUND(tm/900)+1 as tn, loc FROM T WHERE tm<3*86400)
SELECT * FROM (
    SELECT B.id id, COUNT( DISINCT B.tn ) cnt
    FROM DT AS A JOIN DT AS B ON A.loc=B.loc AND A.tn=B.tn
    WHERE A.id=a AND B.id<>a
    GROUP BY id )
ORDER BY cnt DESC
LIMIT 20
```

Traditional databases run too slow and users turn to ClickHouse to solve the problem. ClickHouse runs over 30 minutes under a 5-node cluster environment and falls short of expectation. With the same amount of data, it takes SPL code one node and less than 6 minutes to complete the computation, which exceeds users’ expectations. Taking account of the gap between hardware resources, SPL is over 25 times faster than ClickHouse.

  
|  | A |
| --- | --- |
| 1 | =now() |
| 2 | >NL=100000,NT=3*96 |
| 3 | =file(\"T.ctx\").open() |
| 4 | =A3.cursor(tm,loc;id==a).fetch().align(NL\*NT,(loc-1)\*NT+tm\\900+1) |
| 5 | =A3.cursor@mv(;id!=a && A4((loc-1)*NT+tm\\900+1)) |
| 6 | =A5.group@s(id;icount@o(tm\\900):cnt).total(top(-20;cnt)) |
| 7 | =interval@ms(A1,now()) |

(Unlike the code produced by other programming languages, SPL code is written in a grid. Find related information [HERE](https://blog.scudata.com/a-programming-language-coding-in-a-grid/)).

The SQL DISTINCT computation involves HASH values and their comparison. It becomes computation-intensive when data volume is huge. The self-join and the further COUNT(DISTINCT) will also seriously slow down the performance. SPL can make the most use of ordered grouping and ordinal-number-based location that SQL does not have to effectively avoid the high complexity self-joins and DISTINCT operations. Though SPL does not have the advantage over ClickHouse in the aspect of storage efficiency and Java is a little slower than C++, it still boosts the performance by orders of magnitude.

Finally, get esProc SPL in [https://github.com/SPLWare/esProc](https://github.com/SPLWare/esProc).