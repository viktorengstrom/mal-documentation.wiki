_For instruction on how to run test cases, see [Compiling](https://github.com/mal-lang/mal-documentation/wiki/Compiling)._

# Overview
After the MAL specifications are created, it is time to instantiate models and verify the domain-specific language. A model is an instantiation of some assets and the connections between them. Each model created is considered one test case. In the case of MAL, models are instantiated using Java and tests are written with JUnit.

MAL test cases conventionally follow a 4-part structure:
1. Instantiate assets as Java objects.
2. Define associations.
3. Specify the attacker's starting point(s).
4. Run the simulation and test assertions.

There are two distinct styles of test case definitions, sequential and model-based. The sequential style follows the 4-part structure for every test case. They are easy to write and follow, making it good for beginners. The sequential style has a lot of redundancy, however, and takes longer to write. The model-based style is more streamlined but potentially more difficult to follow when starting out.

# Writing Test Cases
## Setting Up

## Instantiating Assets
## Define Associations
## Specify Attacker Starting Points
## Run the Simulation and Test Assertions
| Assertion method | Description
| --- | --- |
| assertUncompromised() | Check for unsuccessful compromise of the attack step.
| assertUncompromisedFrom(parent) | Check for unsuccessful compromise of the attack step from the specified parent attack step.
| assertCompromisedInstantaneously() | Check for successful and immediate compromise of the attack step.
| assertCompromisedWithEffort() | Check for successful compromise of the attack step but only after some effort/time is spent.
| assertCompromisedInstantaneouslyFrom() | Same as assertCompromisedInstantaneously from specified parent attack step.
| assertCompromisedWithEffortFrom() | Same as assertCompromisedWithEffort from specified parent attack step.

## Test Case Styles
### Sequential
### Model-based

The first step, the instantiation of the assets is done by created new instances of the Java classes corresponding to the assets and specifying boolean values for their defenses, if any. Second, the establishment of the connections between those assets is done by using the corresponding "add" function, which is provided by the compiler, to add a connection between two instances. The alias of the corresponding endpoint for each association, as specified on the MAL specification, is used as the name of the add function that must be used for the corresponding asset. Finally, the assertions are performed, again by using the compiler provided assert methods, on the attack steps of the assets instances and could be one among the ones found on Table \ref{table:assertions}.

Below is an example of a simple test case in which the three different sections described above are shown:
```Section 1: Asset instantiation
Teacher teach = new Teacher("Teach");
Computer teachComp = new Computer("TeacherComputer", true);
Firewall firewall = new Firewall("Firewall");

Section 2: Asset connections and attacker creation
teach.addTeacherComputer(teachComp);
teachComp.addFirewall(firewall);

Attacker attacker = new Attacker();
attacker.addAttackPoint(teachComp.malwareInfection);
attacker.attack(); // Start simulation 

Section 3: Assertions
teachComp.interceptTraffic.assertCompromisedInstantaneously();
teachComp.retrievePassword.assertUncompromised();
```

It must be noted that a DSL project in MAL is in fact a Java Maven project. The test case .java files should be placed under the src/test/java directory and have the word "Test" in their filenames.

For the test case(s) to be run and the simulations results to be produced it is needed to compile and run the DSL's Maven project of the language using the following command in the terminal:

`mvn clean install`
