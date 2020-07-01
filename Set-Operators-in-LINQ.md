**Set Operators in LINQ:**　　
The Set Operators in LINQ are used to produce the result set based on the presence and absence of elements within the same or different data sources. That means these operations are performed either on a single data source or on multiple data sources and in the output some of the data are present and some of the data are absent.　　

Let us discuss some of the examples where we need to use the set operations.　　
1. If we need to select the distinct records from a data source (No Duplicate Records) then we need to use Set Operators.
1. Suppose we need to select all the Employees of a company except a particular department then you need to use Set Operations.
1. Another example maybe if you have multiple classes and you want only to select all the toppers from all the classes then also you need to use Set Operations.
1. Suppose we have different data sources with similar structure and if we want to combine all the data sources into a single data source then we need to use Set Operations.　　

**LINQ Set Operation Methods in C#:**　　
**Distinct**: We need to use the Distinct() method when we want to remove the duplicate data or records from a data source. This method operates on a single data source.　　
**Except**: We need to use the Except() LINQ Extension method when we want to return all the elements from the first data source which do not exists in the second data source. This method operates on two data sources.　　
**Intersect**: This method is used to return the common elements from both the data sources i.e. the elements which exist in both the data set are going to returns as output.　　
**Union**: This method is used to return all the elements which are present in either of the data sources. That means it combines the data from both the data sources and produce a single result set.　　