# Black Iris Documentation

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

## CommandlineContractAgent

## Supported contract data types
