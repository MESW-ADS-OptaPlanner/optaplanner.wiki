##Logical View Explanation

The logical view documents the Design Model, which defines the layers of the application and the primary classes within each layer.  The system architect identifies patterns of functionality and creates common mechanisms to provide this functionality to several areas across the application. 

A logical view is the view as presented to the end user. A logical view is as the customers or users see and understand it, and should be used to communicate with them.


##Optaplanner Logical View

Logical view in Optaplanner folows this process:

Start for modelling the planning problem, with a class that implements the interface Solution.

Then Configure a Solver, for example a First Fit and Tabu Search, loads the problem data set from data layer, for example a 4 Queens instance. That is the planning problem.

Solve the problem with Solver which returns the best solution found.



