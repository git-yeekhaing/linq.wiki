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

>public static IEnumerable<TSource> Where<TSource>(  
    this IEnumerable<TSource> source,  
    Func<TSource, int, bool> predicate);  

**Exercises**  
using System.Collections.Generic;  
namespace LINQDemo  
{  
    public class Employee  
    {  
        public int ID { get; set; }  
        public string Name { get; set; }  
        public string Gender { get; set; }  
        public int Salary { get; set; }  
        public List<string> Technology { get; set; }  

        public static List<Employee> GetEmployees()
        {
            List<Employee> employees = new List<Employee>()
            {
                new Employee {ID = 101, Name = "Preety", Gender = "Female", Salary = 60000,
                              Technology = new List<string>() {"C#", "Jave", "C++"} },
                new Employee {ID = 102, Name = "Priyanka", Gender = "Female", Salary = 50000,
                              Technology =new List<string>() { "WCF", "SQL Server", "C#" } },
                new Employee {ID = 103, Name = "Hina", Gender = "Female", Salary = 40000,
                              Technology =new List<string>() { "MVC", "Jave", "LINQ"}},
                new Employee {ID = 104, Name = "Anurag", Gender = "Male", Salary = 450000},
                new Employee {ID = 105, Name = "Sambit", Gender = "Male", Salary = 550000},
                new Employee {ID = 106, Name = "Sushanta", Gender = "Male", Salary = 700000,
                             Technology =new List<string>() { "ADO.NET", "C#", "LINQ" }}

            };

            return employees;
        }
    }
}
 
**Que1:**  
We need to fetch all the employees whose salary is greater than 50000.  
**Que2:**  
We need to fetch all the employee whose gender is Male and Salary is greater than 500000.  
**Que3:**  
All the employees whose salary is greater than or equal to 50000 and technology should not be null.  
We need to fetch the following information to an anonymous type.  

1. Name as it is
1. Gender as it is
1. MonthlySalary = Salary / 12  

**Que4:**  
Here we need to fetch all the employees whose Gender is Male and Salary is greater than 500000 along with their index position to an anonymous type.
