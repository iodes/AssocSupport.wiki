## General Usage
This is the most basic usage.  
In this example, one extension is registered in one software.

```csharp
// Create new Software
var software = new Software
{
    Name = "My App",
    CompanyName = "My Company",
    Description = "Simple Description",
    Icon = "Logo.ico"
};

// Create File Extension Configuration
software.Identifiers.Add(new ProgrammaticID
{
    Type = new FileType
    {
        Extension = ".abc",
        ContentType = "application/abc",
        PerceivedType = PerceivedTypes.Application
    },
    Command = new ShellCommand
    {
        Path = "My App Path",
        Argument = "%1"
    },
    Description = "Simple File Description",
    Icon = "FileLogo.ico"
});

// Register to System
// This function must be called at the Administrator level.
AssociationUtility.Register(software);
```