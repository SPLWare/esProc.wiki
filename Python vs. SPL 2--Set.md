A sequence consists of objects (or events) that are arranged in line, in this way, each element is either in front of or behind another element. Therefore, the order of the elements is quite important.

A set is a collective of concrete or abstract objects with particular attribute. The objects that make up the set are called the elements of the set, where there are no duplicate element and the order of the elements does not matter.

The above two paragraphs are the mathematical definitions of sequence and set, then what do they look like in Python and esProc SPL (SPL for short)?


## Python

### Simple set

**Introduction of set**

The native sequence in Python is a kind of data structure called list, taking the form of [1,2,3,4], which satisfies the basic definition of a sequence, that is, the order of the elements is important and duplicate elements are allowed.

The sequence in numpy library of Python is the data structure called array in the form of [1 2 3 4]. It also meets the basic definition of a sequence, i.e., the order of the elements is important and duplicate elements are allowed, but it does not support elements of different types.

The sequence in Pandas library of Python is the data structure called Series in the form of <img src="http://img.raqsoft.com.cn/docx/1643358431154100.png">. It also satisfies the basic definition of a sequence, i.e., the order of elements is important and duplicate elements are allowed, except that Series sequence has its own index.

The native set in Python is a kind of data structure call set, taking the form of {1,2,3,4}, which meets the basic definition of a set, that is, the order does not matter and no duplicate element is allowed.

As for the commonly used set data structure, there are four of them. Although they are inter-convertible, the conversion itself is relatively costly with a large number of syntaxes.


**Basic operation**

The basic operations on a set include insertion, deletion, modification and selection, which are also a must for us to grasp. However, the syntaxes of these four data structures are not the same at all, and here we illustrate the operation of inserting elements.

<table>
 <tbody>
  <tr>
   <td>Data structure</td>
   <td>Example</td>
   <td>Code</td>
   <td>Annotation</td>
   <td>Result</td>
  </tr>
  <tr>
   <td rowspan="2">
list</td>
   <td rowspan="2">
l=[1,2,3,4]</td>
   <td>l.append(5)</td>
   <td>Append at the end</td>
   <td>[1,2,3,4,5]</td>
  </tr>
  <tr>
   <td>l.insert(2,5)</td>
   <td>Insert at a specified position</td>
   <td>[1,2,5,3,4]</td>
  </tr>
  <tr>
   <td rowspan="2">
array</td>
   <td rowspan="2">
a=[1 2 3 4]</td>
   <td>np.hstack((a,[5]))</td>
   <td>Insert in horizontal position</td>
   <td>[1 2 3 4 5]</td>
  </tr>
  <tr>
   <td>np.vstack((a,[5,6,7,8]))</td>
   <td>Insert in vertical position</td>
   <td>[[1 2 3 4]

[5 6 7 8]]</td>
  </tr>
  <tr>
   <td rowspan="2">
Series</td>
   <td rowspan="2">
s=<img height="104" src="http://img.raqsoft.com.cn/docx/1643268219544100.png"></td>
   <td>s.append(<img src="http://img.raqsoft.com.cn/docx/1643268219743100.png">)</td>
   <td>Append a  Series</td>
   <td><img  src="http://img.raqsoft.com.cn/docx/1643268219794100.png"> </td>
  </tr>
  <tr>
   <td>s[4]=5</td>
   <td>Insert with index</td>
   <td><img  src="http://img.raqsoft.com.cn/docx/1643268219838100.png"> </td>
  </tr>
  <tr>
   <td>set</td>
   <td>st={1, 2, 3, 4}</td>
   <td>st.add(5)</td>
   <td>Append</td>
   <td>{1,2,3,4,5}</td>
  </tr>
 </tbody>
</table>


Other operations such as deletion, modification and selection, you can search by yourselves and a common conclusion can be easily got, that is, the syntax of the same operation is completely different for different data structures. Therefore, the best way to be proficient at them is to memorize them by rote and practice them on purpose.

**Set operation**

The commonly performed operations on set are intersection, difference, union, and conjunction. But the syntax of Python is difficult to figure out, leaving an impression that each kind of data structure is a brand-new language and requires a new kind of syntax. In the following we’ll illustrate with the intersection operation on the set:

<table>
 <tbody>
  <tr>
   <td>Data structure</td>
   <td>Example </td>
   <td>Code </td>
   <td>Result </td>
  </tr>
  <tr>
   <td>list</td>
   <td>l1=[1,2,3]

l2=[2,3,4]</td>
   <td>insect_l=[val for val in l1 if val in l2]</td>
   <td>[2, 3]</td>
  </tr>
  <tr>
   <td>array</td>
   <td>a1=[1 2 3]

a2=[2 3 4]</td>
   <td>insect_a=np.intersect1d(a1,a2)</td>
   <td>[2 3]</td>
  </tr>
  <tr>
   <td>Series</td>
   <td>s1=<img src="http://img.raqsoft.com.cn/docx/1643268219940100.png">

