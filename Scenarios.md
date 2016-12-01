# Vehicle Routing Scenario
## Description:
Using a fleet of vehicules, a freight company wants to pick up all the goods from their costumers and bring them to the depot. <br/>
The company is located and lisbon and the distances by road to the different costumers and from one customer to another  can be represented by a graph<br/>
![Distances to Customers](https://github.com/scoobie/My_images/blob/master/distancias.gif)<br/>
Some constraint need to be considered such as :.
* A lory cannot carry more than its capacity.
* Travel from one location to another takes time.
* A vehicule must stay at the customer the lenght of the service duration.
* A vehicule may arrive before customer´s ready time but must wait until the ready time before servicing.
* A vehicule must arrive on time before customer´s due time.
* The total driven distance off all vehicules must me minimized to reduce fuel consumption.<br/>

### The domain model can be representes as:
![VehiculeRouting](https://github.com/scoobie/My_images/blob/master/Drawing1.jpg)<br/>
The application is supported by the core modules of Optaplanner : 
* @PlanningSolution
* @PlanningVariable
* @PlanningEntity<br/>
The application implements the classes StandVehicule,Vehicule,Depot and Location.<br/>

The domain model uses shadows variables such as: 
* arrivalTime
* departureTime
* nextCustomer
* vehicule<br/>
The use of shadows variables allows to express its constraint more naturally because arrivalTime and departureTime are directly available on the domain model.<br/>

# Cloud Balancing Scenerio
A company owns a number of cloud computers and needs to run a number of processes on those computers.<br/>
Each process needs to be assigned to a cpmputer following the following constraints: 
### hard Constraints: <br />
* The CPU power of a computer must be at least the sum of the CPU power required by the processes assigned to a computer.
* The RAM memory of a computer must be at least the sum of the RAM memory required by the processes assigned to that computer.
* The Network Bandwidth of a computer must be at least the sum of the Network Bandwidth required by the processes assigned to that computer.

### Soft Constraints
* Each computer that has one or more processes assigned incurs maintenance costs. Mimimize the total maintenance cost.

## Implementation UML Class Diagram.
![CPU](https://github.com/scoobie/My_images/blob/master/CPU.png)<br/>
The algorith used for this problem is the First Fit Decreasing algorith , which assigns the bigger processes first and assigns the smaller processes to the remaining space.<br/>
* The Class Computer represents a computer with a certain Hardware (CPU Power, RAM Memory,Network Bandwidth)
* The Class Cloud Banlance represents a problem and contains every computer and Process for a certain data set.<br/>

The Planner concepts are annotated and are: 
* @PlanningEntity: the class process that changes during planning.
* @PlanningVariable: It´s the property of the planning entity that changes during planning, In our case it´s Computer and Process.
* @PlanningSolution: The class CloudBalance represents a data set and contains all the planning entities.

