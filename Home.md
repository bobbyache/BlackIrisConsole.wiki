# Black Iris
## Introduction

### Status
**Black Iris is in the initial development stage.** The utility does not have any version tags since it is not currently functional or deploy-able. Check back for updates regarding functional status in the near future.

To view current documentation, browse to the [documentation](https://github.com/bobbyache/BlackIrisConsole/wiki/Black-Iris-Documentation).

***

### Vision
Black Iris is being developed to simplify the creation of console applications. A lot of parsing needs to be done on the args array that is passed in from the command line. Black Iris is an attempt to make retrieving these commands and their settings as an entry point into console applications a little easier.

### Platform and Code-base
Developed in C# and targets the Windows operating system.

### Objective(s)
There could be other utilities out there that do the same thing. In any event, the project currently serves as an exploratory path to attribute, reflection, and generics -based programming.

***

### Basic Idea

Lets assume we have a command-line utility that needs to respond to commands like this:

	gen.exe gen -blu blueprint.blu -src data.dat  -i -s
	gen.exe gen -blu "C:\blueprints\blueprint.blu" -src "C:\blueprints\data.dat" -i -s
	gen.exe gen -blu"C:\blueprints\blueprint.blu" -src"C:\blueprints\data.dat"  -i -s

	gen.exe gen /blu blueprint.blu /src data.dat  -i -s
	gen.exe gen /blu "C:\blueprints\blueprint.blu" /src "C:\blueprints\data.dat" -i -s
	gen.exe gen /blu"C:\blueprints\blueprint.blu" /src"C:\blueprints\data.dat"  -i -s

The hypothetical **gen.exe** application (above) has a number of operations (or verbs), one of these operations is **gen**. To generate, the operation requires a number of parameters that are defined as either flag switches (boolean) or parameter switches (key/value).

So create a command-line contract for each operation that the application wants to make available to the command-line console.
	
	[CommandlineContract("gen,generate")]
	public class GenExe_Generate
	{
		[FlagSwitch("-s")]
		public bool SaveToFile { get; set; }

		[KeyValueSwitch("-blu", ExpectedType = typeof(string))]
		public string BlueprintFile { get; set; }

		[KeyValueSwitch("-src", ExpectedType = typeof(string))]
		public string SourceFile { get; set; }
	}
	
A command-line contract exists for a particular operation (verb). So now Black Iris can process the instruction.

	SupportedContracts contracts = new SupportedContracts();
	contracts.Add(typeof(GenExe_Generate));
	Type contractType = null;
	contracts.GetContract(args, out contractType);

	if (contractType == typeof(GenExe_Generate))
	{
		ContractAgent<GenExe_Generate> agent = new ContractAgent<GenExe_Generate>();
		GenExe_Generate contract = agent.Deserialize(args);

		NxtGenerator generator = new NxtGenerator();
		generator.Generate(contract.SourceFile, contract.BlueprintFile, contract.SaveToFile);
	}
	