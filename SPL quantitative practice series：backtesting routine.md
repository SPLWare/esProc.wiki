 
One essential step in quantitative trading is backtesting. Any strategy needs to be validated with historical data before it can be used for paper trading or even real trading. This article will introduce how to conduct backtesting in SPL.

Without further ado, let’s get straight to the point.

Suppose we have the following trade data generated according to a certain strategy:

<img src="http://img.raqsoft.com.cn/docx/1712808393305100.png">

In this table, ‘ts_code’ refers to the stock code; ‘trade_date’ refers to the trade date; ‘shares’ refers to the number of shares traded, and ‘flag’ refers to the trade flag (1 denotes buy, -1 denotes sell). 

Now we need to conduct a backtest on the strategy based on the trade data and the following daily market data:

<img src="http://img.raqsoft.com.cn/docx/1712808393470100.png">

Because some stocks may involve cash dividend, stock dividend, etc., their prices and trading volume need to be adjusted accordingly (such operation is hereinafter referred to as ‘adjustment’). There are two types of adjustments: forward adjusting and backward adjusting. Since this is a backtest task, we use the backward adjusting method. As for the specific steps, it will not be introduced in detail here. If you are interested, refer to the article <a href="https://c.raqsoft.com.cn/article/1653374069913">Adjustment of Stock Price</a>.

Common backtest indicators:

1. Cumulative rate of return: the ratio of return on the last day to the invested capital.

2. Annualized rate of return: (cumulative rate of return + 1)^(252/number of trading days)-1, where ‘^’ is the power exponent symbol; 252 is an assumed fixed number of trading days in a year; number of trading days is the interval between the start and end time of the strategy.

3. Annual volatility: daily volatility *(square root of 252), where the daily volatility is the standard deviation of daily rate of return, which can be used to measure risk.

4. Sharpe ratio: the ratio of the annualized rate of return minus risk-free rate of return to the annual volatility, which is used to measure the risk-reward ratio of stock portfolio or fund.

5. Maximum drawdown: the ratio of the difference between the highest rate of return and the subsequent lowest rate of return to the highest rate of return plus 1.

6. Invested cash: all cash (including commission) required to complete these transactions.

7. Total assets: cash available after completing these transactions plus stock value.

8. Stock holding ratio: the ratio of the existing stock value to total assets.

9. Profit times, losses times: the profit times and the losses times in these transactions. As long as the income increases after a stock is sold, it is considered profit once. Conversely, if the income decreases, it is considered loss once.

SPL code:

