# Black Iris
## Introduction

### Status
**Black Iris is currently under initial development.** The utility does not have any version tags as of yet since it is not currently functional or deploy-able. Check back for updates regarding functional status in the near future.

***

### Vision
Black Iris is being developed to simplify the creation of console applications. A lot of parsing needs to be done on the args array that is passed in from the command line. Black Iris is an attempt to make retrieving these commands and their settings as an entry point into console applications a little easier.

### Platform and Code-base
Developed in C# and targets the Windows operating system.

### Objective(s)
There could be other utilities out there that do the same thing, or perhaps I've missed a trick. In any event, the project serves as an exploratory path for me with regards to attribute, reflection, and generics -based programming.

***

### Basic Idea

Lets assume we have a command-line utility that needs to respond to commands like this:

	gen.exe gen -blu blueprint.blu -src data.dat  -i -s
	gen.exe gen -blu "C:\blueprints\blueprint.blu" -src "C:\blueprints\data.dat" -i -s
	gen.exe gen -blu"C:\blueprints\blueprint.blu" -src"C:\blueprints\data.dat"  -i -s

	gen.exe gen /blu blueprint.blu /src data.dat  -i -s
	gen.exe gen /blu "C:\blueprints\blueprint.blu" /src "C:\blueprints\data.dat" -i -s
	gen.exe gen /blu"C:\blueprints\blueprint.blu" /src"C:\blueprints\data.dat"  -i -s

The hypothetical **gen.exe** application (above) has a number of operations, and one of them is **gen**. To generate, the command requires a number of parameters that are defined as either flag switches (boolean) or parameter switches (key/value).

So create a command-line contract for each operation that the application wants to make available to the command-line console.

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


A command-line contract exists for a particular operation verb. So now Black Iris can process the instruction.

	// create a library of supported contracts (verb/operations)
	SupportedContracts contracts = new SupportedContracts();
	contracts.Add(typeof(NxtGen_Generate));

	// get the contract by looking at the operation/verb handed down via the args[]
	Type contractType = null;
	contracts.GetContract(args, out contractType);
	
	// build the contract's values
	if (contractType == typeof())
	{
		ContractAgent<NxtGen_Generate> agent = new ContractAgent<NxtGen_Generate>();
		NxtGen_Generate contract = agent.Deserialize(args);
		
		// contract's properties are now populated, ready to be handed to the application
		NxtGenerator generator = new NxtGenerator();
		generator.Generate(contract.SourceFile, contract.BlueprintFile, contract.SaveToFile);
	}