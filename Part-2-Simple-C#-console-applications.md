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

# 4 Store and Iterate Through Sequences of Data Using Arrays and the foreach Statement in C#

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

# 4. Create readable code with conventions, whitespace, and comments in C#

##Learning objectives
In this module, you will:

Choose descriptive names for variables that describe their purpose and intent.
Use code comments to temporarily instruct the compiler to ignore lines of code.
Use code comments to describe higher-level requirements or purpose for a passage of code.
Write code that effectively uses whitespace to convey the relationship of lines of code.

### Variable name rules

Variable names can contain alphanumeric characters and the underscore character. Special characters like the pound #, the dash -, and the dollar sign $ are not allowed.
Variable names must begin with an alphabetical letter or an underscore, not a number. Developers use the underscore for a special purpose, so try to not use that for now.
Variable names must NOT be a C# keyword. For example, these variable name declarations won't be allowed: float float; or string string;.
Variable names are case-sensitive, meaning that string MyValue; and string myValue; are two different variables.

### Variable name conventions
- camel case
- You should choose a name for your variable that represents the kind of data it will hold (not the data type). >For example: bool orderComplete;, NOT bool isComplete;.
- Variable names should be one or more entire words appended together. Don't use contractions because the name of the variable may be unclear to others who are reading your code. >For example: decimal orderAmount;, NOT decimal odrAmt;.
- Variable names shouldn't include the data type of the variable.
### Exercise - Create effective code comments
-  to leave a note about the intent of a passage of code. 
- When you want to temporarily remove code from your application to try a different approach,
- Adding a message like TODO to remind you to look at a given passage of code later. 
- It's best to use comments for higher-level ideas and not to add comments about how an individual line of code works.
### Recap
The main takeaways from this exercise:

Use code comments to leave meaningful notes to yourself about the problem your code solves.
Don't use code comments that explain how C# or the .NET Class Library works.
Use code comments when temporarily trying alternative solutions until you're ready to commit to the new code solution, at which point you can delete the old code.
Never trust comments. They may not reflect the current state of the code after many changes and updates.

### Exercise - Use whitespace to make your code easier to read
- Whitespace doesn't matter to the compiler. However ...
- Whitespace, when used properly, can increase your ability to read and comprehend the code.
- The { and } symbols create code blocks. Many C# constructs require code blocks. These symbols should be placed on a separate line so that their boundaries are clearly visible and readable.

### Recap
The main takeaways from this exercise:

Use whitespace judiciously to improve the readability of your code.
Use line feeds to create empty lines to separate phrases of code. A phrase includes lines of code that are similar, or work together.
Use line feeds to separate code block symbols so that they are on their own line of code.
Use the tab key to line up a code block with the keyword they're associated with.
Indent code inside of a code block to show ownership.

### Summary

Your goal was to write code that's easy to read and understand.

You used variable naming conventions to improve the readability of your code. Camel case helps you identify a local variable as opposed to other identifiers in your code. It also gives you a way to use multiple words that describe the purpose of a given variable to the reader. You used code comments to temporarily remove code that you wanted to rewrite before deleting. You also used code comments to add more meaningful explanations of the code's higher-level purpose in the system. Finally, you saw how the compiler doesn't care about whitespace in the code, so you used whitespace judiciously to help improve the readability of your code.

You learned that you write the code once, but read the code many times. Improving readability helps you and other developers maintain and support your code long term.

# 5. Guided project - Develop foreach and if-elseif-else structures to process array data in C#

### Learning objectives
In this module, you'll practice how to:

Use Visual Studio Code to develop a C# console application that uses foreach loops to access array data.
Use if statements to evaluate expressions and create code branches.

```
// To create new Console application
dotnet new console -o ./CsharpProjects/TestProject
// To build
dotnet build
// To run application
dotnet run
```







