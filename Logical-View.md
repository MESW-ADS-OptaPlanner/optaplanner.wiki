##Logical View Explanation

The logical view documents the Design Model, which defines the layers of the application and the primary classes within each layer.  The system architect identifies patterns of functionality and creates common mechanisms to provide this functionality to several areas across the application. 

A logical view is the view as presented to the end user. A logical view is as the customers or users see and understand it, and should be used to communicate with them.


##Optaplanner Logical View

Logical view in Optaplanner folows this process:

We have a user that has a problem to be solved, he enters in contact with solver factory to plan the solver specifying the domain, the score methods and select optimizations algoritms. Then he creates a solver that will find the best solution to his problem showing the best score in a interface.


Class Diagram
![](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/master/Class%20Diagrams%20-%20Duarte/Optaplanner%20-%20Logical%20View.jpg)

Domain Common
![](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/master/Class%20Diagrams%20-%20Duarte/Common.png)
Domain Entity Descriptor
![](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/master/Class%20Diagrams%20-%20Duarte/Descriptor.png)

Domain Solution
![](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/master/Class%20Diagrams%20-%20Duarte/Solution.png)