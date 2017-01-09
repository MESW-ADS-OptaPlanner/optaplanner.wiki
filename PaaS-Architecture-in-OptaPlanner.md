## Architecture

![Architecture](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/master/FINAL%20IT/PaaS/PaaS%20Main%20Architecture.png)

## Detailed Architecture

![Detailed Architecture](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/master/FINAL%20IT/PaaS/PaaS%20Arch%20Final.png)

## Architecture Patterns

### Restricted Data Access Component

Restricted Data Access Component

### Microservices, Distributed Application and Stateless

Each heuristic
Diagrama de cada microservico (heuristica)

### Message Queue, Timeout-based Message Processor and Message Mover

With time-out based delivery you ensure that messages are received successfully by at least one client and the acknowledgment is sent after the message has been successfully been processed and not when it’s has just been received.
In Optaplanner this pattern can be used on...

A Message Mover is used to integrate message queues hosted in different environments by receiving messages from one queue and transferring it to a queue in other environments.

### Data Access Component and Data Abstractor

### In general
#### Tenant-isolated Component

Components on all layers of the application stack are specifically developed to be used by different tenants. Especially, they ensure isolation between tenants by controlling tenant access, processing performance used, and separation of stored data.
This is true on Optaplanner as every client may have different needs and and may not want their data to be shared.
#### Loose Coupling
#### Log Everything

## References

* [OpenStack Docs: Architecture](http://docs.openstack.org/ops-guide/architecture.html)
* [What is the impact of Cloud to the architecture of a solution?](http://blog.xebia.com/what-is-the-impact-of-cloud-to-the-architecture-of-a-solution)
* [Cloud Computing Patterns](http://www.cloudcomputingpatterns.org)