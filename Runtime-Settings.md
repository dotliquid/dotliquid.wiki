DotLiquid empowers the user of the library to define several settings that impact the expected template syntax and output. However, template writers may need to override a setting at runtime. The `param` tag enables them to do so.

`param` is a custom tag used within a template. It is applied to the context during rendering and will not modify any global settings. It does not impact parsing.

Usage: `{% param name = 'value' %}` where name is not case-sensitive.

## Culture
Specifies an alternative culture to be used for rendering.

- Equivalent global setting: `CultureInfo.CurrentCulture`
- Options: Any language tag, such as `en-US`, `en-GB`, `fr-FR`, `de-DE`, etc.
- Example: `{% param culture='fr-FR' %}`

## DateFormat
Switches the format of the date filter to [Ruby (strftime)](https://docs.ruby-lang.org/en/2.2.0/DateTime.html#method-i-strftime) or [.NET](https://docs.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings).

- Equivalent global setting: `Liquid.UseRubyDateFormat`
- Options: `ruby`, `dotnet`
- Example: `{% param date_format='ruby' %}` (underscore is optional)

## Syntax
Sets the supported syntax version, see [[DotLiquid Syntax Compatibility]] for more details.

- Equivalent global setting: `Template.DefaultSyntaxCompatibilityLevel`
- Options: `DotLiquid20`, `DotLiquid21`, etc.
- Example: `{% param syntax='DotLiquid21' %}`

## Using
Enables usage of an additional filter category, see [[Additional Filters]] for more details.

- Equivalent global setting: `Template.RegisterFilter`
- Options: see [[Additional Filters#Filters]]
- Example: `{%param using = 'ShopifyFilters'%}`
