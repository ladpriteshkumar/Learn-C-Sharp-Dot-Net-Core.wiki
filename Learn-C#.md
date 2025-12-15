[MicroSoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/)
# Getting Started With C#

**[What is C# ?](https://learn.microsoft.com/en-us/dotnet/csharp/)**

C# (pronounced C-sharp) is a modern, object-oriented programming language developed by Microsoft. It is widely used for building desktop applications, web applications, cloud services, and games (especially with Unity).


Getting Started to Learn C#,

You need to choose IDE to Start Learning C#, You can use Visual Studio, Visual Studio Code.

My favorite IDE is Visual studio to get started to learn C#.

DOWNLOAD Visual Studio from Microsoft official site.

# [How to check that .NET is already installed](https://learn.microsoft.com/en-us/dotnet/core/install/how-to-detect-installed-versions?pivots=os-windows)


# Create Console Application
To Start Learn c#, Let's Create console application using visual studio.

we can also create console application using `dotnet` command.


# Comments in C#
```csharp

// This line prints "Hello, World" 
Console.WriteLine("Hello, World");
/*
This
is 
Multi Line Comment
*/

```


# ImplicitUsings
```csharp
<ImplicitUsings>enable</ImplicitUsings>
```



# File-based apps
Beginning with `C# 14` and `.NET 10`, you can create file-based apps, which simplifies building and running `C#` programs. You use the `dotnet run` command to run a program contained in a single `*.cs` file. For example, if the following code is stored in a file named `hello-world.cs`, you can run it by typing `dotnet run hello-world.cs`