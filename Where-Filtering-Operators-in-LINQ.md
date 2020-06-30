**What are the Filtering methods available in LINQ?**  
There are two methods provided by LINQ in C# which are used for filtering. They are as follows  
* Where
* OfType  
![Filtering Operator](https://dotnettutorials.net/wp-content/uploads/2019/05/c-users-pranaya-pictures-where-extension-method-s.png)  

**What is a Predicate?**  
A predicate is nothing but a function that is used to test each and every element for a given condition.  
![where method](https://dotnettutorials.net/wp-content/uploads/2019/05/c-users-pranaya-pictures-where-method-predicate-p.png)  

As you can see in the above image, the predicate (Func<int, bool> predicate) expects one input parameter of type integer and it returns a boolean value. The Func is a generic delegate that takes one or more input parameters and returns one out parameter. The last parameter is considered as the return value. The return type is mandatory but the input parameter is not.  

The lambda expression that we passed to the where extension method in the above example operates on integer data type and should return a boolean value else we will get a compile-time error.  

In the second overloaded version of the “where” extension method, the int parameter of the predicate function represents the index position of the source element.  

public static IEnumerable<TSource> Where<TSource>(  
    this IEnumerable<TSource> source,  
    Func<TSource, int, bool> predicate);
 