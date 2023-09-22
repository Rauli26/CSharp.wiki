## Events
- Notification mechanism that depends on delegate
- Events are a special kind of multicast delegate that can only be invoked from within the class (or derived classes) or struct where they are declared (the publisher class).
- Events in C# are a mechanism for implementing the publisher-subscriber or observer design pattern. They allow one or more objects (subscribers or listeners) to be notified when a specific action or event occurs in another object (the publisher or sender). 

## Serialization and deserialization
- Serialization is the process of converting an object or data structure into a format suitable for storage or transmission, while deserialization is the process of converting it back to its original form using code or libraries provided by programming languages or frameworks.
```
// Serialization
MyObject obj = new MyObject();
string serializedData = JsonConvert.SerializeObject(obj); // Serialize to JSON

// Deserialization
MyObject deserializedObj = JsonConvert.DeserializeObject<MyObject>(serializedData); // Deserialize from JSON

```