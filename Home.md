⚠ **This command line interface is still a work in progress.** ⚠

Download on the [Nuget Gallery](https://www.nuget.org/packages/ARCommander/)

---

# How to use:

```C#
using System;
using ApolloRoboto.Commander;

namespace App
{
	class RootCommand
	{
		[Parameter("output", 'o', Help="Output format")]
		public SupportedOutput Output = SupportedOutput.JSON;
	
		[Positional("path", 0, Required=true)]
		public string Path;
	}
	
	enum SupportedOutput
	{
		JSON, CSV, XML, YAML
	}

	class Program
	{
		static void Main(string[] args)
		{
			var cmd = new Commander<RootCommand>();
			RootCommand options = cmd.Parse(args);
			Console.WriteLine($"Path is {options.Path}, Output is {options.Output}");
		}
	}
}
```

```powershell
app ./out.xml --output xml
```

# Supported types
- String
- Boolean
- Char
- Decimal
- Double
- Single *(float)*
- Byte
- DateTime
- Int16 *(short)*
- Int32 *(int, enum)*
- Int64 *(long)*
- UInt16 *(ushort)*
- UInt32 *(uint)*
- UInt64 *(ulong)*

# Parameters

A parameter is represented in the command line with hyphens (`-` or `--`) followed by the argument's name

For example: `app --output xml`, where `output` is the argument name and `xml` the value. The shortcut `-o` can also be used instead.
```c#
[Parameter("output", 'o', Help="Output format")]
public SupportedOutput Output = SupportedOutput.JSON;
```

# Positionals

A poistional is an argument at position.

For example: `app ./out.xml`, where `./out.xml` is at position zero.
```c#
[Positional("path", 0, Required=true)]
public string Path;
```