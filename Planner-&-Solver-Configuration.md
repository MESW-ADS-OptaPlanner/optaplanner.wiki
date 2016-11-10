Solving a planning problem with Planner consists out of 5 steps:

*  Model your planning problem as a class that implements the interface Solution, for example the class NQueens.
*  Configure a Solver, for example a First Fit and Tabu Search solver for any NQueens instance.
*  Load a problem data set from your data layer, for example a 4 Queens instance. That is the planning problem.
*  Solve it with Solver. Solve (planning Problem) which returns the best solution found.

![Planner](https://docs.optaplanner.org/6.5.0.Final/optaplanner-docs/html_single/images/Chapter-Planner_configuration/inputOutputOverview.png)





## Solver Configuration by Java API

A solver configuration can also be configured with the SolverConfig API. This is especially useful to change some values dynamically at runtime. For example, to change the running time based on user input, before building the Solver:

**Example:**

 SolverFactory solverFactory = SolverFactory.createFromXmlResource(

                "org/optaplanner/examples/nqueens/solver/nqueensSolverConfig.xml");


    SolverConfig solverConfig = solverFactory.getSolverConfig();

        TerminationConfig terminationConfig = solverConfig.getTerminationConfig();

        terminationConfig.setMinutesSpentLimit(userInput);


        Solver solver = solverFactory.buildSolver();

Every element in the solver configuration XML is available as a *Config class or a property on a:

* Config class in the package namespaceorg.optaplanner.core.config. 
* These *Config classes are the Java representation of the XML format. 
* They build the runtime components (of the package namespace org.optaplanner.core.impl) and assemble them into an efficient Solver.


