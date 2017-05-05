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



<pre class="csharp"><code class="csharp"><span class="keyword">namespace</span> LiterateProgramming
<span class="punctuation">{</span>
	<span class="keyword">using</span> System<span class="punctuation">;</span>
	<span class="keyword">using</span> System<span class="punctuation">.</span>Configuration<span class="punctuation">;</span>
	<span class="keyword">using</span> System<span class="punctuation">.</span>IO<span class="punctuation">;</span>
	<span class="keyword">using</span> System<span class="punctuation">.</span>Reflection<span class="punctuation">;</span>

</code></pre>

 

The main class imaginatively named as `Program`. 



<pre class="csharp"><code class="csharp">	<span class="keyword">class</span> Program
	<span class="punctuation">{</span>
		<span class="keyword">static</span> <span class="keyword">void</span> Main <span class="punctuation">(</span><span class="keyword">string</span><span class="punctuation">[</span><span class="punctuation">]</span> args<span class="punctuation">)</span>
		<span class="punctuation">{</span>

</code></pre>

 

## Command Line Parsing



First we create a command line parser that we got from the 

[NuGet](https://commandline.codeplex.com/) library. We configure the command line options 

to be case insensitive.



<pre class="csharp"><code class="csharp">			var cmdLineParser <span class="punctuation">=</span> <span class="keyword">new</span> CommandLine<span class="punctuation">.</span>Parser <span class="punctuation">(</span>settings <span class="punctuation">=&gt;</span>
			<span class="punctuation">{</span>
				settings<span class="punctuation">.</span>CaseSensitive <span class="punctuation">=</span> <span class="keyword">false</span><span class="punctuation">;</span>
				settings<span class="punctuation">.</span>HelpWriter <span class="punctuation">=</span> Console<span class="punctuation">.</span>Error<span class="punctuation">;</span>
			<span class="punctuation">}</span><span class="punctuation">)</span><span class="punctuation">;</span>

</code></pre>



Then we parse the command line options into an object that contains the settings. If the

parsing fails, the parser will output usage information automatically after which we terminate

the program.



<pre class="csharp"><code class="csharp">			var options <span class="punctuation">=</span> <span class="keyword">new</span> Options <span class="punctuation">(</span><span class="punctuation">)</span><span class="punctuation">;</span>
			<span class="keyword">if</span> <span class="punctuation">(</span><span class="punctuation">!</span>cmdLineParser<span class="punctuation">.</span>ParseArguments <span class="punctuation">(</span>args<span class="punctuation">,</span> options<span class="punctuation">)</span><span class="punctuation">)</span>
				<span class="keyword">return</span><span class="punctuation">;</span>

</code></pre>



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



<pre class="csharp"><code class="csharp">			<span class="keyword">if</span> <span class="punctuation">(</span>options<span class="punctuation">.</span>ConfigFolder <span class="punctuation">==</span> <span class="keyword">null</span><span class="punctuation">)</span>
				options<span class="punctuation">.</span>ConfigFolder <span class="punctuation">=</span> ConfigurationManager<span class="punctuation">.</span>AppSettings<span class="punctuation">[</span><span class="string">&quot;ConfigDir&quot;</span><span class="punctuation">]</span><span class="punctuation">;</span>

</code></pre>



We need to check if the setting for configuration directory is absolute path, and if it

is not, we will prepend the executable path to it to make it absolute. 



<pre class="csharp"><code class="csharp">			<span class="keyword">if</span> <span class="punctuation">(</span><span class="punctuation">!</span>Path<span class="punctuation">.</span>IsPathRooted <span class="punctuation">(</span>options<span class="punctuation">.</span>ConfigFolder<span class="punctuation">)</span><span class="punctuation">)</span>
			<span class="punctuation">{</span>
				var exePath <span class="punctuation">=</span> Path<span class="punctuation">.</span>GetDirectoryName <span class="punctuation">(</span>Assembly<span class="punctuation">.</span>GetEntryAssembly <span class="punctuation">(</span><span class="punctuation">)</span><span class="punctuation">.</span>Location<span class="punctuation">)</span><span class="punctuation">;</span>
				options<span class="punctuation">.</span>ConfigFolder <span class="punctuation">=</span> Path<span class="punctuation">.</span>Combine <span class="punctuation">(</span>exePath<span class="punctuation">,</span> options<span class="punctuation">.</span>ConfigFolder<span class="punctuation">)</span><span class="punctuation">;</span>
			<span class="punctuation">}</span>

</code></pre>



While we are at it, let's also check if the input folder is specified. If not, we will use

the current folder.



<pre class="csharp"><code class="csharp">			<span class="keyword">if</span> <span class="punctuation">(</span>options<span class="punctuation">.</span>InputFolder <span class="punctuation">==</span> <span class="keyword">null</span><span class="punctuation">)</span>
				options<span class="punctuation">.</span>InputFolder <span class="punctuation">=</span> Directory<span class="punctuation">.</span>GetCurrentDirectory <span class="punctuation">(</span><span class="punctuation">)</span><span class="punctuation">;</span>

</code></pre>



## Generating Documentation



Finally we create a [Weaver](Weaver.html) object and call its `Generate` method to generate 

the documentation according to the options. If an exception is thrown during the process,

its error message is outputted and the program is terminated.



<pre class="csharp"><code class="csharp">			<span class="keyword">try</span>
			<span class="punctuation">{</span>
				var weaver <span class="punctuation">=</span> <span class="keyword">new</span> Weaver <span class="punctuation">(</span>options<span class="punctuation">)</span><span class="punctuation">;</span>
				<span class="keyword">if</span> <span class="punctuation">(</span>options<span class="punctuation">.</span>Solution <span class="punctuation">!=</span> <span class="keyword">null</span><span class="punctuation">)</span>
					weaver<span class="punctuation">.</span>OpenSolution <span class="punctuation">(</span><span class="punctuation">)</span><span class="punctuation">;</span>
				<span class="keyword">else</span>
					weaver<span class="punctuation">.</span>GenerateFromFiles <span class="punctuation">(</span><span class="punctuation">)</span><span class="punctuation">;</span>

			<span class="punctuation">}</span>
			<span class="keyword">catch</span> <span class="punctuation">(</span>Exception e<span class="punctuation">)</span>
			<span class="punctuation">{</span>
				Console<span class="punctuation">.</span>WriteLine <span class="punctuation">(</span><span class="string">&quot;Fatal error in document generation:&quot;</span><span class="punctuation">)</span><span class="punctuation">;</span>
				Console<span class="punctuation">.</span>WriteLine <span class="punctuation">(</span>e<span class="punctuation">.</span>Message<span class="punctuation">)</span><span class="punctuation">;</span>
			<span class="punctuation">}</span>
		<span class="punctuation">}</span>
	<span class="punctuation">}</span>
<span class="punctuation">}</span>

</code></pre>



And that's it! If you want to know how the document generation actually works, jump to the 

documentation of the [Weaver](Weaver.html) class.



