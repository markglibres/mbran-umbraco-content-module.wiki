
Auto-wire to view:

Model.Content.Modules => a nested content data type

```csharp
@foreach (var module in Model.Content.Modules)
{
    @Html.Module(module)
}
````

The plugin will search for view paths at these locations on the order specified:

```csharp
1. "~/Views/{docType}/{moduleName}/{moduleName}.cshtml"
2. "~/Views/Modules/{moduleName}/{moduleName}.cshtml"
3. "~/Views/Modules/{moduleName}.cshtml"
````

Where:
* {docType} => current page doc type
* {moduleName} => the module doc type


