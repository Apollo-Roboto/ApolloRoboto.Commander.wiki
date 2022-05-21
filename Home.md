This is still a work in progress.

Download on the [Nuget Gallery](https://www.nuget.org/packages/ARCommander/)

---

How to use:

```C#
using System;
using ARCommander;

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