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







