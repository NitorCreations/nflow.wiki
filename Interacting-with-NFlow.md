The mechanisms described in this section should be sufficient to implement the interaction between your workflows and nFlow. 

### <a name="stateexecution-interface"></a>StateExecution -interface

`StateExecution` is the access point for all the workflow instance-specific information in state handler methods.
* **businessKey:** optional business identifier (e.g. application id) for the workflow instance (read-only)
* **requestData:** initial workflow instance business parameters (read-only)
* **variables:** business process variables
* **nextActivation:** next activation time for the workflow instance 
* **nextState:** next workflow state for the workflow instance
* **failure:** flag that indicates failure and causes automatic retry after error timeout (false by default)
* **saveTrace:** flag that controls saving of action history (true by default)

### <a name="state-variables"></a>State Variables

State variables are persistent objects/values that are workflow instance specific. State variables are stored after successful state handler method execution and are available in subsequent states of the process.

Optionally you can define `@StateVar`-annotated POJOs (must have zero argument constructor) or Java primitive types as additional arguments after `StateExecution` argument. The additional arguments are automatically persisted by nFlow after successful state execution. In `CreditApplicationWorkflow` class `WorkflowInfo` is instantiated automatically (`instantiateNull=true`) before `createCreditApplication`-method is entered. 

### <a name="workflow-settings"></a>WorkflowSettings -interface

`WorkflowSettings` can be accessed through `WorkflowDefinition.getSettings()`-method. Currently it contains timing and retry related parameters. 
