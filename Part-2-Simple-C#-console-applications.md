# Create and run simple C# console applications
# 1. Install and configure Visual Studio Code
- [Install and configure Visual Studio Code](https://learn.microsoft.com/en-us/training/modules/install-configure-visual-studio-code/)

# Exercise - Create, build, and run your application
- To create new console application -> dotnet new console -o ./CsharpProjects/TestProject
- To run application -> dotnet run

# 2. Call methods from the .NET Class Library using C#

- The .NET Class Library is a collection of thousands of classes containing tens of thousands of methods.

## Call different kinds of methods in the .NET Class Library
 Random.Next() method to generate a number

## Stateful(Instance) versus stateless(Static) methods
- stateless methods are implemented so that they can work without referencing or changing any values already stored in memory. Stateless methods are also known as static methods.
For example Console.WriteLine();
- stateful methods are built in such a way that they rely on values stored in memory by previous lines of code that have already been executed.
-A single class can support both stateful and stateless methods. However, when you need to call stateful methods, you must first create an instance of the class so that the method can access state.

## Creating an instance of a class
- An instance of a class is called an object.
- Q -> How can you determine whether you need to create an instance of a class before calling its methods?
- A -> you can attempt to access the method directly from the class itself. If it works, you know that it's a stateless method. 

## Recap
To call methods of a class in the .NET Class Library, you use the format ClassName.MethodName(), where the . symbol is the member access operator to access a method defined on the class, and the () symbols are the method invocation operators.
When calling a stateless method, you don't need to create a new instance of its class first.
When calling a stateful method, you need to create an instance of the class, and access the method on the object.
Use the new operator to create a new instance of a class.
An instance of a class is called an object.

## Return values and input parameters of methods
### void methods -> Don't return a value

### Input parameters
- Value types (or variables) inside a method.
- method signature -> Methods use a method signature to define the number of input parameters required and the data type of each parameter.

### Overloaded methods
- overloaded method signatures -> enables you to call the method with or without parameters.
- An overloaded method is defined with multiple method signatures. Overloaded methods provide different ways to call the method or provide different types of data.
Ex - Console.WriteLine(); has 19 overloaded version
- accept a different number of input parameters.

## Recap
Methods may accept no parameters or multiple parameters, depending on how they were designed and implemented. When passing in multiple input parameters, separate them with a , symbol.
Methods may return a value when they complete their task, or they may return nothing (void).
Overloaded methods support several implementations of the method, each with a unique method signature (the number of input parameters and the data type of each input parameter).
IntelliSense can help write code more quickly. It provides a quick reference to methods, their return values, their overloaded versions, and the types of their input parameters.
docs.microsoft.com is the "source of truth" when you want to learn how methods in the .NET Class Library work.

## Complete a challenge activity to discover and implement a method call
- larger of two number -> System.Math.Max();

# 3. Add decision logic to your code using `if`, `else`, and `else if` statements in C#

## Learning objectives
In this module, you will:

Write code that evaluates conditions using if, else, and else if statements.
Build Boolean expressions to evaluate a condition.
Combine Boolean expressions using logical operators.
Nest code blocks within other code blocks.

### Boolean expression -> true or false
### What is Code Block?
- A code block is a collection of one or more lines of code that are defined by an opening and closing curly brace symbol { }.

## Recap
Use an if statement to branch your code logic. The if decision statement will execute code in its code block if its Boolean expression equates to true. Otherwise, the runtime will skip over the code block and continue to the next line of code after the code block.
A Boolean expression is any expression that returns a Boolean value.
Boolean operators will compare the two values on its left and right for equality, comparison, and more.
A code block is defined by curly braces { }. It collects lines of code that should be treated as a single unit.
The logical AND operator && aggregates two expressions so that both subexpressions must be true in order for the entire expression to be true.
The logical OR operator || aggregates two expressions so that if either subexpression is true, the entire expression is true.

## Recap
The combination of if and else statements allows you to test for one condition, and then perform one of two outcomes. The code block for the if will be run when the Boolean expression is true, and the code block for the else will be run when the Boolean expression is false.
You can nest if statements to narrow down a possible condition. However, you should consider using the if, else if, and else statements instead.
Use else if statements to create multiple exclusive conditions.
An else is optional, but it must always come last when included.

# 3 Arrays and the foreach

## Learning objectives
In this module you will:

Create and initialize a new array.
Assign and retrieve the values of array elements.
Iterate through each element of an array using the foreach statement.

## Recap
Here's the most important things to remember when working with arrays:

An array is a special variable that holds a sequence of related data elements.
You should memorize the basic format of an array variable declaration.
Access each element of an array to set or get its values using a zero-based index inside of square brackets.
If you attempt to access an index outside of the boundary of the array, you get a run time exception.
The Length property gives you a programmatic way to determine the number of elements in an array.

- Ex int[] myarray = new int[3]; myarray[0] = 1; myarray[1] = 2; myarray[2] = 3;.

## Recap
Here's a few things to remember about foreach statements and incrementing values that you learned in this unit:

Use the foreach statement to iterate through each element in an array, executing the associated code block once for each element in the array.
The foreach statement sets the value of the current element in the array to a temporary variable, which you can use in the body of the code block.
Use the ++ increment operator to add 1 to the current value of a variable.









