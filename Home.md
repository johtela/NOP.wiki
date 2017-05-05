---

Previous: Options.html

Next: BlockList.html

---

# Main Program



The main program is quite simple. It just checks the command line arguments and calls the 

[Weaver](Weaver.html) class that does the actual work.



## Dependencies



There are no special dependencies in the main program. All the referenced namespaces are

in the standard .NET libraries.



``` csharp

namespace LiterateProgramming
{
	using System;
	using System.Configuration;
	using System.IO;
	using System.Reflection;

```

 

The main class imaginatively named as `Program`. 



``` csharp

	class Program
	{
		static void Main (string[] args)
		{

```

 

## Command Line Parsing



First we create a command line parser that we got from the 

[NuGet](https://commandline.codeplex.com/) library. We configure the command line options 

to be case insensitive.



``` csharp

			var cmdLineParser = new CommandLine.Parser (settings =>
			{
				settings.CaseSensitive = false;
				settings.HelpWriter = Console.Error;
			});

```



Then we parse the command line options into an object that contains the settings. If the

parsing fails, the parser will output usage information automatically after which we terminate

the program.



``` csharp

			var options = new Options ();
			if (!cmdLineParser.ParseArguments (args, options))
				return;

```



## Configuration Directory



The configuration directory contains the auxiliary files needed by the generated HTML files:

the style sheets and files required by the [Prism](http://prismjs.com/) syntax highlighter. 

If you like, you can change these files freely; for example, to use another style sheet, or 

to configure Prism to use another color scheme. Just copy your files over the existing ones.



Another option is to have multiple configuration directories. You can switch between the 

configurations by changing the ConfigDir setting in the `app.config` file. By default the 

auxiliary files reside in the `Html` directory under the executable directory.



``` xml

	<appSettings>

		<add key="ConfigDir" value="Html"/>

	</appSettings>

```



The command line option `--config`, if given, overrides the folder defined in the 

`app.config`.



``` csharp

			if (options.ConfigFolder == null)
				options.ConfigFolder = ConfigurationManager.AppSettings["ConfigDir"];

```



We need to check if the setting for configuration directory is absolute path, and if it

is not, we will prepend the executable path to it to make it absolute. 



``` csharp

			if (!Path.IsPathRooted (options.ConfigFolder))
			{
				var exePath = Path.GetDirectoryName (Assembly.GetEntryAssembly ().Location);
				options.ConfigFolder = Path.Combine (exePath, options.ConfigFolder);
			}

```



While we are at it, let's also check if the input folder is specified. If not, we will use

the current folder.



``` csharp

			if (options.InputFolder == null)
				options.InputFolder = Directory.GetCurrentDirectory ();

```



## Generating Documentation



Finally we create a [Weaver](Weaver.html) object and call its `Generate` method to generate 

the documentation according to the options. If an exception is thrown during the process,

its error message is outputted and the program is terminated.



``` csharp

			try
			{
				var weaver = new Weaver (options);
				if (options.Solution != null)
					weaver.OpenSolution ();
				else
					weaver.GenerateFromFiles ();

			}
			catch (Exception e)
			{
				Console.WriteLine ("Fatal error in document generation:");
				Console.WriteLine (e.Message);
			}
		}
	}
}

```



And that's it! If you want to know how the document generation actually works, jump to the 

documentation of the [Weaver](Weaver.html) class.



