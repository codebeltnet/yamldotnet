---
uid: Codebelt.Extensions.AspNetCore.Text.Yaml.ServiceCollectionExtensions
example:
- *content
---

This example demonstrates how to register minimal YAML formatting options in an ASP.NET Core application using dependency injection. It shows the setup workflow: creating a web application builder, registering YAML options through the `AddMinimalYamlOptions` method with custom sensitivity settings that control exception serialization detail levels, building the application, and defining routes. The observable outcome is that the application is configured to use YAML serialization with the specified exception sensitivity settings for request/response handling.

```csharp
using System.Threading.Tasks;
using Codebelt.Extensions.AspNetCore.Text.Yaml;
using Codebelt.Extensions.YamlDotNet.Formatters;
using Cuemon.Diagnostics;
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;

namespace ExampleNamespace;

class Program
{
    static async Task Main()
    {
        var builder = WebApplication.CreateBuilder();
        
        // Add YAML formatting with default options and exception response formatter
        builder.Services.AddMinimalYamlOptions(options =>
        {
            // Customize YAML serialization and exception sensitivity details
            options.SensitivityDetails = FaultSensitivityDetails.StackTrace | FaultSensitivityDetails.Data;
        });
        
        var app = builder.Build();
        
        app.MapGet("/", () => "YAML is now registered!");
        
        await app.RunAsync();
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="61ea1dd8c43514e2f411a0d7"><a href="~/run-actions/61ea1dd8c43514e2f411a0d7/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/61ea1dd8c43514e2f411a0d7/docker.ps1" data-transport="docker">View Docker Script</a><p>Starts the host with a timeout, performs the demonstrated action, and shuts down cleanly.</p></div>
<!-- docfx-run-actions:end -->
