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

## Multiple Identifiers
If you need to register multiple extensions in one software,  
You can set icons and commands for each extension like this.

```csharp
// Identifier for MP3
software.Identifiers.Add(new ProgrammaticID
{
    Type = new FileType
    {
        Extension = ".mp3",
        ContentType = "audio/mpeg",
        PerceivedType = PerceivedTypes.Audio
    },
    Command = new ShellCommand
    {
        Path = "My App Path",
        Argument = "%1 -MP3"
    },
    Description = "MP3 Audio",
    Icon = "MP3.ico"
});

// Identifier for WAV
software.Identifiers.Add(new ProgrammaticID
{
    Type = new FileType
    {
        Extension = ".wav",
        ContentType = "audio/wav",
        PerceivedType = PerceivedTypes.Audio
    },
    Command = new ShellCommand
    {
        Path = "My App Path",
        Argument = "%1 -WAV"
    },
    Description = "WAV Audio",
    Icon = "WAV.ico"
});
```