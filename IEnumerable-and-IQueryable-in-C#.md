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
![IQueryable](https://dotnettutorials.net/wp-content/uploads/2019/04/c-users-pranaya-pictures-difference-between-ienum.png)

