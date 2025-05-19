The following is the historical sales contract record Contract.txt of a certain enterprise:

<img src="http://img.raqsoft.com.cn/docx/1740102892405100.png">

Customers who had sales last year but not this year are called "lost customers" for this year. The number of "lost customers" divided by the total number of customers last year is the "customer churn rate" for this year. Please find the "lost customers" for 2024 and calculate the "customer churn rate".

First, select all contracts for 2023 and 2024 and list the annual customer list. Subtracting the 2024 list from the 2023 list results in customer churn. The customer churn rate can be obtained by dividing the number of lost customers by the total number of customers in 2023.

|  | A |
| --- | --- |
| 1 | =T("Contract.txt") |
| 2 | =A1.select(year(SellDate)==2023).id(Client) |
| 3 | =A1.select(year(SellDate)==2024).id(Client) |
| 4 | =A2\A3 |
| 5 | =A4.len()/A2.len() |

<a href="https://try.esproc.com/splx?5aH" target="_blank">https://try.esproc.com/splx?5aH</a>

A1 reads historical sales contract data.

A2 and A3 respectively list the customers for 2023 and 2024. The id function is used to remove duplicates, and the results are as follows:

<img src="http://img.raqsoft.com.cn/docx/1740102892459100.png"> <img src="http://img.raqsoft.com.cn/docx/1740102892541100.png">

A4 calculates the difference set of the two sets to obtain the list of lost customers:

<img src="http://img.raqsoft.com.cn/docx/1740102891978100.png">

A5 calculates the customer churn rate, and the result is as follows:

<img src="http://img.raqsoft.com.cn/docx/1740102892356100.png">