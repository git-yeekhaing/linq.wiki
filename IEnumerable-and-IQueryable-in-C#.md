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
IQueryable<Student> listStudents = dBContext.Students.AsQueryable()  
                                .Where(x => x.Gender == "Male");  
listStudents = listStudents.Take(2);  

SELECT **TOP (2)** 
    [Extent1].[ID] AS [ID],  
    [Extent1].[FirstName] AS [FirstName],  
    [Extent1].[LastName] AS [LastName],  
    [Extent1].[Gender] AS [Gender]  
    FROM [dbo].[Student] AS [Extent1]  
    WHERE 'Male' = [Extent1].[Gender]  
