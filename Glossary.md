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

### Status
Workflow instance status represents the generic processing status of a workflow instance. The status is always one of the following:
* **created:** The workflow instance has been created but none of the states has been processed yet by the nFlow engine.
* **inProgress:** At least one state of the workflow has been processed by the nFlow engine, and there's more states to be processed.
* **executing:** The nFlow engine is currently processing one of the states of the workflow instance.
* **paused:** The processing of the workflow instance has been paused by a user. nFlow engine will not process this workflow instance until it has been resumed. When resumed, the processing will continue from the current state.
* **stopped:** The processing of the workflow instance has been stopped by a user. nFlow engine will not process this instance anymore.
* **manual:** Workflow instance is in a state that requires manual handling. nFlow engine will not process this instance until it has been updated manually to another state and status.
* **finished:** The workflow instance processing has been completed and the instance is in a final state.

### Workflow instance action
Every change to the workflow instance is recorded as a workflow instance action. The action tells what happened, when and what triggered the change. There are four types of instance actions:
* **stateExecution:** Recorded after normal, successful state execution.
* **stateExecutionFailed:** Recorded after normal state execution that resulted in failure.
* **externalChange:** Recorded when the workflow instance was updated by user, for example via REST API.
* **recovery:** Recorded when the workflow instance that was processed by a node that seemed to be crashed was recovered by another node.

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