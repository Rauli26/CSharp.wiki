## 1. Evaluate Boolean expressions to make decisions in C#

### Learning objectives
After you complete this module, you'll be able to:

Use operators to create Boolean expressions that test for comparison and equality
Use built-in methods to the string class to perform better evaluations on strings
Use the negation operator to test for the opposite of a given condition
Use the conditional operator to perform an inline evaluation

- Random class to generate a random number.

### Exercise - Evaluate an expression

### Methods that return a Boolean value
- Some data types have methods that perform helpful utility tasks. The String data type has many of these. Several return a Boolean value including  
- Contains(), StartsWith(), and EndsWith(). 

### logical negation
- The term "Logical Negation" refers to the ! operator. 
```
// These two lines of code will create the same output

Console.WriteLine(pangram.Contains("fox") == false);
Console.WriteLine(!pangram.Contains("fox"));
```
### Recap
Here's the main takeaways you learned about evaluating Boolean expressions so far:

There are many different kinds of expressions that evaluate to either true or false.
Evaluate equality using the == operator.
Evaluating equality of strings requires you to consider the possibility that the strings have different case and leading or trailing spaces. Depending on your situation, use the ToLower() or ToUpper() helper methods, and the Trim() helper method to improve the likelihood that two strings are equal.
Evaluate inequality using the != operator.
Evaluate greater than, less than and similar operations using comparison operators like >, <, >=, and <=.
If a method returns a bool, it can be used as a Boolean expression.
Use the logical negation operator ! to evaluate the opposite of a given expression.