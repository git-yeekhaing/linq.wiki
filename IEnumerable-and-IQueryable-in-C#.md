What is IEnumerable in C#?  
IEnumerable is an interface that is available in System.Collection namespace.
The IEnumerable interface is a type of iteration design pattern. It means we can iterate on the collection of the type IEnumerable.  
The most important point that you need to remember is, in C#, all the collection classes (both generic and non-generic) implements the IEnumerable interface.  
**Note: The IEnumerable or IEnumerable<T> interface should be used only for in-memory data objects.**  

What is IQueryable in C#?  
The IQueryable is an interface and it is available in System.Linq namespace. The IQuerable interface is a child of the IEnumerable interface. So we can store IQuerable in a variable of type IEnumerable.  

**Note: The point that you need to remember is in order to return a collection of type IQueryable, first, you need to call the AsQueryable() method on the collection**  

**Differences between IEnumerable and IQueryable**  
![IEnumerable](https://dotnettutorials.net/wp-content/uploads/2019/04/c-users-pranaya-pictures-difference-between-ienum.png)  

Example: Using IEnumerable
 IEnumerable<Student> listStudents = dBContext.Students.Where(x => x.Gender == "Male");  
 listStudents = listStudents.Take(2);  

SELECT 
    [Extent1].[ID] AS [ID],  
    [Extent1].[FirstName] AS [FirstName],  
    [Extent1].[LastName] AS [LastName],  
    [Extent1].[Gender] AS [Gender]  
    FROM [dbo].[Student] AS [Extent1]  
    WHERE 'Male' = [Extent1].[Gender]  

Example: Using IQueryable
IQueryable<Student> listStudents = dBContext.Students.AsQueryable().Where(x => x.Gender == "Male");  
listStudents = listStudents.Take(2);  

SELECT **TOP (2)** 
    [Extent1].[ID] AS [ID],  
    [Extent1].[FirstName] AS [FirstName],  
    [Extent1].[LastName] AS [LastName],  
    [Extent1].[Gender] AS [Gender]  
    FROM [dbo].[Student] AS [Extent1]  
    WHERE 'Male' = [Extent1].[Gender]  

Differences between IEnumerable and IQueryable in C#:

**IEnumerable:**  
1. IEnumerable is an interface that is available in the System.Collections namespace.
2. While querying the data from the database, the IEnumerable executes the “select statement” on the server-side (i.e. on the database), loads data into memory on the client-side and then only applied the filters on the retrieved data.
3. So you need to use the IEnumerable when you need to query the data from in-memory collections like List, Array and so on.
4. The IEnumerable is mostly used for LINQ to Object and LINQ to XML queries.
5. The IEnumerable collection is of type forward only. That means it can only move in forward, it can’t move backward and between the items.
6. IEnumerable supports deferred execution.
7. It doesn’t support custom queries.
8. The IEnumerable doesn’t support lazy loading. Hence, it is not suitable for paging like scenarios.  

**IQueryable:**  

1. The IQueryable is an interface that exists in the System.Linq Namespace.
1. While querying the data from a database, the IQueryable executes the “select query” with the applied filter on the server-side i.e. on the database and then retrieves data.
1. So you need to use the IQueryable when you want to query the data from out-memory such as remote database, service, etc.
1. IQueryable is mostly used for LINQ to SQL and LINQ to Entities queries.
1. The collection of type IQueryable can move only forward, it can’t move backward and between the items.
1. IQueryable supports deferred execution.
1. It also supports custom queries using CreateQuery and Executes methods.
1. IQueryable supports lazy loading and hence it is suitable for paging like scenarios.  

**What are Extension Methods?**    
we can say that the Extension methods can be used as an approach of extending the functionality of a class by adding new methods in the future if the source code of the class is not available or if we don’t have any permission in making changes to the class.

The most important point that you need to keep in mind is, **extension methods are the special kind of static methods of a static class**, but they are going to be called as if they were instance methods on the extended type.  

When to use Extension Methods in C#?  
You need to use an extension method if any of the following conditions are true:  
1. You need a method on an existing type and you are not the owner of the source code of that type.
1. You need a method on an existing type, you do own the source code of that type but that type is an interface.
1. You need a method on an existing type, you do own the source code and that type is not an interface but adding the method creates undesired coupling.  
Otherwise, you should go with the normal method of the actual type itself.  

**How to implement extension methods in C#?**  

 Our requirement is, we want to add a method in the built-in string class, let’s call this method as GetWordCount() which will count the word present in a string separated by a space.  
 For example, if the string is “Welcome to Dotnet Tutorials”, then it should return the word count as 4. The most important point is, we need to call this method on the String object as shown below.  
int wordCount = sentence.GetWordCount();  

**Note: We cannot define the GetWordCount() method directly in the string class as we are not the owner of the string class. The string class belongs to System namespace which is own by the .NET framework.**

>public class ExtensionHelper
{
    public static int GetWordCount(string str)
    {
        if (!String.IsNullOrEmpty(str))
            return str.Split(' ').Length;
        return 0;
    }
}  

In order to make the above GetWordCount() method as an extension method, we need to make two changes which are as follows.  

1. First, we need to make the ExtensionHelper class as a static class.
1. Second, the type the method extends (i.e. string) should be passed as the first parameter preceding with the “this” keyword to the GetWordCount() method.  
> public **static ** class ExtensionHelper
    {
        public static int GetWordCount(**this ** string str)
        {
            if (!String.IsNullOrEmpty(str))
                return str.Split(' ').Length;
            return 0;
        }
    }  

So, the point that I need to keep focus is, behind the scene this is how the extension methods are called internally.  
![behind the scene](https://dotnettutorials.net/wp-content/uploads/2019/04/c-users-pranaya-pictures-how-extension-methods-ex.png)  

**Note: As all the LINQ extension methods are implemented in the Enumerable class**  

**What are LINQ Operators?**  

The LINQ Operators are nothing but a set of extension methods that are used to write LINQ Query. These LINQ extension methods provide lots of very useful features which we can apply to the data source. Some of the features are filtering the data, sorting the data, grouping the data, etc.  

**What is Projection?**  
Projection is nothing but the mechanism which is used to select the data from a data source.  
There are two methods available in projection. They are as follows  
1. Select
1. SelectMany

**Select Operator:**  
The LINQ Select operator also allows us to specify what properties we want to retrieve, whether you want to retrieve all the properties or some of the properties that you need to specify in the select operator. The standard LINQ Select Operator also allows us to perform some calculations.  

_Example1:_ Select all the data from the data source using both Method and Query Syntax.  
![Example1](https://dotnettutorials.net/wp-content/uploads/2019/05/c-users-pranaya-pictures-query-and-method-syntax--768x522.png)  

_Example2:_ Select all the Employee IDs only using both method and query syntax.  
![Example2](https://dotnettutorials.net/wp-content/uploads/2019/05/c-users-pranaya-pictures-basic-property-syntax-pn-768x247.png)  

**Note:** In the Query Syntax, the data type of the basicPropQuery is List<int>, this is because of the ToList() method that we applied on the query syntax. And because of this ToList() method, the query is executed at that point only.  
But in the case of Method syntax, we have not applied the ToList() method and this is the reason why the data type of the basicPropMethod variable is of IEnumerable<int> type. And more importantly, at that point, the query is just generated but not executed. When we use the basicPropMethod within the foreach loop, then at that time the query is executed.

**_Example3:_**  Our requirement is to select only the Employee First Name, Last Name, and Salary properties. We don’t require to select the ID property.  
![Example3](https://dotnettutorials.net/wp-content/uploads/2019/05/c-users-pranaya-pictures-select-complex-object-sy-768x426.png)  

**How to Select Data to another class using LINQ Projection Operator?**  
![Example4](https://dotnettutorials.net/wp-content/uploads/2019/05/c-users-pranaya-pictures-selecting-data-to-other-768x366.png)  

**How to Select Data to Anonymous Type using LINQ Select Operator?**  
![Example5](https://dotnettutorials.net/wp-content/uploads/2019/05/c-users-pranaya-pictures-project-to-anonymous-typ-768x448.png)  

**How to perform calculations on data selected using the LINQ Select Operator?**  
![Example6](https://dotnettutorials.net/wp-content/uploads/2019/05/c-users-pranaya-pictures-operations-with-linq-sel-768x373.png)  

**How to select data with index value?**  
![Example7](https://dotnettutorials.net/wp-content/uploads/2019/05/c-users-pranaya-pictures-using-index-in-linq-quer-1024x427.png)  


