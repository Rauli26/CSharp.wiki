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

## 2. Exercise - Implement the conditional operator
```
<evaluate this condition> ? <if condition is true, return this value> : <if condition is false, return this value>

//Example
int saleAmount = 1001;
int discount = saleAmount > 1000 ? 100 : 50;
Console.WriteLine(discount);
```
### Use the conditional operator inline
```
Console.WriteLine($"{(saleAmount > 1000 ? 100 : 50)}");
```

### Recap
You should remember the following facts about the conditional operator:

You can use the conditional operator to reduce the size of your code, but you should ensure that the resulting code is easily readable.
You can use the conditional operator when you need to return a value that's based on a binary condition. Your code will return the first option when the condition evaluates to true, and it will return the second option when the condition evaluates to false.

### Control variable scope and logic using code blocks in C#

#### Learning objectives
After you complete this module, you'll be able to:

Understand the impact of declaring and initializing variables inside and outside of code blocks
Remove code blocks in if statements to improve readability when there's only one line of code in the body of the code block
Describe the purpose and scoping hierarchy for namespaces, classes, and methods

#### Recap
Here are a few important things to remember about code blocks:

When you define a variable inside of a code block, its visibility is local to that code block and inaccessible outside of that code block.
To make a variable visible inside and outside of a code block, you must define the variable outside of the code block.
Don't forget to initialize any variables whose value is set in a code block, such as an if statement.

### Exercise - Remove code blocks from if statements
When implementing an if statement that includes a single-statement code block, Microsoft recommends that you consider these conventions:

- Never use single-line form (for example: if (flag) Console.WriteLine(flag);
- Using braces is always accepted, and required if any block of an if/else if/.../else compound statement uses braces or if a single statement body spans multiple lines.
- Braces may be omitted only if the body of every block associated with an if/else if/.../else compound statement is placed on a single line.

#### Recap
Here are a few important things to remember about if statement code blocks and readability:

- If you realize you have only one line of code listed within the code blocks of an if-elseif-else statement, you can remove the curly braces of the code block and white space. Microsoft recommends that curly braces be used consistently for all of the code blocks of an if-elseif-else statement (either present or removed consistently).
- Only remove the curly braces of a code block when it makes the code more readable. It's always acceptable to include curly braces.
- Only remove the line feed if it makes the code more readable. Microsoft suggests that your code will be more readable when each statement is placed on its own code line.

### Branch the flow of code using the switch-case construct in C#

#### Learning objectives
After you complete this module, you'll be able to:

Use the switch-case construct to match a variable or expression against several possible outcomes
Convert code that uses an if-elseif-else construct into a switch-case construct

#### The switch is best used when:

You have a single value (variable or expression) that you want to match against many possible values.
For any given match, you need to execute a couple of lines of code at most.

#### Recap
Here's the main takeaways you learned about the switch statement:

- Use the switch statement when you have one value with many possible matches, each match requiring a branch in your code logic.
- A single switch section containing code logic can be matched using one or more labels defined by the case keyword.
- Use the optional default keyword to create a label and a switch section that will be used when no other case labels match.

### 4. Iterate through a code block using for statement in C#
#### Learning objectives
After you complete this module, you'll be able to:

Use the for statement to loop through a block of code
Modify how the .NET Runtime executes the looping logic, changing the value of the iterator, the condition and the pattern

- Use the break keyword to break the iteration statement
```
for (int i = 0; i < 10; i++)
{
    Console.WriteLine(i);
    if (i == 7) break;
}
```
- We first saw the break keyword in the module "Branch the flow of code using the switch-case construct in C#". As it turns out, we can use the break keyword to exit out of iteration statements as well.

#### limitation of the foreach statement
```
string[] names = { "Alex", "Eddie", "David", "Michael" };
foreach (var name in names)
{
    // Can't do this:
    if (name == "David") name = "Sammy";
}
```
- you can't reassign the value of name because it is part of the foreach iteration's inner implementation.
#### Overcoming the limitation of the foreach statement using the for statement
```
string[] names = { "Alex", "Eddie", "David", "Michael" };
for (int i = 0; i < names.Length; i++)
    if (names[i] == "David") names[i] = "Sammy";

foreach (var name in names) Console.WriteLine(name);
```
#### Recap
Here are a few of the takeaways from this unit:

- The for iteration statement allows you to iterate through a block of code a specific number of times.
- The for iteration statement allows you to control every aspect of the iteration's mechanics by altering the three conditions inside the parenthesis: the initializer, condition, and iterator.
- It's common to use the for statement when you need to control how you want to iterate through each item in an array.
- If your code block has only one line of code, you can eliminate the curly braces and white space if you wish.

### 5. Add looping logic to your code using the do-while and while statements in C#
#### Learning objectives
After you complete this module, you'll be able to:

Write code that uses the do-while statement to iterate through a code block
Write code that uses the while statement to iterate through a code block
Use the continue statement to step directly to the Boolean evaluation

```
Random random = new Random();
int current = random.Next(1, 11);

do
{
    current = random.Next(1, 11);

    if (current >= 8) continue;

    Console.WriteLine(current);
} while (current != 7);
```
- The first thing that we do inside the code block is to assign a new random value to current. Next, we check to see if current is greater than or equal to 8. If this expression returns true, the continue key word will transfer control to the end of the code block and the while will evaluate (current != 7). So, the loop will continue to iterate as long as the value of current is not equal to 7.

- The key to this step of the exercise is the line of code containing the continue key word:

- Since our code that writes the value of current to the console is located after the if (current >= 8) continue;, our code ensures that a value of current that is greater than or equal to 8 will never be written to the output window.

#### Consider the difference between the continue and break statements.

- As you saw in this last step, the continue statement transfers execution to the end of the current iteration. This behavior is different than the behavior we saw with the break statement. The break statement terminates the iteration (or switch) and transfers control to the statement that follows the terminated statement. If there is no statement after the terminated statement, then control transfers to the end of the file or method.

#### Recap
There's a few important ideas you should take away from this unit:

The do-while statement iterates through a code block at least once, and may continue to iterate based on a Boolean expression. The evaluation of the Boolean expression usually depends on some value generated or retrieved inside of the code block.
The while statement evaluates a Boolean expression first, and continues to iterate through the code block as long as the Boolean expression evaluates to true.
The continue keyword to step immediately to the Boolean expression.
- The foreach is easy to implement when the number of array elements is unknown. The foreach is a good choice when the index number of the selected array element isn't important. The foreach may run faster when the selected item is used multiple times within the code block.

### 5. Guided project - Develop conditional branching and looping structures in C#

#### Contoso Pets application