s2=<img  src="http://img.raqsoft.com.cn/docx/1643268219999100.png"></td>
   <td>insect_s=pd.merge(s1,s2,on="v")</td>
   <td><img src="http://img.raqsoft.com.cn/docx/1643268220102100.png"> </td>
  </tr>
  <tr>
   <td>set</td>
   <td>st1={1,2,3}

st2={2,3,4}</td>
   <td>insect_st=st1.intersection(st2)</td>
   <td>{2,3}</td>
  </tr>
 </tbody>
</table>

The data structure of “list” is easy and there is no ready-made set operation function, so we have to code on our own. In addition to using merge function on “Series”, we can also convert it to “array” and then perform operations on it. But this kind of operation does not belong to “Series”. Four kinds of data structures indicate four kinds of syntaxes.

### Two-dimension set -- table

**Introduction of set**

There is no native data structure of two-dimension table in Python, and the commonly used two-dimension table structure is the Dataframe in Pandas, which is also a set of Series and the form of it is:

<img src="http://img.raqsoft.com.cn/docx/1643358431460100.png">


Each column of Dataframe is one Series. Although each Series does not support elements of different types, Dataframe supports Series of different types, for example, the int-type Series where the whole column is integers and the object-type Series where the whole column is strings, and the form of it is:

<img src="http://img.raqsoft.com.cn/docx/1643358431572100.png">

In this table, the “number” column is int64 type, and “string” column is object type.

The data structure of Dataframe, being more complex and not the usual two-dimension table structure, is essentially a matrix, and all operations have to adapt themselves to the matrix to perform.

**Basic operation**

The operations on Dataframe are similar to those on Series, and these two can be considered as one and the same. Here we still take elements insertion for example.

1\. Insert rows

df.loc[4]={"a":5}

The result is:

<img src="http://img.raqsoft.com.cn/docx/1643358431694100.png">


2\. Insert columns 

df["b"]=["a","b","c","d","e"]

The result is:

<img src="http://img.raqsoft.com.cn/docx/1643358429956100.png">

Compared with the element insertion operation on Series, the logic behind them stays the same, i.e., inserting through index, except that there is one more dimension in Dataframe.

**Set operation**

The set operations on Dataframe are also the same with those on Series, and here is an example of intersection:

1\. Create two Dataframes

df1=pd.DataFrame({"a":[2,3,4,5,6]})

df2=pd.DataFrame({"a":[3,4,5,6,7]})

The result is:

<img src="http://img.raqsoft.com.cn/docx/1643358430165100.png"><img src="http://img.raqsoft.com.cn/docx/1643358430255100.png">

2\. Intersection

insect_df=pd.merge(df1,df2,on="a")

The result is:

<img src="http://img.raqsoft.com.cn/docx/1643358430327100.png">

Python can complete these basic operations and set operations very well, but by observing the above simple examples, it is also obvious that Python is not easy for us to get started, especially Numpy and Pandas, the two third-party libraries. Both of them can be considered as independent languages, so it takes a lot of efforts to achieve proficiency in solving real-world problems with them.

## esProc SPL 

### Simple set

**Introduction of set**

There is only one data structure of set in SPL, that is, sequence, which allows duplicate elements and the order of elements does matter. The sets in SPL are generalized sets, which allow different types of elements in the set and even the elements can be sets themselves.

**Basic operation**

The basic operations in SPL are easy, and here we take the insertion, deletion, modification and selection operations on sequence for example:

<table>
 <tbody>
  <tr>
   <td>Data structure</td>
   <td>Example </td>
   <td>Operation</td>
   <td>Code </td>
   <td>Annotation </td>
   <td>Result </td>
  </tr>
  <tr>
   <td rowspan="6">
sequence</td>
   <td rowspan="6">
s=[2,3,4,5]</td>
   <td rowspan="2">
Insert</td>
   <td>s1=s|6</td>
   <td>Append at the end</td>
   <td>[2,3,4,5,6]</td>
  </tr>
  <tr>
   <td>s.insert(2,[1,7])</td>
   <td>Insert at a specified position</td>
   <td>[2,1,7,3,4,5]</td>
  </tr>
  <tr>
   <td rowspan="2">
Delete</td>
   <td>s\[4,3]</td>
   <td>Delete a specified element</td>
   <td>[2,5]</td>
  </tr>
  <tr>
   <td>s.delete([2,4])</td>
   <td>Delete the element at the specified position</td>
   <td>[2,4]</td>
  </tr>
  <tr>
   <td>Modify</td>
   <td>s([1,3])=[8,9]</td>
   <td>Modify the element at the specified position</td>
   <td>[8,3,9,5]</td>
  </tr>
  <tr>
   <td>Select </td>
   <td>s([1,3,2])</td>
   <td>Select by position</td>
   <td>[2,4,3]</td>
  </tr>
 </tbody>
</table>

The syntax is quite simple and easy to master.


