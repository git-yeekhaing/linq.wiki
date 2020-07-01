**What is OfType Operator in LINQ?**  
The OfType Operator in LINQ is used to filter specific type data from a data source based on the data type we passed to this operator. For example, if we have a collection that stores both integer and string values and if we need to fetch either only the integer values or only the string values from that collection then we need to use the OfType operator.    
_**public static IEnumerable<TResult> OfType<TResult>(this IEnumerable source);**_  

**Example**  
Let say, we have a collection of type object. As we know the object class is the superclass of all data types so we can store any type of values in it like below.  
![example collection](https://dotnettutorials.net/wp-content/uploads/2019/05/c-users-pranaya-pictures-collection-to-store-any-768x123.png)  

Now our requirement is to fetch all the integer values from the collection by ignoring the string values. We can achieve this very easily by using the OfType operator in C# like below.  
OfType Operator Using Method syntax in C#.NET:  
![result](https://dotnettutorials.net/wp-content/uploads/2019/05/c-users-pranaya-pictures-oftype-operator-in-c-pn-768x298.png)  

1. **OfType Operator Using Query Syntax in C#.NET:**  
 “is” operator is available which we can use to filter data based on a type from a data source.  
**Que**:  to fetch only the string values.  
1. **OfType and is Operator with a condition in C#.NET:**  
**Que**: we want to retrieve all the names whose length is greater than 3 and all the integer number which is greater than 30.  


