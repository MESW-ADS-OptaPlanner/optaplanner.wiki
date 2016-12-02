##Logical View Explanation

The logical view documents the Design Model, which defines the layers of the application and the primary classes within each layer.  The system architect identifies patterns of functionality and creates common mechanisms to provide this functionality to several areas across the application. 

A logical view is the view as presented to the end user. A logical view is as the customers or users see and understand it, and should be used to communicate with them.


##Optaplanner Logical View

Logical view in Optaplanner folows this process:

Start to Build the Solver file specifying the domain classes, the score method and select optimization algorithms, loads the problem data set from data layer.

Then Configure a Solver loads the problem data set from data layer, write the Domain Classes related to the problem using annotations.  

Create Solution Class, which is the class to be presented to the user when the best solution is found, using the score, planning entity collection. Implement interface score. 


![](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/master/Optaplanner%20-%20Logical%20View.jpg)

Domain Common
![](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/master/Class%20Diagrams%20-%20Duarte/IMPL_domain_common.org.optaplanner.core.impl.domain.common.png)

Domain Entity Descriptor
![](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/master/Class%20Diagrams%20-%20Duarte/IMPL_domain_entity.org.optaplanner.core.impl.domain.entity.descriptor.png)

Domain Solution
![]( https://github.com/MESW-ADS-OptaPlanner/Resources/blob/master/Class%20Diagrams%20-%20Duarte/IMPL_domain_solution.org.optaplanner.core.impl.domain.solution.png)


Domain Value Range
![](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/master/Class%20Diagrams%20-%20Duarte/IMPL_domain_valuerange.org.optaplanner.core.impl.domain.valuerange.png)