<table>
 <tbody>
  <tr>
   <td></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>=trade_data</td>
   <td></td>
  </tr>
  <tr>
   <td>2</td>
   <td>=end_date</td>
   <td>/ End date</td>
  </tr>
  <tr>
   <td>3</td>
   <td>=daily_dir="daily/"</td>
   <td></td>
  </tr>
  <tr>
   <td>4</td>
   <td>=directory(daily_dir)</td>
   <td></td>
  </tr>
  <tr>
   <td>5</td>
   <td>=A1.trade_date</td>
   <td>/ Start date</td>
  </tr>
  <tr>
   <td>6</td>
   <td>=A1.id(ts_code)</td>
   <td>/ Stock code</td>
  </tr>
  <tr>
   <td>7</td>
   <td>=A4.align(A6.(filename@n(~)),filename@n(~))</td>
   <td></td>
  </tr>
  <tr>
   <td>8</td>
   <td>=A7.(file(daily_dir/~).import@tc().select(trade_date&gt;=A5&amp;&amp;trade_date&lt;=A2))</td>
   <td>/ Daily stock price</td>
  </tr>
  <tr>
   <td>9</td>
   <td>=A8.(~.derive(if(#&gt;1, close/ pre_close *factor[-1], close/pre_close):factor))</td>
   <td>/ Add the adjustment factor</td>
  </tr>
  <tr>
   <td>10</td>
   <td>=A9.((hfq_fst=~(1),~.derive(round(factor/hfq_fst.factor*hfq_fst.close,2): hfq_close)))</td>
   <td>/ Add the forward and backward adjusting close prices</td>
  </tr>
  <tr>
   <td>11</td>
   <td>=A1.group(ts_code)</td>
   <td></td>
  </tr>
  <tr>
   <td>12</td>
   <td>=A10.((idx=#,~.join(trade_date,A11(idx):trade_date,shares,flag)))</td>
   <td>/ Add the number of shares traded and the trade flag</td>
  </tr>
  <tr>
   <td>13</td>
   <td>=A12.((num=0,money=0,~.derive(shares*hfq_close:trade_amt,if(!shares&amp;&amp;#==1,0,if(shares,(num=num+shares*flag),num)):share_num,hfq_close*share_num:hold,round(if(flag==1,money=money-hold,if(flag==-1,money=money+hfq_close*shares,money)),2):cash,if(flag==1,max(trade_amt*(0.0003),5)+trade_amt*0.00001,if(flag==-1,max(trade_amt*(0.0003),5)+trade_amt*(0.00001+0.0005),0)):commission,round(hold+cash-commission,2):income)))</td>
   <td>/ Add the holding amount, cash amount, commission, and income</td>
  </tr>
  <tr>
   <td>14</td>
   <td>=A13.conj()</td>
   <td></td>
  </tr>
  <tr>
   <td>15</td>
   <td>=A14.group(trade_date;round(~.sum(hold),2):holds,round(~.sum(income),2):income,round(~.sum(commission-cash),2):needs,(f=~.(flag),if(f.pos(1)&gt;0,1,0)):buy,if(f.pos(-1)&gt;0,-1,0):sell)</td>
   <td>/ Count the holding amount, income and required cash by day</td>
  </tr>
  <tr>
   <td>16</td>
   <td>=round(A15.max(needs),2)</td>
   <td>/ Invested cash</td>
  </tr>
  <tr>
   <td>17</td>
   <td>=A15.(income/A16)</td>
   <td>/ Cumulative daily rate of return</td>
  </tr>
  <tr>
   <td>18</td>
   <td>=A17.m(-1)</td>
   <td></td>
  </tr>
  <tr>
   <td>19</td>
   <td>=round(A18*100,2)/"%"</td>
   <td>/ Cumulative rate of return</td>
  </tr>
  <tr>
   <td>20</td>
   <td>=power(A18+1,252/A15.len())-1</td>
   <td></td>
  </tr>
  <tr>
   <td>21</td>
   <td>=round(A20*100,2)/"%"</td>
   <td>/ Annualized rate of return</td>
  </tr>
  <tr>
   <td>22</td>
   <td>=pma=A17.pmax(),ma=A17(pma),mi=A17.to(pma,).min(),round((ma-mi)/(ma+1)*100,2)/"%"</td>
   <td>/ Maximum drawdown</td>
  </tr>
  <tr>
   <td>23</td>
   <td>=round(A15.m(-1).income+A16,2)</td>
   <td>/ Total assets</td>
  </tr>
  <tr>
   <td>24</td>
   <td>=lst=A15.m(-1),round(lst.holds/A23*100,2)/"%"</td>
   <td>/ Stock holding ratio</td>
  </tr>
  <tr>
   <td>25</td>
   <td>=A17.(if(#==1,0,~-~[-1]))</td>
   <td>/ Daily rate of return</td>
  </tr>
  <tr>
   <td>26</td>
   <td>=sqrt(var@s(A25))</td>
   <td>/ Daily volatility</td>
  </tr>
  <tr>
   <td>27</td>
   <td>=A26*sqrt(252)</td>
   <td></td>
  </tr>
  <tr>
   <td>28</td>
   <td>=round(A27*100,2)/"%"</td>
   <td>/ Annual volatility</td>
  </tr>
  <tr>
   <td>29</td>
   <td>=round((A20-0.03)/A27,2)</td>
   <td>/ Sharpe ratio</td>
  </tr>
  <tr>
   <td>30</td>
   <td>=A13.(~.group@i(flag[-1]==-1))</td>
   <td></td>
  </tr>
  <tr>
   <td>31</td>
   <td>=A30.(~.select(~.m(-1).flag==-1).align@a([true,false],~.m(-1).income&gt;~.~.income))</td>
   <td></td>
  </tr>
  <tr>
   <td>32</td>
   <td>=A31.sum(~(1).len())</td>
   <td>/ Profit times</td>
  </tr>
  <tr>
   <td>33</td>
   <td>=A31.sum(~(2).len())</td>
   <td>/ Losses times</td>
  </tr>
  <tr>
   <td>34</td>
   <td>=[A19,A21,A28,A29,A22,A16,A23,A24,A32,A33]</td>
   <td></td>
  </tr>
  <tr>
   <td>35</td>
   <td>Cumulative rate of return, annualized rate of return, annual volatility, sharpe ratio, maximum drawdown, invested cash, total assets, stock holding ratio, profit times, losses times</td>
   <td></td>
  </tr>
  <tr>
   <td>36</td>
   <td>=A35.new(~:indicatiors,A34(#):value)</td>
   <td></td>
  </tr>
 </tbody>
</table>

Explanation on key codes:

A1: The trade_data refers to the trade signal and the number of shares. Because this is backtest method, this data is used as a parameter for the ease of calling by other programs. The trade_data in this example is as follows:

<img src="http://img.raqsoft.com.cn/docx/1712808393305100.png">

A2: The end_date refers to the end date of transaction. The reason for taking it as a parameter is to facilitate the subsequent retrieval of daily market data.

A10: Add the adjustment factor and forward and backward adjusting close prices for each stock. See below for details:

<img src="http://img.raqsoft.com.cn/docx/1712808392272100.png">

A12: Associate the trading data with market data by trade date. The results are as follows:

<img src="http://img.raqsoft.com.cn/docx/1712808392432100.png">

When associating by a date when no transaction occurs, the number of shares and trading flag are null.

A13: Add the holding amount, cash amount, commission, and income.

In this code, holding amount = number of shares held * backward adjusting close price; number of shares held = existing number of shares + number of shares traded * trade flag.

Cash amount: for buy operation, cash amount = available cash - holding amount; for sell operation, cash amount = available cash + backward adjusting close price * number of shares sold.

Commission:

Commission for buy operation: max (buy amount * 0.03%, 5) + buy amount *0.001%.

Commission for sell operation: max (buy amount * 0.03%, 5) + buy amount *(0.001%+0.05%).

In these two formulas, 0.03% represents the max commission rate charged by the broker; 5 represents the min commission, that is, when the commission is less than 5, it will be charged at USD 5; 0.001% represents the transfer fee; and 0.05% represents the stamp duty (charged only when selling).

Income: holding amount + cash amount – commission.

Note: Since we assume the initial cash amount is 0, the cash amount and income may be negative. 

Part of the data is shown below:

<img src="http://img.raqsoft.com.cn/docx/1712808392593100.png">

A15: Summarize the holding amount, income, and required cash by day.

Calculate all holding stocks by day. The holding amount and income are both simple summation calculation. The required cash = commission - cash amount (calculating this way is because that the commission is positive, while the cash amount may be negative), and then sum. If there is a buy action on a day, the buy flag (buy) = 1, otherwise buy = 0; if there is a sell action on a day, the sell flag (sell) = -1, otherwise sell = 0. Calculation results:

<img src="http://img.raqsoft.com.cn/docx/1712808392705100.png">

A16: The max required cash in A15 is exactly the amount of capital that needs to be invested in these transaction processes.

In general, we also want to see a trend chart for rate of return since the transaction. Below we will introduce the data required for this chart.

In A15, the daily profit and buy/sell point have been calculated. We just need to divide the daily profit by the invested capital to obtain the daily rate of return, and convert the trade_date to date format.

SPL code:

A15.derive(round(income/A16,5):income_rate).run(trade_date=date(string(trade_date);"yyyyMMdd"))

Calculation results:

<img src="http://img.raqsoft.com.cn/docx/1712808392860100.png">

With these data, the trend chart for rate of return can be worked out. To be specific, take trade_date as x-axis and income_rate as y-axis; take the point where buy is 1 as buy point (denoted by a red round dot), and the point where sell is -1 as sell point (denoted by green square dot). 

Since the code for plotting the chart is a bit long (as there are too many chart attributes) and it is not the focus of the article, the code is not given here. If you want to learn the knowledge related to plot in SPL, refer to section 12.1-12.4 Graphic Designer in the book <a href="https://c.raqsoft.com.cn/article/1607914978450" rel="nofollow">SPL Programming</a>.

Trend chart for rate of return:

<img src="http://img.raqsoft.com.cn/docx/1712808393070100.png">

See the following table for the backtesting indicators:

<table>
 <tbody>
  <tr>
   <td>indicators</td>
   <td>value</td>
  </tr>
  <tr>
   <td>Cumulative rate of return</td>
   <td>-35.81%</td>
  </tr>
  <tr>
   <td>Annualized rate of return</td>
   <td>-10.47%</td>
  </tr>
  <tr>
   <td>Annual volatility</td>
   <td>18.19%</td>
  </tr>
  <tr>
   <td>Sharpe ratio</td>
   <td>-0.74</td>
  </tr>
  <tr>
   <td>Maximum drawdown</td>
   <td>46.88%</td>
  </tr>
  <tr>
   <td>Invested cash</td>
   <td>372725.4</td>
  </tr>
  <tr>
   <td>Total assets</td>
   <td>239237.4</td>
  </tr>
  <tr>
   <td>Stock holding ratio</td>
   <td>48.94%</td>
  </tr>
  <tr>
   <td>Profit times</td>
   <td>4</td>
  </tr>
  <tr>
   <td>Losses times</td>
   <td>10</td>
  </tr>
 </tbody>
</table>




