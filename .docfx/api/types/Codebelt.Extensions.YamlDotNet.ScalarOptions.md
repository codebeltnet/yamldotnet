---
uid: Codebelt.Extensions.YamlDotNet.ScalarOptions
example:
- *content
---

The following example demonstrates how to use `ScalarOptions` to control scalar value formatting (style, quoting) when writing YAML output.

```csharp
using System;
using System.IO;
using Codebelt.Extensions.YamlDotNet;
using YamlDotNet.Core;
using YamlDotNet.Core.Events;
using YamlDotNet.Serialization;

namespace ExampleNamespace;

class Program
{
    static void Main()
    {
        var stringWriter = new StringWriter();
        var emitter = new Emitter(stringWriter);
        
        // Create scalar options for different formatting styles
        var literalStyle = new ScalarOptions
        {
            Style = ScalarStyle.Literal,
            IsKey = false
        };
        
        var quotedStyle = new ScalarOptions
        {
            Style = ScalarStyle.DoubleQuoted,
            IsPlainImplicit = false,
            IsKey = false
        };
        
        emitter.Emit(new StreamStart());
        emitter.Emit(new DocumentStart());
        emitter.WriteStartObject();
        
        // Write value with literal style (preserves newlines and formatting)
        emitter.WritePropertyName("description");
        emitter.WriteValue(
            "This is a multi-line\ndescription that uses\nliteral style",
            o => o.Style = ScalarStyle.Literal
        );
        
        // Write value with quoted style
        emitter.WritePropertyName("code");
        emitter.WriteValue("special!chars@here", o => o.Style = ScalarStyle.DoubleQuoted);
        
        emitter.WriteEndObject();
        emitter.Emit(new DocumentEnd(true));
        emitter.Emit(new StreamEnd());
        
        var yaml = stringWriter.ToString();
        Console.WriteLine(yaml);
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="3c10f53d511af61183ed868d"><a href="~/run-actions/3c10f53d511af61183ed868d/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/3c10f53d511af61183ed868d/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
