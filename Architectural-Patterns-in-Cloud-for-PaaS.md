## PaaS

* ## Time-out based delivery<br/>
With time-out based delivery you ensure that messages are received successfully by at least one client and the acknowledgment is sent after the message has been successfully been processed and not when it’s has just been received.
In Optaplanner this pattern can be used on the messages sent between the different micro services.

 * ## Tenant isolated  Component<br/>
Components on all layers of the application stack are specifically developed to be used by different tenants. Especially, they ensure isolation between tenants by controlling tenant access, processing performance used, and separation of stored data.
This is true on optaplanner as every client may have different needs and and may not want their data to be shared.

* ## Dedicated Component<br/>
Dedicated application components are provided exclusively for each tenant using the application.

* ## Message mover<br/>
A Message Mover is used to integrate message queues hosted in different environments by receiving messages from one queue and transferring it to a queue in other environments.

* ## Application component proxy<br/>
The interface of a restricted application component is duplicated to form a proxy component. Synchronous and asynchronous communication with this proxy component is initiated and maintained from the restricted environment that may access the unrestricted environment directly.
