# Black Iris
## Introduction
### Vision
Black Iris is being developed to simplify the creation of console applications. A lot of parsing needs to be done on the args array that is passed in from the command line. Black Iris is an attempt to make retrieving these commands and their settings as an entry point into console applications a little easier.

### Platform and Code-base
Developed in C# and targets the Windows operating system platform.

### Objective(s)
There could be other utilities out there that do the same thing, or perhaps I've missed a trick. In any event, the project serves as an exploratory path for me with regards to attribute, reflection, and generics -based programming.

### Status
Black Iris is currently under initial development. The utility does not have any version tags as of yet since it is not currently functional or deploy-able. Check back for updates regarding functional status in the near future.

### Basic Idea

	// Create a Command-line contract with an operation verb
	[CommandlineContract("gen,generate")]
	public class NxtGen_Generate
	{
		[FlagSwitch("-s")]
		public bool SaveToFile { get; set; }

		[KeyValueSwitch("-blu", ExpectedType = typeof(string))]
		public string BlueprintFile { get; set; }

		[KeyValueSwitch("-src", ExpectedType = typeof(string))]
		public string SourceFile { get; set; }
	}


