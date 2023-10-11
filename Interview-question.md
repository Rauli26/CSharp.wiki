### null! 
-This is called Null forgiving operator It is equivalent to Database not null 
Eg public string FirstName { get; set; } = null!;
### property as nullable 
public string? FirstName { get; set; }
### Boxing unboxing
- Boxing is the process of converting a value type (e.g., int) into a reference type (e.g., object), while unboxing is the reverse process of converting a reference type back into a value type
### constructor destructor
-A constructor is a method used to initialize an object in object-oriented programming, while a destructor is a method used to clean up resources or perform final actions before an object is destroyed or goes out of scope
### Polymorphism
- Polymorphism means "many forms", and it occurs when we have many classes that are related to each other by inheritance.
There are two types of polymorphism in C#:

Static / Compile Time Polymorphism -> overloading (method overloading and operator overloading)
Dynamic / Runtime Polymorphism -> overriding (virtual/ overriding method)

### Operator overloading
Operator overloading is basically the mechanism of providing a special meaning to an ideal C# operator w.r.t. a user-defined data type such as structures or classes.

### Inheritance
Inheritance allows a new class (subclass or derived class) to inherit attributes and behaviors (properties and methods) from an existing class (superclass or base class), promoting code reuse and hierarchy.
### using keyword
-"using" keyword is used to import namespaces or manage resources, ensuring proper disposal or release when done.
### SOAP (Simple Object Access Protocol)
SOAP is an XML-based messaging protocol for exchanging structured data in a platform-independent and language-neutral manner, often used for web services communication.
### Middleware
- piece of software that can handle a http request or response.
- A given middleware component has a very specific purpose for eg a middleware component to authenticate user, another middleware for error handling, other for serving static files.  
### short-circuiting or terminate the request pipeline
- Generally, each middleware may handle the incoming requests and passes execution to the next middleware for further processing. But a middleware component can decide not to call the next piece of middleware in the pipeline. This is called short-circuiting or terminate the request pipeline.
### SOLID Principle
### Design Pattern
### Can web API have method overloading 
- Web APIs, like those built with RESTful principles, do not support method overloading in the same way that programming languages do. In traditional programming languages, method overloading allows you to define multiple methods in a class with the same name but different parameter lists, and the appropriate method is called based on the number or types of arguments passed.

- In the context of HTTP-based Web APIs, however, endpoints are typically identified by their HTTP method (e.g., GET, POST, PUT, DELETE) and the URL. The HTTP method and the URL uniquely identify a resource and its associated action. Therefore, you don't have the same method overloading capability as in programming languages.

### Code review
Follow a Checklist:
Create a checklist of items to review. This can include style guidelines, best practices, and project-specific rules. Common checklist items include:
Code formatting
Variable and function naming
Comments and documentation
Code structure and organization
Error handling and edge cases
Code efficiency and performance
Security considerations
