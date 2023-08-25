# Create and run simple C# console applications
# 1. Install and configure Visual Studio Code
- [Install and configure Visual Studio Code](https://learn.microsoft.com/en-us/training/modules/install-configure-visual-studio-code/)

# Exercise - Create, build, and run your application
- To create new console application -> dotnet new console -o ./CsharpProjects/TestProject
- To run application -> dotnet run

# 2. Call methods from the .NET Class Library using C#
- The .NET Class Library is a collection of thousands of classes containing tens of thousands of methods.

## Call different kinds of methods in the .NET Class Library
1. Random.Next() method to generate a number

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

