**Set operation**

Then we introduce the set operations in SPL, which can be even easier with operators.

<table>
 <tbody>
  <tr>
   <td>Data structure</td>
   <td>Example </td>
   <td>Operation type</td>
   <td>Code </td>
   <td>Result</td>
  </tr>
  <tr>
   <td rowspan="4">
sequence</td>
   <td rowspan="4">
s1=[1,2,3,4]

s2=[2,3,4,5]</td>
   <td>Intersection </td>
   <td>s1^s2</td>
   <td>[2,3,4]</td>
  </tr>
  <tr>
   <td>Difference</td>
   <td>s1\s2</td>
   <td>[1]</td>
  </tr>
  <tr>
   <td>Union</td>
   <td>s1&s2</td>
   <td>[1,2,3,4,5]</td>
  </tr>
  <tr>
   <td>Conjunction </td>
   <td>s1|s2</td>
   <td>[1,2,3,4,2,3,4,5]</td>
  </tr>
 </tbody>
</table>


### Two-dimension set -- table

**Introduction of set**


The tables in SPL are called table sequences, which are sequences with field structure in essence. And the form of table sequence is:

<img src="http://img.raqsoft.com.cn/docx/1643358430389100.png">

Each row of the table sequence is called one record, and reference of some records of the table sequence is called record sequence. And the records can exist outside the table sequence.


**Basic operation**

The essence of table sequence is sequence, and the records are its elements, thus the table sequence is to the records as the sequence is to the elements. These two are almost identical. For example, both table sequence and sequence delete and insert elements using the “delete” and “insert” function respectively.


1\. Create the table sequence

T=[1,2,3,4].new(~:a)

The result is:

<img src="http://img.raqsoft.com.cn/docx/1643358430452100.png">


2\. Insert rows

T=T.insert(0,5:a)

The result is:

<img src="http://img.raqsoft.com.cn/docx/1643358430513100.png">



3\. Delete rows

T=T.delete([1,2])

The result is:

<img src="http://img.raqsoft.com.cn/docx/1643358430577100.png">

**Set operation**

Record sequence is reference of some records of the table sequence. Set operations can also be performed with operators.

Select two record sequences from a certain table:

T=[2,3,4,5,6,7].new(~:a)

A1=T.select(a<7)

A2=T.select(a>2)

The result is:

<img src="http://img.raqsoft.com.cn/docx/1643358430632100.png">



1\. Intersection

A1^A2

The result is:

<img src="http://img.raqsoft.com.cn/docx/1643358430734100.png">


2\. Difference

A1\A2

The result is:

<img src="http://img.raqsoft.com.cn/docx/1643358430822100.png">


3\. Union

A1&A2

The result is:

<img src="http://img.raqsoft.com.cn/docx/1643358430895100.png">



4\. Conjunction

A1|A2

The result is:

<img src="http://img.raqsoft.com.cn/docx/1643358431004100.png">


The table sequences are independent objects, different from each other, thus it may be a little troublesome to perform set operations on them.


1\. Create the table sequence

T1=[2,3,4,5,6].new(~:a)

T2=[3,4,5,6,7].new(~:a)

The result is:

<img src="http://img.raqsoft.com.cn/docx/1643358431092100.png">


2\. Intersection

insect= [T1,T2].merge@i(a)

The result is:

<img src="http://img.raqsoft.com.cn/docx/1643358430734100.png">


3\. Difference

diff= [T1,T2].merge@d(a)

The result is:

<img src="http://img.raqsoft.com.cn/docx/1643358430822100.png">


4\. Union

union= [T1,T2].merge@u(a)

The result is:

<img src="http://img.raqsoft.com.cn/docx/1643358430895100.png">


5\. Conjunction

conj=T1|T2

The result is:

<img src="http://img.raqsoft.com.cn/docx/1643358431004100.png">


## Summary

The set data structures of Python are diverse, and the same operation may be quite different because of the different data structures. Some data structures are simple to understand, but the operations are inconvenient, such as “list”; some operations are easy but the data structures are complex and hard to understand, such as “Series”. These problems require the programmers to master all the operations of all data structures. In addition, there is no native two-dimension table in Python, so many structured data are difficult to process. What’ more, the third-party library Pandas has Dataframe data structure, but it is still obscure to understand, even simple set operations like intersection, difference, union and conjunction are very complicated and inefficient to perform.

On the contrary, the data structures in SPL are quite simple. The set is the very sequence, and the structure of two-dimension table is the same with that of the simple set -- sequence. Almost all the operations are in the same line with one another, therefore, once mastering the simple set operations, we can write simple and efficient code, achieving quick coding as well as quick performing.

Like a wild plant, Python is quite adaptable but is difficult to handle with. While the original Python is far too simple, making it cumbersome and inefficient to use. So instead of a language, Python is more of a collective of more than N third-party library languages. However, SPL has been elaborately designed to handle structured data and is a professional tool that is really easy to master.
