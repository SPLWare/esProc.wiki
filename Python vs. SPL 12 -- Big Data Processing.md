In data analysis, we usually encounter the data that is too big to fit in memory and has to be processed on hard disk. In this article, we’ll compare the calculation abilities of Python and SPL for such order of magnitude of data. As for bigger order of magnitude like PBs, it requires the distributed system to analyze the data, which is out of the scope of this article.

 

## Aggregation

A simple aggregation only needs to traverse the data and calculate the aggregation column once according to the aggregation target. For example: sum - accumulate the read data when traversing the data; count - record the number of traversals when traversing the data; mean - record the numbers of both accumulation and traversals when traversing the data, and then divide the numbers. Here we illustrate the sum calculation.

 

Based on the following file, calculate the total amount of orders.

 

Some of the data are:

orderkey orderdate      state       quantity amount

1     2008-01-01  Wyoming      10   282.7

2     2008-01-01  Indiana   3     84.81

3     2008-01-01  Nebraska       82   2318.14

4     2008-01-01  West Virginia 9     254.43

 

<strong>Python</strong>

<table>
 <tbody>
  <tr>
   <td>order_file="D:\data\orders.txt"<br>total=0<br>with open(order_file,'r') as f:<br>    line=f.readline()<br>    while True:<br>        line = f.readline()<br>        if not line:<br>            break<br>        total += float(line.split("\t")[4])<br>print(total)</td>
   <td> <br> <br>Open the file<br>Title line<br> <br>Read line by line<br>End the operation when no content can be read<br> <br>Accumulate</td>
  </tr>
 </tbody>
</table>
 

Python can read the file line by line, find the order amount field of each line, and keep aggregating to get the sum result, which does not need any skill but just hard-coding. Python can also use Pandas to read the file in blocks in order to perform the sum operation, and the code is as follows:

 

<table>
 <tbody>
  <tr>
   <td>import pandas as pd<br>order_file="D:\data\orders.txt"<br>chunk_data = pd.read_csv(order_file,sep="\t",chunksize=100000)<br>total=0<br>for chunk in chunk_data:<br>      total+=chunk['amount'].sum()<br>print(total)</td>
   <td> <br> <br>Read the file in blocks, and there are 100,000 lines of data in each block<br>Accumulate the sale amount of each block</td>
  </tr>
 </tbody>
</table>
 

Pandas allows to read data in blocks, and it is very easy to aggregate each block, then loop through all blocks, and aggregate all blocks to get the final sum result. This method is slightly simpler in coding and more efficient in computing, however, it is still considered as hard-coded and troublesome to write.

 

<strong>SPL</strong>

<table>
 <tbody>
  <tr>
   <td><br></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>D:\data\orders.txt</td>
   <td><br></td>
  </tr>
  <tr>
   <td>2</td>
   <td>=file(A1).cursor@t()</td>
   <td>/create a cursor </td>
  </tr>
  <tr>
   <td>3</td>
   <td>=A2.total(sum(amount))</td>
   <td><br></td>
  </tr>
 </tbody>
</table>
 

SPL uses the cursor to calculate the big data, and provides abundant cursor calculating functions. And total function is one of them, which allows multiple aggregation operations simultaneously in order to use the cursor multiple times. For example, if we want to get the sum and maximum value at the same time, the code can be written as:

 

A2.total(sum(amount),max(quantity))

 

Such a concise piece of code is able to aggregate the total order amount and calculate the maximum number of orders, which is much simple and more efficient compared to Python.

 

## Filtering

The filtering operation is similar to aggregation: divide a big file into N segments, filter each segment separately, and finally union the result of each segment to get the target result.

 

Based on the data of the last example, filter out the sale information of New York State.

 

<h2><strong>Small result set</strong></h2>
<strong>Python</strong>

<table>
 <tbody>
  <tr>
   <td>import pandas as pd<br>order_file="D:\data\orders.txt"<br>chunk_data = pd.read_csv(order_file,sep="\t",chunksize=100000)<br>chunk_list = []<br>for chunk in chunk_data:<br>      chunk_list.append(chunk[chunk.state=="New York"])<br>res = pd.concat(chunk_list)<br>print(res)</td>
   <td> <br> <br> <br>Define an empty list to store the result<br>Segment and filter<br> <br>Union the result</td>
  </tr>
 </tbody>
</table>
 

Python uses Pandas to segment and filter the data, thus gets the target result, but it is still difficult to write. The filtering operation can also be done by reading the data line by line. This method does not need any skill and can be coded just according to the logic, so it will be omitted here.

 

<h2><strong>Big result set</strong></h2>
A big result set is one that does not fit in memory even after filtering.

