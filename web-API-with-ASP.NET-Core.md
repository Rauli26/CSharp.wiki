### Create a web API with ASP.NET Core controllers
https://learn.microsoft.com/en-us/training/modules/build-web-api-aspnet-core/

### REST in ASP.NET Core
- API clients communicate with the server over HTTP, and the two exchange information by using a data format such as JSON or XML.
- APIs are often used in single-page applications (SPAs) that perform most of the user-interface logic in a web browser. 

### REST: A common pattern for building APIs with HTTP
REST requests are made over HTTP.

GET: Retrieve data from the web service.
POST: Create a new item of data on the web service.
PUT: Update an item of data on the web service.
PATCH: Update an item of data on the web service by describing a set of instructions about how the item should be modified. The sample application in this module doesn't use this verb.
DELETE: Delete an item of data on the web service.

- Web service APIs that adhere to REST are called RESTful APIs. 
-They're defined through:

A base URI.
HTTP methods, such as GET, POST, PUT, PATCH, or DELETE.
A media type for the data, such as JavaScript Object Notation (JSON) or XML.

### Testing web APIs by using the .NET HTTP REPL
- REPL(read-evaluate-print loop)
-  It's a simple and popular way to build interactive command-line environments.

### To create Web API project
- File -> Open Folder -> Create a project folder -> Choose Select Folder
- run the command to create Web API -> dotnet new webapi -f net6.0
- Web API projects are secured with https by default. If you have problems, [configure the ASP.NET Core HTTPS development certificate](https://learn.microsoft.com/en-us/aspnet/core/security/enforcing-ssl#trust-the-aspnet-core-https-development-certificate-on-windows-and-macos).

- To run the project -> dotnet run 
- Open a web browser and go to: https://localhost:{PORT}/weatherforecast

### installs the .NET HTTP REPL 
- command-line tool that you use to make HTTP requests to the web API.
- dotnet tool install -g Microsoft.dotnet-httprepl

### Connect to the web API by running the following command
- httprepl https://localhost:{PORT}
- connect https://localhost:{PORT} -> Run this command anytime if HttpRepl is running.