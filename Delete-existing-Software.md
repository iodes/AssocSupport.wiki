## Software Delete
You can simply delete the registered software like this.  

```csharp
// This function must be called at the Administrator level.
// False is returned if it does not exist or an error occurs.
if(AssociationUtility.Unregister("Name", "CompanyName"))
{
    Console.WriteLine("Success!");
}
else
{
    Console.WriteLine("Failed!");
}
```

When you unregister the software, all extensions registered under the software are deleted.  