<table>
 <tbody>
  <tr>
   <td>import pandas as pd<br>infile="D:\data\orders.txt"<br>ofile="D:\data\orders_filter.txt"<br>chunk_data = pd.read_csv(infile,sep="\t",chunksize=100000)<br>n=0<br>for chunk in chunk_data:<br>    need_data = chunk[chunk.state=='New York']<br>    if n == 0:<br>          need_data.to_csv(ofile,index=None)<br>         n+=1<br>    else:<br>          need_data.to_csv(ofile,index=None,mode='a',header=None)</td>
   <td> <br> <br> <br>Read the file in blocks<br> <br> <br>Filter<br> <br>Export the file<br> <br>Append the file<br> </td>
  </tr>
 </tbody>
</table>
 

The big result set can not be stored in memory, so we have to store the filtered result on hard disk for later calculations. Pandas reads the file in blocks, then filters each block and stores the result on hard disk.

 

<strong>SPL</strong>

<table>
 <tbody>
  <tr>
   <td><br></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>D:\data\orders.txt</td>
   <td><br></td>
  </tr>
  <tr>
   <td>2</td>
   <td>=file(A1).cursor@t()</td>
   <td><br></td>
  </tr>
  <tr>
   <td>3</td>
   <td>=A2.select(state=="New York")</td>
   <td><br></td>
  </tr>
  <tr>
   <td>4</td>
   <td>=A3.fetch()</td>
   <td>/fetch the small result set</td>
  </tr>
  <tr>
   <td>5</td>
   <td>=file(out_file).export@tc(A3)</td>
   <td>/export the big result set on hard disk</td>
  </tr>
 </tbody>
</table>
 

SPL uses the select function to filter the cursor, which is used differently from that calculated in memory. Instead of immediately executing the select action, it only records the to-be-executed select action, and actually executes it when performing “fetch” or exporting.

 

Please note that A4 is to store the small result set in memory; A5 is to store the big result set on hard disk, which can not be executed simultaneously.

 

## Sorting

Sorting big data is also a very common operation, which may consume a lot of resources. For example:

 

Sort the orders according to the order amount.

 

<strong>Python</strong>

<table>
 <tbody>
  <tr>
   <td>import pandas as pd<br>import os<br>import time<br>import shutil<br>import uuid<br>import traceback<br>def parse_type(s):<br>    if s.isdigit():<br>        return int(s)<br>    try:<br>        res = float(s)<br>        return res<br>    except:<br>        return s<br> <br>def pos_by(by, head, sep):<br>    by_num = 0<br>    for col in head.split(sep):<br>        if col.strip() == by:<br>            break<br>        else:<br>            by_num += 1<br>    return by_num<br> <br>def merge_sort(directory, ofile, by, ascending=True, sep=","):<br>    with open(ofile, 'w') as outfile:<br>        file_list = os.listdir(directory)<br>        file_chunk = [open(directory + "/" + file, 'r') for file in file_list]<br>        k_row = [file_chunk[i].readline()for i in range(len(file_chunk))]<br>        by = pos_by(by, k_row[0], sep)<br>        outfile.write(k_row[0])<br>    k_row = [file_chunk[i].readline()for i in range(len(file_chunk))]<br>    k_by = [parse_type(k_row[i].split(sep)[by].strip())  for i in range(len(file_chunk))]<br>    with open(ofile, 'a') as outfile:<br>        while True:<br>            for i in range(len(k_by)):<br>                if i &gt;= len(k_by):<br>                    break<br>                sorted_k_by = sorted(k_by) if ascending else sorted(k_by, reverse=True)<br>                if k_by[i] == sorted_k_by[0]:<br>                    outfile.write(k_row[i])<br>                    k_row[i] = file_chunk[i].readline()<br>                    if not k_row[i]:<br>                        file_chunk[i].close()<br>                        del (file_chunk[i])<br>                        del (k_row[i])<br>                        del (k_by[i])<br>                    else:<br>                        k_by[i] =   parse_type(k_row[i].split(sep)[by].strip())<br>            if len(k_by) == 0:<br>                break<br>def   external_sort(file_path, by, ofile, tmp_dir, ascending=True, chunksize=50000, sep=',', usecols=None,index_col=None):<br>    os.makedirs(tmp_dir, exist_ok=True)<br>    try:<br>        data_chunk = pd.read_csv(file_path, sep=sep, usecols=usecols, index_col=index_col, chunksize=chunksize)<br>        for chunk in data_chunk:<br>            chunk = chunk.sort_values(by, ascending=ascending)<br>            chunk.to_csv(tmp_dir + "/" + "chunk" + str(int(time.time()*10**7))+str(uuid.uuid4()) + ".csv", index=None, sep=sep)<br>        merge_sort(tmp_dir, ofile=ofile, by=by, ascending=ascending, sep=sep)<br>    except Exception:<br>        print(traceback.format_exc())<br>    finally:<br>        shutil.rmtree(tmp_dir, ignore_errors=True)<br>if __name__ == "__main__":<br>    infile = "D:\data\orders.txt"<br>    ofile = "D:\data\orders_sort.txt"<br>    tmp = "D:/data/tmp"<br>    external_sort(infile, 'amount', ofile,   tmp, ascending=True, chunksize=1000000, sep='\t')</td>
   <td> <br> <br> <br> <br> <br> <br>Parse the data type of strings<br> <br> <br> <br> <br> <br> <br> <br> <br>Calculate the positions of the to-be-sorted column names in the table header<br> <br> <br> <br> <br> <br> <br> <br>Merge and sort on external storage<br>List the temporary file<br>Open the temporary file<br> <br>Read the table header<br>The positions of to-be-sorted column names in the table header<br>Write the table header<br>Read the text<br>Maintain a list of k elements to store k values of sorted columns<br> <br> <br> <br>Sort <br> Read and process files one by one<br> <br> <br> <br> <br> <br> <br> <br> <br>End the operation after all files are read<br> <br> <br>Sort on external storage<br> <br> <br> <br>Read in blocks<br> <br> <br>Sort in memory<br>Export to hard disk<br> <br>Merge and sort<br> <br> <br> <br>Delete the temporary file<br>The main program<br> <br> <br>Sort on external storage</td>
  </tr>
 </tbody>
