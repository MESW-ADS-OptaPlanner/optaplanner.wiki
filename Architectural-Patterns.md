#Architectural Patterns
The following architectural patterns were considered and analysed:
multi-tier, inversion of control, soa, client-server, mvc, mvp, mvvm, cloud computing.
_____________________________________________________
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
Twin Type tunnel.

ref: https://en.wikipedia.org/wiki/Architectural_pattern
_________________________________________________________

**After the analysis of those architectural patterns the group considers that the OptaPlanner program is using the following patterns:**

#Inversion of control (IoC)#
##Description##
It is a design principle in which custom-written portions of a computer program receive the flow of control from a generic **framework**. A software architecture with this design inverts control as compared to traditional procedural programming: in traditional programming, the custom code that expresses the purpose of the program calls into **reusable** libraries to take care of generic tasks, but **with inversion of control, it is the framework that calls into the custom, or task-specific, code.**

Inversion of control is used to increase modularity of the program and make it extensible.
https://en.wikipedia.org/wiki/Inversion_of_control

## Proofs that is being used in OptaPlanner##

First, the OptaPlanner consists in a framework from which the user uses it to solve his defined problem.
Second, the user must define the problem by creating the domain model using the OptaPlanner annotations, and to define in a method the score of a solution.
Though it seems the user is in control of the program and the its instructions, it is the OptaPlanner that is ultimately in control of the execution flow - the user olny uses the framework the way the program demands.