# Introduction
DotLiquid is a .NET port of the popular [Ruby Liquid templating language](https://shopify.github.io/liquid/). It is a separate project that aims to
retain the same template syntax as the original, while using .NET coding conventions where possible. Refer to the official [Liquid Documentation](https://shopify.github.io/liquid/) for syntax.

Due to practical and historical considerations, there are differences between the .NET implementation and the official Ruby implementation. Since many of these differences can be dictated by development, it is important that designers communicate with developers to know what of the below applies.

* [Date Format](#date-format) - When using the `date` filter, DotLiquid supports both Ruby and .NET date format strings (but not both at the same time). By default, it will use .NET date format strings. .NET Format strings can be found at <http://msdn.microsoft.com/en-us/library/8kb3ddd4(v=vs.110).aspx>
* [Naming Convention](#naming-convention) - As this template syntax emulates the Ruby syntax, two conventions are included with this library. By default, filters and operators will use the snake_case naming convention of Ruby. Alternatively, developers can opt for PascalCase more familiar to the C# world.
* [Strict Liquid Syntax 2.1](#strict-liquid-syntax-21) - DotLiquid 2.1 attempts to align several filters with the Ruby counterparts. For backward compatibility reasons, this is not the default. If the project is still using DotLiquid 2.0 syntax, see Issue [#419](https://github.com/dotliquid/dotliquid/issues/419) for a list of differences in the filters `date`, `replace`, `replace_first`, `remove_first`, `capitalize` and math related filters.
* [Strict Liquid Syntax 2.2](#strict-liquid-syntax-22) - DotLiquid 2.2 continues the work aligning DotLiquid with its Ruby counterpart. See Issue [#432](https://github.com/dotliquid/dotliquid/issues/432) for a list of differences in `sort` and `capitalize` filters. There is also stricter parsing changes. Additionally, dictionary handling within for loops has changed - see Issue [#443](https://github.com/dotliquid/dotliquid/issues/443).
* [Unsupported Filters](#unsupported-filters) - We are aware of some filters not working at present. This includes, but is not limited to: `json` (Issue [#384](https://github.com/dotliquid/dotliquid/issues/384)), `echo` and `liquid` (Issue [#438](https://github.com/dotliquid/dotliquid/issues/438)), `slice` on arrays (Issue [#455](https://github.com/dotliquid/dotliquid/issues/455)). Please create an issue if you notice any other differences or gaps.

# Developers - Implementation
## Date Format
This can be changed by setting a configuration property:
```c#
    Liquid.UseRubyDateFormat = true;
```
## Naming Convention
To allow your designers to use PascalCase (e.g. `ReplaceFirst` instead of `replace_first` and `StartsWith` instead of `starts_with`) set `Template.NamingConvention = new CSharpNamingConvention();` before rendering.

## Strict Liquid Syntax 2.1
There are several ways to opt-in to the new DotLiquid 2.1 syntax:
1. Global - `Template.DefaultSyntaxCompatibilityLevel = SyntaxCompatibility.DotLiquid21;`
2. Instance - Construct a custom RenderParameters class, set SyntaxCompatibilityLevel, and pass to the Template.Render method. Example:
```c#
    var renderParameters = new RenderParameters(System.Globalization.CultureInfo.InvariantCulture) {
        SyntaxCompatibilityLevel = SyntaxCompatibility.DotLiquid21
    };
    Template.Parse(@"{{ 'disney land' | capitalize }}").Render(renderParameters);
```
3. Runtime - designers can mark template files explicitly to render with the latest syntax. This is set with `{% param syntax = 'DotLiquid21' %}`. See https://github.com/dotliquid/dotliquid/wiki/Runtime-Settings for more information.

## Strict Liquid Syntax 2.2
Render changes is similar to the above, using the flag `SyntaxCompatibility.DotLiquid22`. 

DotLiquid 2.2 introduces a new way to parse templates. Since `Parse` is called before `Render`, setting the `RenderParameters` will have no effect. Similarly, runtime parameters will have no effect on parse phase. Instead, `Parse` changes can be enabled globally as above or by calling `Template.Parse(string, SyntaxCompatibility)`

## Unsupported Filters
Extending DotLiquid is very easy. See <https://github.com/dotliquid/dotliquid/wiki/DotLiquid-for-Developers#create-your-own-filters> to implement any needed filters that are not provided out of the box. Example for JSON output (depends on Newtonsoft Json.NET)
```c#
    public static string Json(object input)
    {
        return Newtonsoft.Json.JsonConvert.SerializeObject(input);
    }
```
If you do create useful filters or tags, please consider creating a "pull request" to this repository (dotliquid/dotliquid). Refer to our [Contributing Guidelines](https://github.com/dotliquid/dotliquid/blob/master/contributing.md) for more information.
