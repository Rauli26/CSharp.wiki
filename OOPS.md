### OOPS
- Object-Oriented Programming (OOP) is a programming paradigm that uses objects, classes, and the relationships between them to design and structure software.

### Classes
- A class is blueprint or template for creating objects. 
- It defines the structure and behavior that objects of the class will have. 
### Object 
- Instance of a class.
- It represent a specific entity with attribute(data) and method(function) that can operate on data.
### Encapsulation 
- Encapsulation is the concept of bundling data (attributes or properties) and the methods (functions) that operate on that data into a single unit called a class.
- It also involves controlling access to the data by using access modifiers (e.g., public, private, protected) to restrict direct access to internal data.
- In practice, that usually means: make fields private, and expose them (if needed) through public properties or methods — often with validation or logic.
### Inheritance
- Inheritance is the mechanism that allows class(called subclass or derived class) to inherit properties and behavior from another class (called superclass or base class).
- It promotes code reuse and creation of a hierarchy of classes.
- This creates an “is-a” relationship: the derived class is a type of the base class. So anywhere a base-class object is expected, a derived-class object can be used. 
- C# supports single-inheritance between classes (a class can directly inherit from only one base class).
- But you can build multi-level inheritance (A → B → C) or hierarchical inheritance (one base class with many derived classes).
#### Method Overriding
- By default, methods in C# are not overrideable. To allow a derived class to change a method’s behavior, the method in the base class must be marked virtual (or abstract).
- In the derived class, you use the override keyword to provide a new implementation for that method.
##### runtime polymorphism
- When you call the method on a base-class reference but referencing a derived-class object, the derived class’s version (the override) runs. This is a key aspect of runtime polymorphism (dynamic dispatch).

### Polymorphism 
- Polymorphism means "many forms." It allows objects of different classes to be treated as objects of a common base class.
- Polymorphism enables method overriding, where a subclass can provide a specific implementation of a method defined in its superclass.
- In C#, polymorphism is broadly categorized into two types: compile-time (static) polymorphism and runtime (dynamic) polymorphism. 
- The benefit: code that is more flexible, extensible, and maintainable. You can write generic code that works with different types of objects, without knowing exact types in advance.
#### 1. Compile-Time Polymorphism (Method Overloading / Operator Overloading) 
- Example: having multiple methods with same name but different parameters.
#### Runtime Polymorphism (Method Overriding / Dynamic Dispatch)
- Runtime polymorphism, also called dynamic polymorphism, is when the decision of which implementation of a method to call is made at runtime, based on the actual type of the object — not just the compile-time (reference) type.

### How abstract, virtual, and override interplay in C#
- A method marked abstract means: “there is no implementation here — derived (non-abstract) classes must provide one.
- An abstract method is implicitly virtual: derived classes override it in order to supply a concrete implementation
- A method marked virtual means: “I have a default implementation here — but derived classes are allowed (but not required) to override it.
- In a derived class, when you implement/override a method from the base class (whether that base method was abstract or virtual), you use the override keyword.
- Why both exist and how they complement each other

abstract = “no default; you must implement.”

virtual = “here’s a default; override if needed.”

override = how derived classes supply a new implementation for either abstract or virtual members.

### Abstraction
- Abstraction is the process of simplifying complex reality by modeling the classes based on essential properties and behavior relevant to the problem while ignoring irrelevant details. 
- It involves defining interfaces or abstract classes that specify a contract without providing a complete implementation.
### Association 
- Association represent relationship between two or more classes.
- It indicate object of one class is connected or associated with object of another class.
- Association can be one to one, one to many, many to many.
### Composition
- Composition is stronger form of association where one class is composed of one or more object of another class.
- It implies whole part relationship
- For example a Car class will be composed of Engine, wheel and transmission.
### Aggregation
- Aggregation is type of relationship where one class is composed of one or more object of class, but the object can exist independently.
- It implies has a relationship rather than a "part-of relationship"      


 