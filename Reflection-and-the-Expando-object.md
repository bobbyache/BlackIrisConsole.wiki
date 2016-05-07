# Attempt to use reflection and the Expando object


Link to this page: [Page 1](https://github.com/bobbyache/hello-world/wiki/Page-1)

This is your TestExpando class that you were looking at in order to dynamically create object properties.

	public class TestExpando
	{
		// https://www.oreilly.com/learning/building-c-objects-dynamically
		public void AddProperty(System.Dynamic.ExpandoObject expando, string propertyName, object propertyValue)
		{
			// ExpandoObject supports IDictionary so we can extend it like this
			var expandoDict = expando as IDictionary<string, object>;
			if (expandoDict.ContainsKey(propertyName))
				expandoDict[propertyName] = propertyValue;
			else
				expandoDict.Add(propertyName, propertyValue);
		}
	}

This was your command agent that you were trying to create:

	
    public class CommandAgent
    {
        private Dictionary<Type, object> supportedContracts = new Dictionary<Type, object>();

        public void Create(Type commandContract)
        {
            // http://stackoverflow.com/questions/1151464/how-to-dynamically-create-generic-c-sharp-object-using-reflection
            // https://msdn.microsoft.com/en-us/library/b8ytshk6(v=vs.110).aspx
            var contractAgent = Type.GetType("BlackIris.ContractAgent`1");
            Type[] typeArgs = { commandContract };
            
            Type type = contractAgent.MakeGenericType(typeArgs);
            IContractAgent makeMe = Activator.CreateInstance(type) as IContractAgent;
            object obj = makeMe.Fetch(new string[0]);


            if (!supportedContracts.ContainsKey(commandContract))
                supportedContracts.Add(commandContract, Activator.CreateInstance(commandContract));

            //contracts.Add(commandContract);

            throw new NotImplementedException();
        }

        public object Execute(string[] args)
        {
            string[] supportedVerbs = GetVerbs();
            string commandVerb = FindVerb(supportedVerbs, args);

            Type contractType;
            bool found = GetContract(args, out contractType);

            //if (found)
            //{
            //    supportedContracts[contractType].
            //}
            return null;
        }

        public bool GetContract(string[] args, out Type contractType)
        {
            string[] supportedVerbs = GetVerbs();
            string commandVerb = FindVerb(supportedVerbs, args);


            contractType = null;

            foreach (Type contract in supportedContracts.Keys)
            {
                object[] attrs = contract.GetCustomAttributes(false);
                CommandlineContractAttribute attr = (from obj in attrs
                                                     select obj).OfType<CommandlineContractAttribute>().SingleOrDefault();
                bool supported = attr.Verbs.Contains(commandVerb);
                if (supported)
                {
                    contractType = contract;
                    return true;
                }
            }
            return false;
        }

        private string FindVerb(string[] supportedVerbs, string[] args)
        {
            foreach (string verb in supportedVerbs)
            {
                bool found = args.Contains(verb);
                if (found)
                    return verb;
            }
            return null;
        }

        private string[] GetVerbs()
        {
            List<string> verbs = new List<string>();

            foreach (Type contract in supportedContracts.Keys)
            {
                object[] attrs = contract.GetCustomAttributes(false);
                CommandlineContractAttribute attr = (from obj in attrs
                                                     select obj).OfType<CommandlineContractAttribute>().SingleOrDefault();
                verbs.AddRange(attr.Verbs);
            }

            return verbs.ToArray();
        }
    }
	
The contract that your command agent was supposed to implement


	// implemented by ContractAgent
    public interface IContractAgent
    {
        object Fetch(string[] args);
    }


On the contract agent you were supposed to replace the Deserialize() method with this in order to create a dynamic object with properties. But this won't work because you will still not know what properties exist on it.

        public object Fetch(string[] args)
        {
            TContract contract = Deserialize(args);
            dynamic expando = new System.Dynamic.ExpandoObject();

            TestExpando expandoCreator = new TestExpando();
            expandoCreator.AddProperty(expando, "PropA", "Value1");
            expandoCreator.AddProperty(expando, "PropB", "Value2");

            return new object();
        }

Finally, the last test:

        [TestMethod]
        public void CommandAgent_Test()
        {
            string[] args = new string[] { "gen", "-blu", "blueprint.blu", "-src", "data.dat" };

            CommandAgent agent = new CommandAgent();
            agent.Create(typeof(NxtGen_Generate));
            //agent.Create("Generate", typeof(NxtGen_Generate));
            //agent.Create("CreateProject", typeof(NxtGen_CreateProject));

            //dynamic parameterObj = agent.Execute(args);

            //Assert.AreEqual("blueprint.blue", parameterObj.BlueprintFile);
            //Assert.AreEqual("data.dat", parameterObj.SourceFile);

            Assert.Fail();
        }
