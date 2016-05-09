# Black Iris Documentation

Black Iris works like this: you specify a contract (what information you wish to collect from the command-line args and what the format is that you expect it to present this information to your console program), and then you deserialize the "args" sent to you using this information.

## CommandlineContractAttribute

In order to trap switches from the command line args, Black Iris requires a contract object. These objects are recognized by Black Iris once you've decorated your contract class with the CommandlineContract attribute. The attribute has three parameters:

* Verbs - A list of commands that you would type from the command-line. As an example, lets say that your command-line utitlity will invoke a "generate" command. Your Verbs parameter will then take a list of aliases that would invoke the generate command on your command-line utility. This could be something like "gen,generate".

* SwitchPrefix - This is the expected single-character prefix that will identify your switches. As an example you could define switches such as -i, -s, or /i, /s. The first character is the switch prefix, and this should be identified to your command-line contract. If not specified the default will be "-".

* KeyValuePattern - This pattern informs Black Iris of the format to expect for your key/value switches. The pattern is either Squashed (no space between the switch and its value) or Default (a space exists between the switch and its value).


		
		[CommandlineContract("gen", ContractKeyValuePattern.Squashed, '/')]
		public class App_Generate
		{
			// rest of contract defined here...
		}
		
So in the case above, you've defined your contract class as such:

* Command: gen - the verb recognized in the args will identify this contract and the operation the command-line is targeting.
* Key/Value Pattern: squashed - your key/value switch will look something like /dbAdventureWorks as opposed to /db AdventureWorks.
* SwitchPrefix: All switches will start with "/" as opposed to, lets say "-".

So your command-line might look like this. The gen verb matches the operation you would like to execute and the command contract that will be associated with the command.
		
		gen /dbAdventureWorks
		
If your key/value pattern had been Default and your swithc prefix has been "_", then your command-line would have to be something like this:
		
		gen -db AdventureWorks
		
## CommandlineContractResolver

The contract resolver can be used to assign more than one contract for Black Iris to process. You might have more than one command which needs to be processed.

		class Program
		{
			static void Main(string[] args)
			{
				ContractResolver contractResolver = new ContractResolver();
				contractResolver.Add(typeof(App_Generate));

				Type contractType = contractResolver.GetContract(args);

				// ... now that we have the contract type, we can begin to use it.

				Console.Read();
			}
		}

## CommandlineContractAgent


		class Program
		{
			static void Main(string[] args)
			{
				ContractResolver contractResolver = new ContractResolver();
				contractResolver.Add(typeof(App_Generate));

				Type contractType = contractResolver.GetContract(args);

				if (contractType == typeof(App_Generate))
				{
					ContractAgent<App_Generate> contractAgent = new ContractAgent<App_Generate>();
					App_Generate contract = contractAgent.Deserialize(args);

					// rest of the processing goes here ...
				}

				Console.Read();
			}
		}
		

## Supported contract data types

Black Iris currently supports the following data types for Key/value switches

* System.String
* System.Int32
* System.DateTime
* System.Char
* System.Double

Note: Although Black Iris does not constrain the supported types to be declared as nullable properties in the contract class definition, it is advised that you should declare these properties as nullable. Properties that are not found in the args array will then be filled with nulls, allowing you to easily see what properties have been set and what properties have not been set.