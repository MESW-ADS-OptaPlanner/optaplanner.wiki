#Architectural Patterns
The following architectural patterns were considered and analysed:

_____________________________________________________
_SOA,
Client-server,
MVP, 
MVVM, 
Cloud computing,
Front controller,
Interceptor,
MVC ,
n-tier,
Specification,
Publish–subscribe,
Naked objects ,
Service locator ,
Active record ,
Identity map ,
Data access object ,
Data transfer object ,
ADR ,
Inversion of control,	
Blackboard ,
Business delegate ,
Composite entity ,
Dependency injection, 
Intercepting filter, 
Lazy loading ,
Mock object ,
Null object, 
Object pool, 
Servant ,
Twin Type tunnel._

ref: https://en.wikipedia.org/wiki/Architectural_pattern
_________________________________________________________

**After the analysis of those architectural patterns the group considers that the OptaPlanner software architecture has similarities. less or more, with the following patterns:**

#Inversion of control (IoC)#
##Description##
_It is a design principle in which custom-written portions of a computer program receive the flow of control from a generic **framework**. A software architecture with this design inverts control as compared to traditional procedural programming: in traditional programming, the custom code that expresses the purpose of the program calls into **reusable** libraries to take care of generic tasks, but **with inversion of control, it is the framework that calls into the custom, or task-specific, code.**

Inversion of control is used to increase modularity of the program and make it extensible._
https://en.wikipedia.org/wiki/Inversion_of_control

_Dependecy Injection Frameworks are designed to make use of DI and can define interfaces (or Annotations in Java) to make it easy to pass in implementations._
_Inversion of Control Containers are DI frameworks that can work outside of the programming language. In some you can configure which implementations to use in metadata files (e.g. XML) which are less invasive. With some you can do IoC that would normally be impossible like inject implementation at pointcuts._
ref: http://stackoverflow.com/questions/6550700/inversion-of-control-vs-dependency-injection 

## Proof that is being used in OptaPlanner##

First, the OptaPlanner consists in a framework from which the user uses it to solve his problem.
Second, the user must define the problem by creating the domain model using the OptaPlanner annotations, and to define in a method the score of a solution.
Though it seems the user is in control of the program, it is the OptaPlanner that is, ultimately, in control of the execution flow - the user only uses the framework the way the program demands.

See more in [IoC in OptaPlanner](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/master/OptaPlanner%20-%20IoC%20Proofs.pptx) .

#Naked Object#
##Description##

The naked objects pattern is defined by three principles:

1. All business logic should be encapsulated onto the domain objects. This principle is not unique to naked objects: it is just a strong commitment to encapsulation.

2. The user interface should be a direct representation of the domain objects, with all user actions explicitly consist in the creating or the retrieving of domain objects and/or invoking methods on those objects. This principle is also not unique to naked objects: it is just a specific interpretation of an object-oriented user interface (OOUI).

3. The original idea in the naked objects pattern arises from the combination of these two which form the third principle:
**The user interface shall be 100% automatically created from the definition of the domain objects.** This may be done using several different technologies, including source code generation; implementations of the naked objects pattern to date have favoured the technology of reflection.

It offers a greater agility, referring to the ease with which an application may be altered to accommodate future changes in business requirements.

Naked Objects is commonly contrasted with the model–view–controller pattern. However, the published version of Pawson's thesis (see References) contains a foreword by Trygve Reenskaug, who first formulated the model–view–controller pattern, suggesting that naked objects is closer to the original intent of model–view–controller (MVC) than many of the subsequent interpretations and implementations.


