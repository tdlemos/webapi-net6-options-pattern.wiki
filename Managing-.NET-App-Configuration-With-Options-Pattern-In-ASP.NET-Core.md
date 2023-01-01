This is how I manage application settings (appsettings.json) with Options Pattern in ASP.NET Core .NET6.

First, we must create the variables in appsettings.json we want to use in the application. In my case I created **MySettings** variables.

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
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
Then we create a class that matches exactly the variables in appsettings.json.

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
To handle this configuration we have to create a setup class using IConfigureOptions interface necessary for the implementation.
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
Then we have to configure the implementation to read and make options available to the App. To do that, we have to add the configuration line in **Program.cs** file.
```C#
builder.Services.ConfigureOptions<ApplicationOptionsSetup>();
```
The file Program.cs file looks like this:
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
Since I'm using minimal API, the controller is configured inside the Program.cs.
Notice I have created mysettings route with Get Http method. In this method I'm return the entire value of my settings.
Here is the result of our application:

![image](https://user-images.githubusercontent.com/63570884/210187854-dd3dbef6-f48d-4173-85af-9245d14da933.png)

