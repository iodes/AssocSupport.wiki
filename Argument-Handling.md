## Basic Handling
The Argument passed at runtime with the associated extension is determined by the ShellCommand.

```csharp
// "&1" indicates the path of the executed file.
new ShellCommand
{
    Path = "My App Path",
    Argument = "%1"
}
```

Arguments can be handled at the program's main entry point.
```csharp
static void Main(string[] args)
{
    foreach (var arg in args)
    {
        Console.WriteLine(arg);
    }
}
```