## Proof that is being used in OptaPlanner##
Though the Naked Object pattern is more associated to MVC styles, the OptaPlanner is structured in a way that the user can define its business logic no matter what is. The user just needs to follow the program instructions in order to incorporate its business logic in the program. Instead of the GUI layer automatically adapting to the business logic, it is the solving processes that are automatically adapted. 
OptaPlanner is very agile and can resolve problems such as:

        Employee shift rostering: timetabling nurses, repairmen, ...
        Agenda scheduling: scheduling meetings, appointments, maintenance jobs, advertisements, ...
        Educational timetabling: scheduling lessons, courses, exams, conference presentations, ...
        Vehicle routing: planning vehicles (trucks, trains, boats, airplanes, ...) with freight and/or people
        Bin packing: filling containers, trucks, ships and storage warehouses, but also cloud computers nodes, ...
        Job shop scheduling: planning car assembly lines, machine queue planning, workforce task planning, ...
        Cutting stock: minimizing waste while cutting paper, steel, carpet, ...
        Sport scheduling: planning football leagues, baseball leagues, ...
        Financial optimization: investment portfolio optimization, risk spreading, ...

# Adaptive Object Modeling#
##Description##
_In search for **flexibility and run-time adaptability**, many developers had systematically applied
code and design reuse of particular domains, effectively constructing higher-level representations
(or abstractions). This strategy gradually transforms some components of the
underlying system into an interpreter or virtual machine whose run-time behavior is defined by
the particular instantiation of the defined model. **Changing this “model description” results on
the system following a different business domain model**. Whenever we apply these techniques
to object-oriented design and principles, we usually converge to an architectural style known as
the **Adaptive Object-Model**.      
**The AOM interprets the underlying system definition during runtime.**_   
ref: https://repositorio-aberto.up.pt/bitstream/10216/63275/1/000151925.pdf - Professor Hugo Thesis.

## Proof that is being used in OptaPlanner##
Although Optaplanner has a an adaptive/flexible model domain logic, it is not possible to change it in a run-time mode.
That said, we can say that Optaplanner architecture has only similarities with this pattern.

# Type Square #
Type Object and Property patterns, in conjunction, result in what is known as the Type Square pattern — the very structural core of a AOM.  
Type Object Pattern: In the context of object-oriented programming and analysis, the type of every object is defined
as a class, and its instance as an object which conforms to its class.  
Property Pattern: Using this pattern, the several attributes of the domain’s entities become instances of Property
Types, and their particular values instances of Property. Again, this technique solves the problem of adding (or removing) more information to existing entities beyond those originally designed, without touching the source-code.  
ref: https://repositorio-aberto.up.pt/bitstream/10216/63275/1/000151925.pdf - Professor Hugo Thesis.
## Proof that is being used in OptaPlanner##
Since Optaplanner has a an adaptive/flexible model domain logic and the construction of its domain logic business is based on the use of annotations like @PlanningEntity, @Solver, we can say that Optaplanner architecture has many similarities with the Type Square pattern.

# Plugin # 
##Description##
_Separated Interface (476) is often used when application code runs in multiple runtime environments, each requiring different implementations of particular behavior. Most developers supply the correct implementation by writing a fac-tory method. Suppose you define your primary key generator with a Separated Interface (476) so that you can use a simple in-memory counter for unit testing but a database-managed sequence for production. Your factory method will most likely contain a conditional statement that looks at a local environment variable, determines if the system is in test mode, and returns the correct key generator. Once you have a few factories you have a mess on your hands. Establishing a new deployment configuration - say "execute unit tests against in-memory database without transaction control" or "execute in production mode against DB2 database with full transaction control" - requires editing conditional statements in a number of factories, rebuilding, and redeploying. Configuration shouldn't be scattered throughout your application, nor should it require a rebuild or redeployment. Plugin solves both problems by providing centralized, runtime configuration._  
ref: http://www.martinfowler.com/eaaCatalog/plugin.html - by Martin Fowler.  

## Proof that is being used in OptaPlanner##
OptaPlanner has a set of default algorithms like First Fit and Tabu Search, that after the definition of the model by the user, will be used to solve and get the better solution. However since its is an open-source code the creator of the optaplanner decided to allow the addition of custom-user defined algorithms:  
_"Between phases or before the first phase, you might want to run a custom optmization algorithm to initialize the Solution or to take some low hanging fruit to get a better score quickly. Yet you’ll still want to reuse the score calculation. For example, to implement a custom Construction Heuristic without implementing an entire Phase."_ 
ref: http://docs.jboss.org/optaplanner/release/latest/optaplanner-docs/html_single/index.html#customSolverPhase by OptaPlanner Team