</table>
 

Python provides no ready-made function for sorting on external storage, which can only be written by ourselves. But the code for merging and sorting on external storage is much more complicated than those for aggregation or filtering. It is more like an impossible task for many non-professional programmers, and its computational efficiency is not prominent either.

 

<strong>SPL</strong>

<table>
 <tbody>
  <tr>
   <td><br></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>D:\data\orders.txt</td>
   <td><br></td>
  </tr>
  <tr>
   <td>2</td>
   <td>D:\data\orders_sort.txt</td>
   <td><br></td>
  </tr>
  <tr>
   <td>3</td>
   <td>=file(A1).cursor@t()</td>
   <td>/create a cursor</td>
  </tr>
  <tr>
   <td>4</td>
   <td>=A3.sortx(amount)</td>
   <td>/sort </td>
  </tr>
  <tr>
   <td>5</td>
   <td>=file(A2).export@t(A4)</td>
   <td>/export</td>
  </tr>
 </tbody>
</table>
 

SPL provides the sortx() function for sorting on cursor, which is written similarly to the sort() function for in-memory operations, except that it returns a cursor and fetches or exports the data to hard disk. This is an outstanding improvement over the hard-coding in Python, both in writing and computing.

 

## Grouping and association

It is far too difficult for Python to perform grouping or association on big data. Because such calculation involves Hash and is impossible to be implemented in Python for the average programmers, so we won’t illustrate the code in Python here.

 

Let’s dive into the grouping and association operations in SPL instead.

 

<h2><strong>Grouping </strong></h2>
The calculation task is to aggregate the sale amount of orders in each state.

 

<strong>SPL</strong>

<table>
 <tbody>
  <tr>
   <td><br></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>D:\data\orders.txt</td>
   <td><br></td>
  </tr>
  <tr>
   <td>2</td>
   <td>=file(A1).cursor@t()</td>
   <td><br></td>
  </tr>
  <tr>
   <td>3</td>
   <td>=A2.groups(state;sum(amount):amount)</td>
   <td><br></td>
  </tr>
 </tbody>
</table>
 

The groups function in SPL supports grouping and aggregation on cursor, which is used in the same way as that in memory. Besides, since it has implemented the effective code of Hash grouping internally, it is easy to write and efficient to compute.

 

<h2><strong>Association</strong></h2>
Suppose there are ID fields of customers in the order table, and the customer information needs to be associated during the operation.

 

<strong>SPL</strong>

<table>
 <tbody>
  <tr>
   <td><br></td>
   <td>A</td>
   <td>B</td>
  </tr>
  <tr>
   <td>1</td>
   <td>D:\data\orders.txt</td>
   <td><br></td>
  </tr>
  <tr>
   <td>2</td>
   <td>D:\data\client.txt</td>
   <td><br></td>
  </tr>
  <tr>
   <td>3</td>
   <td>=file(A1).cursor@t()</td>
   <td><br></td>
  </tr>
  <tr>
   <td>4</td>
   <td>=file(A2).import@t()</td>
   <td><br></td>
  </tr>
  <tr>
   <td>5</td>
   <td>=A3.switch(client,A4:clientid)</td>
   <td>/associate</td>
  </tr>
  <tr>
   <td>6</td>
   <td>=A5.groups(...)</td>
   <td>/group and aggregate</td>
  </tr>
 </tbody>
</table>
 

SPL provides plenty of cursor functions, among which the switch function is used similarly to that in memory, but it returns a deferred cursor and only executes switch action actually when the code is executed later. The whole code is similar to that of in-memory function, which is easy to write and understand with fast computational speed.

 

## Summary 

It takes Python a lot of efforts to process big data, mainly because it does not provide cursors and related operations for big data. So we have to write code by ourselves, which is not only tedious but also inefficient.

 

While SPL possesses a well-developed system of cursor, and the usage of most cursor functions is similar to that of in-memory functions. Therefore, they are very programmer-friendly, and execute very efficiently because of effective internal algorithms.
 
