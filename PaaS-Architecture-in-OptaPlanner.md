## Architecture

![Architecture](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/master/FINAL%20IT/PaaS/PaaS%20Main%20Architecture.png)

## Detailed Architecture

![Detailed Architecture](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/master/FINAL%20IT/PaaS/PaaS%20Arch%20Final.png)

## Architecture Patterns

### Restricted Data Access Component

Restricted Data Access Component provide data based on access restrictions imposed on different environments. Basically, the data storage restrictions and access privileges are defined for each element. While, each access to these elements is provided by separate Restricted Data Access Components that interpret the information associated with data elements.

![Restricted Data Access Component](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/master/FINAL%20IT/PaaS/Patterns%20Images/restricted_data_access_component_sketch.png)

In OptaPlanner, with several users using the platform is obvious that some information needs to have a carefull attention.

### Micro-services, Distributed Application and Stateless

Each heuristic used to solver the problem can be understood as separated component, therefore a microservice. To obtain a better and quick response this services need to be stateless, without having the need to save the state of each connection.

Distributed application is pattern that believes that each functionality of the micro-service is divided into multiple independent components that provide a certain function.
There are several types of decomposition, however the one used is layer-based decomposition. Which divides the service into separate logical layers. Components are restricted to access components of the same layer or one layer below.

![Distributed Application](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/master/FINAL%20IT/PaaS/Patterns%20Images/distributed_application_sketch_1.png)

Note the user interface, in this case, is understood as a simple API. That is divided in two end-points: 
* One for the PaaS Optaplanner (internal);
* Other to external entities.

### Message Queue, Timeout-based Message Processor and Message Mover

Message queue is pattern (not only used in cloud) that allows to filter and prioritize messages between internal components. In the Optaplanner, is decided to including a message queue to heuristics, to the solver and to the middleware (which controls the process of access to DB via DAL and Restricted Access Layer.

With time-out based delivery you ensure that messages are received successfully by at least one client and the acknowledgment is sent after the message has been successfully been processed and not when it’s has just been received.
In Optaplanner this pattern can be used on in each message queue.

A Message Mover is used to integrate message queues hosted in different environments by receiving messages from one queue and transferring it to a queue in other environments. It also can be used in each message queue.

### Data Access Component

Allows to access to different data sources and coordinates all data manipulation.
Represented by a DAL.

![Data Access Component](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/master/FINAL%20IT/PaaS/Patterns%20Images/data_access_component_sketch.png)

### In general
#### Tenant-isolated Component

Components on all layers of the application stack are specifically developed to be used by different tenants. Especially, they ensure isolation between tenants by controlling tenant access, processing performance used, and separation of stored data.
This is true on Optaplanner as every client may have different needs and and may not want their data to be shared.

#### Loose Coupling

Loose Coupling is applied to all the architecture where each component only communicates with one or two. Except to solver that needs to communicate with several heuristics.

### Other good practices
* Log Everything
* Containerization
* CI and CD

## References

** ALL IMAGES OF ARCHITECTURAL PATTERNS ARE FROM : [Cloud Computing Patterns](http://www.cloudcomputingpatterns.org)**

* [OpenStack Docs: Architecture](http://docs.openstack.org/ops-guide/architecture.html)
* [What is the impact of Cloud to the architecture of a solution?](http://blog.xebia.com/what-is-the-impact-of-cloud-to-the-architecture-of-a-solution)
* [Cloud Computing Patterns](http://www.cloudcomputingpatterns.org)

## NOTE: THIS PATTERNS CAN ALSO BE APPLIED IN PAAS ARCHITECTURE AND VICE VERSA.