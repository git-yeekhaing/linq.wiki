### Welcome to the linq wiki!  
* LINQ stands for Language Integrated Query and it is pronounced as LINK.  
What is LINQ?
The LINQ (Language Integrated Query) is a part of a language but not a complete language. It was introduced by Microsoft with .NET Framework 3.5 and C# 3.0 and is available in System.Linq namespace.  
LINQ provides us common query syntax which allows us to query the data from various data sources. That means using a single query we can get or set the data from various data sources such as SQL Server database, XML documents, ADO.NET Datasets, and any other in-memory objects such as Collections, Generics, etc.  
![Linq Query on Different Data Sources](https://dotnettutorials.net/wp-content/uploads/2019/04/Linq-applying-on-different-data-sources.png)  

Why should we learn LINQ?
![application requires data from different data sources](https://dotnettutorials.net/wp-content/uploads/2019/04/Why-should-we-use-linq-in-C.png)  
**Note: If you are either a C# or a VB.NET Developer (Web, Windows, Mobile, Console, etc.) then you should learn LINQ.**  

How LINQ works?  
![LINQ Architecture](https://dotnettutorials.net/wp-content/uploads/2019/04/How-linq-works-768x389.png)  

 The LINQ provider is a software component that lies between the LINQ queries and the actual data source. The Linq provider will convert the LINQ queries into a format that can be understood by the underlying data source. For example, LINQ to SQL provider will convert the LINQ queries to SQL statements which can be understood by the SQL Server database. Similarly, the LINQ to XML provider will convert the queries into a format that can be understood by the XML document.  

What are LINQ Providers?  
A LINQ provider is software that implements the IQueryProvider and IQueryable interface for a particular data source. In other words, it allows us to write LINQ queries against that data source. If you want to create your custom LINQ provider then it must implement IQueryProvider and IQueryable interface. Without LINQ Provider we cannot execute our LINQ Queries.  

Advantages of using LINQ?  
1. We don’t need to learn new query language syntaxes for different data sources as it provides common query syntax to query different data sources.
2. Less code as compared to the traditional approach. That means using LINQ we can minimize our code.
3. It provides Compile time error checking as well as intelligence support in Visual Studio. This powerful feature helps us to avoid run-time errors.
4. LINQ provides a lot of inbuilt methods that we can use to perform different operations such as filtering, ordering, grouping, etc. which makes our work easy.
5. Its query can be reused.  

**Disadvantages of using LINQ?**   
The disadvantages of using LINQ are as follows:  
1. Using LINQ it’s very difficult to write complex queries like SQL.
2. LINQ doesn’t take the full advantage of SQL features like cached execution plan for the stored procedure.
3. We will get the worst performance if we don’t write the queries properly.
4. If we do some changes to our queries, then we need to recompile the application and need to redeploy the dll to the server.  

**In order to write a LINQ query, we need the following three things**  
1. Data Source (in-memory objects, SQL, XML)
2. Query
3. Execution of the query  

**Each query is a combination of three things. They are as follows:**  
1. Initialization (to work with a particular data source)
2. Condition (where, filter, sorting condition)
3. Selection (single selection, group selection or joining)  

**We can write the LINQ query in three different ways. They are as follows**  
1. Query Syntax
2. Method Syntax
3. Mixed Syntax (Query + Method)  
![Linq Query Syntax](https://dotnettutorials.net/wp-content/uploads/2019/04/c-users-pranaya-pictures-linq-query-syntax-png.png)  
![Linq Method Syntax](https://dotnettutorials.net/wp-content/uploads/2019/04/c-users-pranaya-pictures-linq-method-syntax-png.png)  
![Linq Mixed Syntax](https://dotnettutorials.net/wp-content/uploads/2019/04/c-users-pranaya-pictures-linq-mixed-syntax-png-300x171.png)  

