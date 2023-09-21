## Delegates Basics
- A delegate is a type safe function pointer. That is, they hold reference(Pointer) to a function. 
- A delegates is a type safe function pointer -> Meaning a delegate point to a function and when we invoke this delegate the function will be invoked.
- The signature of the delegate must match the signature of the function, the delegate points to, otherwise you get a compiler error. This is the reason delegates are called as type safe function pointers.
- Q Why you have create a delegate, make it point to a function and then invoked that delegate, why can't you call function directly?
Ans - To get flexibility with this approach
- delegate syntax is same as method syntax with delegate keyword. A method will have a return type, name of the method and parameters.
- delegate as similar signature as method.

```
using System;


// Delegate Declaration. 
public delegate void HelloFunctionDelegate(string Message);


class Pragim
{
    public static void Main()
    {
        // Create the instance of the delegate and pass in the function
        // name as the parameter to the constructor. The passed in
        // function signature must match the signature of the delegate
        HelloFunctionDelegate del = new HelloFunctionDelegate(Hello);
        // Invoke the delegate, which will invoke the method
        del("Hello from Delegte");
    }


    public static void Hello(string strMessge)
    {
        Console.WriteLine(strMessge);
    }
}
```

### step 1 Create a delegate
```
//delegate
public delegate void HelloFunctionDelegate(string Message);
//method
 public static void Hello(string strMessge)
    {
        Console.WriteLine(strMessge);
    }
```
### step 2 point delegate to a function
- Create an instance of delegate(this is where a delegate is similar to a class)
- And to the constructor of this delegate, pass in the name of the function to which you want this delegate to point to 
```
// Create the instance of the delegate and pass in the function name as the parameter to the constructor. The passed in function signature must match the signature of the delegate
HelloFunctionDelegate del = new HelloFunctionDelegate(Hello);
// Invoke the delegate, which will invoke the method
    del("Hello from Delegte");

### Type safe delegate means
- signature of the delegate should match signature of the function to which is point to. If signature of the method doesn't match then will get compiler error.

## Delegate Usage
- If you want to pass method as an parameter to another method. use delegate.
- Delegates are extensively used by framework developers.
- For ex if you have a Employee class with PromoteEmployee method -> method is implemented on basis of experience, and tomorrow someone want to implement that on the basis of salary, they will have to modify the class which we don't want so in this case using delegate will be useful. 
- If you want to pass function as a parameter think of delegate.

## Lambda expression is based on delegate
- So in place of doing all the things in your main method for delegate replace that with Lambda expression
- You can use inline lambda expression instead of creating a delegate, a function and then make a delegate point to a function.

## Multicast in delegates
- A multicast delegate is a delegate that has reference to more than one function. When you invoke a multicast delegate, all the function that delegate pointing to get invoked.
- a delegate pointing to more than one function is called multicast delegate
```
public delegate void SampleDelegate();
SampleDelegate sd = del1, del2, del3, del4;
del1 = new SampleDelegate(Method1);
del2 = new SampleDelegate(Method2);
del3 = new SampleDelegate(Method3);
del4 = del1 + del2 + del3;
del4();
``` 

