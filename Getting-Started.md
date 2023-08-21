## Table of Contents

* [1 Minute Guide](#one-minute-guide)
* [Components](#components)
* [Usage Scenarios](#usage-scenarios)
  * [Scenario 1: Embedded Engine Only](#usage-scenarios-embedded-engine-only)
  * [Scenario 2: Inside Your Application Server](#usage-scenarios-inside-your-application-server)
  * [Scenario 3: Full nFlow Stack](#usage-scenarios-full-nflow-stack)
* [Anatomy of a Workflow](#anatomy-of-workflow)
  * [Implementation Class and States Declarations](#implementation-class-and-states-declarations)
  * [Settings and State Transitions](#settings-and-state-transitions)
  * [State Handler Methods](#state-handler-methods)
* [Interacting with nFlow](#interacting-with-nflow)
  * [NextAction -class](#nextaction-class)
  * [StateExecution -interface](#stateexecution-interface)
  * [State Variables](#state-variables)
  * [WorkflowSettings -interface](#workflow-settings)
* [Setting Up Your nFlow](#setting-up-your-nflow)
  * [Using Spring Framework](#using-spring-framework)
  * [Without Spring Framework](#without-spring-framework)

## <a name="one-minute-guide"></a>1 Minute Guide

For a super quick 1 minute guide, checkout the [frontpage of nFlow repository](https://github.com/NitorCreations/nflow).

## <a name="components"></a>Components

nFlow consist of the following main components:
 1. **nflow-engine** contains a multithreaded workflow dispatcher, Java API for managing workflows and the persistance layer implementation.
 2. **nflow-rest-api** contains a JAX-RS compliant REST service implementation for exposing workflow management and query APIs.
 3. **nflow-metrics** provides integration with the [Metrics](https://dropwizard.github.io/metrics/) library.
 4. **nflow-jetty** contains an embeddable Jetty server for running nFlow with your custom workflows.

In addition, nflow-tests component contains integration tests over demo workflows.

## <a name="usage-scenarios"></a>Usage Scenarios

The following example scenarios illustrate how you can use nFlow with your applications.

### <a name="usage-scenarios-embedded-engine-only"></a>Scenario 1: Embedded Engine Only

Use embedded nflow-engine to run your own workflows inside your own application. 

![Scenario 1 picture](https://github.com/NitorCreations/nflow/blob/master/nflow-documentation/userguide/userguide-scenario-1.png)

### <a name="usage-scenarios-inside-your-application-server"></a>Scenario 2: Inside Your Application Server

Same as the previous scenario except you've exposed nFlow services through REST services implemented in nflow-rest-api. You can use any REST stack (e.g. Jersey, Apache CXF, etc) that supports JAX-RS specification. 

![Scenario 2 picture](https://github.com/NitorCreations/nflow/blob/master/nflow-documentation/userguide/userguide-scenario-2.png)

### <a name="usage-scenarios-full-nflow-stack"></a>Scenario 3: Full nFlow Stack

Full blown nFlow running on embedded Jetty (nflow-jetty -module). 

![Scenario 3 picture](https://github.com/NitorCreations/nflow/blob/master/nflow-documentation/userguide/userguide-scenario-3.png)

## <a name="anatomy-of-workflow"></a>Anatomy of a Workflow

In nFlow terminology, you have workflow definitions and instances. A workflow definition is Java class that contains the implementation of a business process (e.g. credit application process). A workflow instance is a runtime instance of the business process (e.g. credit application from a certain customer). As a developer, you need to implement the workflow definition after which the workflow instances can be submitted through nflow-engine API or nflow-rest-api services.

A workflow can be composed of human tasks (e.g. accept application), technical tasks (e.g. call REST service) or both of these tasks. A simple workflow that involves creating a credit application, the credit decision, possible money transfer and finally closing the credit application is illustrated below. The Java code for `CreditApplicationWorkflow` can be found from [nflow-tests -module](https://github.com/NitorCreations/nflow/blob/master/nflow-tests/src/main/java/io/nflow/tests/demo/workflow/CreditApplicationWorkflow.java).

![](https://github.com/NitorCreations/nflow/blob/master/nflow-documentation/userguide/userguide-example-workflow.png)

### <a name="implementation-class-and-states-declarations"></a>Implementation Class and States Declarations

`CreditApplicationWorkflow` begins by extending [`WorkflowDefinition`](https://github.com/NitorCreations/nflow/blob/master/nflow-engine/src/main/java/io/nflow/engine/workflow/WorkflowDefinition.java), which extends [`AbstractWorkflowDefinition`](https://github.com/NitorCreations/nflow/blob/master/nflow-engine/src/main/java/io/nflow/engine/workflow/AbstractWorkflowDefinition.java), which is the base class of all workflow definitions in nFlow. The state space of the workflow is configured with several ways:
 * Defining public static fields implementing `WorkflowState`. For example one could use `io.nflow.engine.workflow.curated.State` or create own implementation
 * Giving `initialState` or `errorState` to `WorkflowDefinition` constructor
 * Use states in `permit` methods will register them also
 * Pass the states to `WorkflowDefinition` constructor via `states` parameter
 * Register the states via `registerState` method
In this example, the states are also given a type and documentation. The following state types are supported (`WorkflowStateType`-enumeration):
 * **start:** Initial state of a workflow that is executed and retried automatically by nFlow. The workflow processing continues to the next state based on business logic implemented in the state method.
 * **normal:** A state of a workflow that is executed and retried automatically by nFlow. The workflow processing continues to the next state based on business logic implemented in the state method.
 * **wait:** A state for waiting something outside this instance to happen, including (but not limited to) child workflow instances to go to end state.
 * **manual:** A state that requires external action, usually a human task. nFlow executes the state method (if it exists) and then waits for the state to be update externally.
 * **end:** A final state of a workflow, failed or successful. nFlow executes the state method (if it exists) and then stops processing the workflow.

The state types are also used for visualizing the state diagram of a workflow.

```java
public class CreditApplicationWorkflow extends WorkflowDefinition {
...
  private static final WorkflowState CREATE_CREDIT_APPLICATION = new State("createCreditApplication", start,
      "Create new credit application");
  private static final WorkflowState START_CREDIT_DECISION_WORKFLOW = new State("startCreditDecisionWorkflow",
      "Start credit decision workflow");
  private static final WorkflowState WAIT_CREDIT_DECISION_WORKFLOW = new State("waitCreditDecisionWorkflow",
      "Poll for result of credit decision process");
  private static final WorkflowState CREATE_LOAN = new State("createLoan", "Create the loan based on application");
  private static final WorkflowState TRANSFER_MONEY = new State("transferMoney", "Transfer money to deposit account");
  private static final WorkflowState TRANSFER_MONEY_FAILED = new State("transferMoneyFailed",
      "Transfering money failed, reverse creating loan");
  private static final WorkflowState UPDATE_CREDIT_APPLICATION = new State("updateCreditApplication",
      "Update the credit application state");
  private static final WorkflowState MANUAL_PROCESSING = new State("manualProcessing", manual,
      "Process must be handled manually because of an unexpected situation");
  private static final WorkflowState DONE = new State("done", end, "Credit application has been completed.");
...
```
### <a name="settings-and-state-transitions"></a>Settings and State Transitions

Each workflow implementation must have the following properties set through base class constructor:
 * **name:** defines the name that is used when submitting new instances (_creditApplicationProcess_)
 * **default start state:** state from which new instances start by default (_createCreditApplication_)
 * **generic error state:** error state for generic failures (_error_)

Optionally you can also override default timing related settings through custom subclass of `WorkflowSettings` (_CreditApplicationWorkflowSettings_). Next you can define allowed state transitions through `permit()` which checks that the corresponding state handler methods exist.

```java
public CreditApplicationWorkflow() {
  super("creditApplicationProcess", createCreditApplication, error, 
      new CreditApplicationWorkflowSettings());
  permit(createCreditApplication, acceptCreditApplication);
  permit(acceptCreditApplication, grantLoan);
  permit(acceptCreditApplication, finishCreditApplication);
  permit(grantLoan, finishCreditApplication);
  permit(finishCreditApplication, done);
}
```

### <a name="state-handler-methods"></a>State Handler Methods

For each start and normal state there must exist a state handler method with the same name. For manual and end states the state handler method is optional. The state handler method must be a `public` method that returns [`NextAction`](https://github.com/NitorCreations/nflow/blob/master/nflow-engine/src/main/java/io/nflow/engine/workflow/definition/NextAction.java) (start and normal states) or void (manual and end states) and takes [`StateExecution`](https://github.com/NitorCreations/nflow/blob/master/nflow-engine/src/main/java/io/nflow/engine/workflow/definition/StateExecution.java) as an argument. `NextAction` class contains static methods for creating return values that control nFlow execution, like `NextAction.moveToState(...)`, `NextAction.retryAfter(...)` etc. `StateExecution` contains the main interface through which workflow implementation can interact with nFlow (see next section). `StateExecution` can be followed by optional state variable definitions ([see state variables](#state-variables)).

Each start and normal state handler method must define and schedule the next state execution by returning a valid `NextAction` value. For instance, `CreditApplicationWorkflow.createCreditApplication()` defines that the next state, acceptCreditApplication, is executed immediately. Manual and final state handler methods (e.g. acceptCreditApplication and error) are optional. These methods do not need to return any value because nFlow will stop processing the workflow after the state method is executed.

```java
public NextAction createCreditApplication(StateExecution execution, 
        @StateVar(instantiateNull=true, value=VAR_KEY) WorkflowInfo info) {
  ...
  info.applicationId = "abc";
  return NextAction.moveToState(acceptCreditApplication, "Credit application created");
}

public void acceptCreditApplication(StateExecution execution, 
        @StateVar(value=VAR_KEY) WorkflowInfo info) {
  ...
}

public NextAction grantLoan(StateExecution execution, @StateVar(value=VAR_KEY) WorkflowInfo info)
public NextAction finishCreditApplication(StateExecution execution, @StateVar(value=VAR_KEY) WorkflowInfo info)
public void done(StateExecution execution, @StateVar(value=VAR_KEY) WorkflowInfo info)
public void error(StateExecution execution, @StateVar(value=VAR_KEY) WorkflowInfo info)
```

## <a name="interacting-with-nflow"></a>Interacting with nFlow

The mechanisms described in this section should be sufficient to implement the interaction between your workflows and nFlow. 

### <a name="nextaction-class"></a>NextAction -class

Each start and normal state handler method must return a valid `NextAction` value that controls the execution of the workflow instance. Returning null will put the workflow instance in error state. To create a valid `NextAction` return value, use one of the following static methods:
* `retryAfter(DateTime activation, String reason)`: Execute the current state handler method after given activation time.
* `moveToStateAfter(WorkflowState nextState, DateTime activation, String reason)`: Execute the `nextState` handler method after given activation time.
* `moveToState(WorkflowState nextState, String reason)`: Execute the `nextState` handler method immediately.
* `stopInState(WorkflowState finalState, String reason)`: Move to `finalState` but do not execute the `finalState` handler method.

### <a name="stateexecution-interface"></a>StateExecution -interface

`StateExecution` is the access point for all the workflow instance-specific information in state handler methods.
* **businessKey:** optional business identifier (e.g. application specific id) for the workflow instance
* **variables:** business process variables

### <a name="state-variables"></a>State Variables

State variables are persistent objects/values that are workflow instance specific. State variables are stored after state handler method execution and are available in subsequent states of the process.

Optionally you can define `@StateVar`-annotated POJOs (must have zero argument constructor) or Java primitive types as additional arguments after `StateExecution` argument. The additional arguments are automatically persisted by nFlow after state execution. In `CreditApplicationWorkflow` class `WorkflowInfo` is instantiated automatically (`instantiateNull=true`) before `createCreditApplication`-method is entered. 

### <a name="workflow-settings"></a>WorkflowSettings -interface

`WorkflowSettings` can be accessed through `WorkflowDefinition.getSettings()`-method. Currently it contains timing and retry related parameters. 

## <a name="setting-up-your-nflow"></a>Setting Up Your nFlow

### <a name="using-spring-framework"></a>Using Spring Framework

Spring is the preferred way of integrating nFlow with your own application. You need to import/declare a Spring configuration bean in your Spring application context. The configuration bean type depends on the usage scenario (see section [Usage Scenarios](#usage-scenarios)) that you selected.
 * `io.nflow.engine.config.EngineConfiguration` ([Embedded Engine Only](#usage-scenarios-embedded-engine-only))
 * `io.nflow.rest.config.RestConfiguration` ([Inside Your Application Server](#usage-scenarios-inside-your-application-server))
 * `io.nflow.jetty.config.NflowJettyConfiguration` ([Full nFlow Stack](#usage-scenarios-full-nflow-stack))

nFlow will autodetect your `WorkflowDefinitions` that are defined as Spring beans in the same Spring application context.

### <a name="without-spring-framework"></a>Without Spring Framework

If you don't want to learn Spring, you can only use [Full nFlow Stack](#usage-scenarios-full-nflow-stack)-scenario. 

Define a start class for nFlow like in [1 Minute Guide](#one-minute-guide). Then add the fully qualified class names of your WorkflowDefinitions in a text file. Package the text file with nFlow and define the name of the text in nFlow property called `nflow.non_spring_workflows_filename`. 

See `nflow-tests`-module for an example.