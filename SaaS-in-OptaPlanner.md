* Optaplanner is a framework… so to be executed the user must define the business logic.
* But what if the Optaplanner provided a business template, with an already developed  business logic, like route calculation, school scheduler.
* The client would then choose the appropriate business logic to his problem.  


## Architeture

![](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/master/FINAL%20IT/SaaS/SaaS%20Arch%20Final.png)

## Architeture Patterns

### Message Queue 
 Provide an asynchronous message system; to prioritize requests.

![](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/master/Message.png)

### Local Reverse Proxy
 Provide an asynchronous message system; to prioritize requests.

![](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/master/Local%20Reverse.png)

### Clusters 
 Distribute the processing tasks decreasing processing time.

![](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/master/Clusters.png)

## NOTE: THIS PATTERNS CAN ALSO BE APPLIED IN PAAS ARCHITECTURE AND VICE VERSA.