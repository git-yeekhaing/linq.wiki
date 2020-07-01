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

**Linq Distinct Metod in C#**  
![distinct](https://dotnettutorials.net/wp-content/uploads/2019/05/c-users-pranaya-pictures-linq-distinct-operator-s-768x191.png)  

**Question1**: LINQ Distinct Method on Value Type  
Here we have an integer collection that contains duplicate integer values. Our requirement is to fetch remove the duplicate values and return only the distinct values as shown below.  

**Question2**  Here we have a string array of names and we need to return the distinct names from the collection.  
string[] namesArray = { "Priyanka", "HINA", "hina", "Anurag", "Anurag", "ABC", "abc" };  
_**The default comparer, which is used to filter the duplicate values is case-sensitive.**_  

If you want to make the comparison to be case-insensitive then you need to use the other overloaded version which takes IEqualityComparer as an argument. So here we need to pass a class which must implement the IEqualityComparer interface.  

**Question3**:need to fetch all the distinct names from the student’s collection.  

**Question4**:to select distinct students from the collection. As you can see in our collection three students are identical and in our result set, they should appear only once.  

The default comparer which is used for comparison is only checked whether two object references are equal and not the individual property values of the complex object.  

**How to solve the above problem?**  
We can solve the above problem in four different ways. They are as follows  

1. We need to use the other overloaded version of Distinct() method which takes IEqualityComparer interface as an argument. So here we will create a class that implements IEqualityComparer interface and then we need to pass that compare instance to the Distinct() method.
1. In the second approach, we need to override the Equals() and GetHashCode() methods within the Student class itself.
1. In the third approach, we need to project the required properties into a new anonymous type, which already overrides the Equals() and GetHashCode() methods
1. By Implementing IEquatable<T> interface.  




