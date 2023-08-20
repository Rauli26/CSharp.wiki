# 1. Write your first C# code
- Write your first lines of C# code.
- Use two different techniques to print a message as output.
- Diagnose errors when code is incorrect.
- Identify different C# syntax elements like operators, classes, and methods. 

## First line of code
```cs
Console.WriteLine("Hello world");
```
- literal string - When the phrase is surrounded by double-quotation marks in your C# code, it's called a literal string.

# 2. Store and retrieve data using literal and variable values in C#
- Create literal values for five basic data types
- Declare and initialize variables
- Retrieve and set values in variables
- Allow the compiler to determine the data type for your variable when initializing

## Exercise - Print literal values
- char literal - Single quotes create a character literal
 ```
Console.WriteLine('b');
```
### int literals - 123
### floating-point literals - C# supports three data types to represent decimal numbers: float, double, and decimal
Float Type    Precision
----------------------------
float         ~6-9 digits
double        ~15-17 digits
decimal        28-29 digits
 literal suffix for a float - F or f
```
Console.Write(0.25F);
```
- double literal when a decimal number is entered without a literal suffix.
Console.Write(0.25045);
- decimal literal - To create a decimal literal, append the letter m or M after the number.
### Boolean literals 
- If you wanted to print a value representing either true or false, you could use a bool literal.
### Recap
The main takeaway is that there are many data types, but you'll focus on just a few for now:

- string for words, phrases, or any alphanumeric data for presentation, not calculation
- char for a single alphanumeric character
- int for a whole number
- decimal for a number with a fractional component
- bool for a true/false value

## Declare variables
- Variables are temporary values you store in the computer's memory.
- Before you can use a variable, you have to declare it.
- To declare a variable, you first select a data type for the kind of data you want to store, and then give the variable a name that follows the rules.
## Exercise - Setting and getting values from variables
- To avoid the possibility of an unassigned local variable, it is recommended that you set the value as soon as possible after you declare it.
- You must assign (set) a value to a variable before you can retrieve (get) a value from a variable.
- You can initialize a variable by assigning a value to the variable at the point of declaration.
- Assignment happens from right to left.
- You use a single equals character as the assignment operator.
- To retrieve the value from the variable, you merely use the variable's name.

## Declare implicitly typed local variables

- An implicitly typed local variable is created by using the var keyword followed by a variable initialization. 
```JSX
var firstName = "Rauli";
```
- The var keyword tells the C# compiler that the data type is implied by the assigned value.
- ***Variables using the var keyword must be initialized***
- The var keyword tells the compiler to infer the data type of the variable based on the value it is initialized to.
- You'll likely see the var keyword as you read other people's code; however, you should use the data type when possible.

## 3. Perform basic string formatting in C#

### Learning objectives
After you complete this module, you'll be able to:

Create string data containing tabs, new lines, and other special characters
Create string data containing Unicode characters
Combine string data into a new string value via concatenation
Combine string data into a new string value via interpolation

### Character escape sequences
- An escape character sequence is an instruction to the runtime to insert a special character that will affect the output of your string.
- escape character sequence begins with a backslash \ followed by the character you're escaping. 
- For example, the \n sequence will add a new line, and a \t sequence will add a tab.

```JSX
Console.WriteLine("Hello\nWorld!");
Console.WriteLine("Hello\tWorld!");
```

## Escape sequences scenarios

- What if you need to insert a double-quotation mark in a literal string?
- Ans -> To handle that situation, use the \" escape sequence:
```JSX
Console.Write("Hello \"World\"!")
```
- What if you need to use the backslash For eg to display a file path?
Console.WriteLine("c:\source\repos");  // Error Unrecognized escape sequence
C# reserves the backslash for escape sequences,
- Ans -> use the \\ to display a single backslash.

## Verbatim string literal -> @
- A verbatim string literal will keep all whitespace and characters without the need to escape the backslash. 
- To create a verbatim string, use the @ directive before the literal string.

```JSX
Console.WriteLine(@" c:\source\repos
        (this is where your code goes)");
//Output
c:\source\repos    
        (this is where your code goes)
```

## Unicode escape characters
- You can also add encoded characters in literal strings using the \u escape sequence, then a four-character code representing some character in Unicode (UTF-16).

```JSx
Console.WriteLine("\u3053\u3093\u306B\u3061\u306F World!");
```
## Recap
Here's what you've learned about formatting literal strings so far:

- Use character escape sequences when you need to insert a special character into a literal string, like a tab \t, new line \n, or a double quotation mark \".
- Use an escape character for the backslash \\ when you need to use a backslash in all other scenarios.
- Use the @ directive to create a verbatim string literal that keeps all whitespace formatting and backslash characters in a string.
- Use the \u plus a four-character code to represent Unicode characters (UTF-16) in a string.
- Unicode characters may not print correctly depending on the application.

## string concatenation
- simply combining two or more string values into a new string

### 6 methods for string concatenation 
- using + operator, 
- using interpolation, 
- using format(), 
- join(), 
- concatenate() methods, and 
- using StringBuilder. Append() method.

 a) using + operator

```JSX
string firstName = "Rauli";
string message = "Hello " + firstName;
Console.WriteLine(message);
```
b) using interpolation
String interpolation combines multiple values into a single literal string by using a "template" and one or more interpolation expressions. 
- An interpolation expression is a variable surrounded by an opening and closing curly brace symbol { }. 
- The literal string becomes a template when it's prefixed by the $ character.

```JSX
string firstName = "Rauli";
string lastName = "Kumari";
Console.WriteLine($"Hello {firstName} {lastName}");
```
## Combine verbatim literals and string interpolation
```JSX
//In this example, the $ symbol allows you to reference the projectName variable inside the brackets, 
//while the @ symbol allows you to use the unescaped \ character.
string projectName = ".NET";
Console.WriteLine($@"c:/{projectName}/Data");
```

