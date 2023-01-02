This is how I manage application settings (appsettings.json) with Options Pattern in ASP.NET Core .NET6.

First, we must create the variables inside appsettings.json file we want to use in the application. In my case I created **MySettings** variables.

**[appsettings.json]**
```json
{
  "MySettings": {
    "Name": "John",
    "LastName": "Lenon",
    "Action": {
      "Attribute": "Type",
      "Value": "Singer"
    }
  }
}
```
Then we have to create a class that matches exactly the same properties name and types as the variables in **appsettings.json**.

**[MySettings.cs]**
```C#
namespace webapi_net6_options_pattern;

public class MySettings
{
    public string Name { get; set; }
    public string LastName { get; set; }
    public Action Action { get; set; }

}
public class Action {
  public string Attribute { get; set; }
  public string Value { get; set; }
}
```
To handle this configuration we have to create a setup class using _**IConfigureOptions**_ interface necessary for the implementation.

**[ApplicationOptionsSetup.cs]**
```C#
using Microsoft.Extensions.Options;

namespace webapi_net6_options_pattern;

public class ApplicationOptionsSetup : IConfigureOptions<MySettings>
{
    private readonly IConfiguration _configuration;

    public ApplicationOptionsSetup(IConfiguration configuration)
    {
        _configuration = configuration;
    }

    public void Configure(MySettings options)
    {
        _configuration.GetSection(nameof(MySettings))
            .Bind(options);
    }
}
```
Then we have to configure _**ApplicationOptionsSetup**_ class into configuration operions in **Program.cs** file.
```C#
builder.Services.ConfigureOptions<ApplicationOptionsSetup>();
```

The file Program.cs file looks like this:

**[Program.cs]**
```C#
using Microsoft.Extensions.Options;
using webapi_net6_options_pattern;

var builder = WebApplication.CreateBuilder(args);

builder.Services.ConfigureOptions<ApplicationOptionsSetup>();

var app = builder.Build();

app.UseHttpsRedirection();

app.MapGet("/mysettings", (IOptions<MySettings> options) =>
{
    var response = new
    {
        options.Value
    };

    return Results.Ok(response);
});

app.Run();
```

To use the configuration options in the app we have to add ```IOptions<MySettings>``` in the constructor so it passes the class and the values by dependency injection.

In this case I'm using minimal API and the controller is configured inside the **Program.cs** too. The route created in the app is a get method named **_mysettings_**.


Here is the result of our application:

![image](https://user-images.githubusercontent.com/63570884/210187854-dd3dbef6-f48d-4173-85af-9245d14da933.png)


