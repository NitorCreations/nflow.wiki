### Workflow
Workflow is a collection of jobs that are executed reliably in predefined order.

### Workflow definition
A workflow definition is Java class that describes the implementation of a business process (e.g. credit application process). 

### Workflow instance
A workflow instance is a runtime instance of the business process (e.g. credit application from a certain customer).

### State
A state is one step in the workflow.

### State method
State method or state handler method is a method with a specific signature in a workflow definition class. The method contains the functionality that is executed when nFlow executes a state. The state and the corresponding method have same name: e.g state `createApplication` is handled by method `public NextAction createApplication(StateExecution e)`.

### Executor
Executor is a thread that processes workflow instances.

### ExternalId
ExternalId is a unique identifier of the workflow instance, defined by the creator of the workflow instance. ExternalIds must be unique within the same executor group.

### Dispatcher
Dispatcher is a thread that loads executable workflow instances from the database and assigns executors to process them.

### Executor group
Executor group defines a group of executors that process the workflow instances that belong to the same group. Executor groups enable multiple nFlow instances to operate using the same database.

### Business key
Business key is defined by the creator of the workflow instance. It is not necessarily unique for each workflow instance. It may be used to link multiple workflow instances that are related to the same business process. The business key is not used by nFlow engine.