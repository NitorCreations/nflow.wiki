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
  * [Child Workflows](#child-workflows)
* [Interacting with nFlow](#interacting-with-nflow)
  * [NextAction -class](#nextaction-class)
  * [StateExecution -interface](#stateexecution-interface)
  * [State Variables](#state-variables)
  * [WorkflowSettings -interface](#workflow-settings)
* [Setting Up Your nFlow](#setting-up-your-nflow)
  * [Using Spring Framework](#using-spring-framework)
  * [Without Spring Framework](#without-spring-framework)
* [Archiving](#archiving)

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

A workflow can be composed of human tasks (e.g. accept application), technical tasks (e.g. call REST service) or both of these tasks. A simple workflow that involves creating a credit application, the credit decision, possible money transfer and finally closing the credit application is illustrated below. The Java code for `CreditApplicationWorkflow` can be found from [nflow-tests -module](https://github.com/NitorCreations/nflow/blob/master/nflow-tests/src/main/java/com/nitorcreations/nflow/tests/demo/CreditApplicationWorkflow.java).

![](https://github.com/NitorCreations/nflow/blob/master/nflow-documentation/userguide/userguide-example-workflow.png)

### <a name="implementation-class-and-states-declarations"></a>Implementation Class and States Declarations

`CreditApplicationWorkflow` begins by extending [`WorkflowDefinition`](https://github.com/NitorCreations/nflow/blob/master/nflow-engine/src/main/java/com/nitorcreations/nflow/engine/workflow/WorkflowDefinition.java) which is the base class for all workflow implementations in nFlow. The state space of the workflow is enumerated after the class declaration. In this example, the states are also given a type and documentation. The following state types are supported (`WorkflowStateType`-enumeration):
 * **start:** Initial state of a workflow that is executed and retried automatically by nFlow. The workflow processing continues to the next state based on business logic implemented in the state method.
 * **normal:** A state of a workflow that is executed and retried automatically by nFlow. The workflow processing continues to the next state based on business logic implemented in the state method.
 * **manual:** A state that requires external action, usually a human task. nFlow executes the state method (if it exists) and then waits for the state to be update externally.
 * **end:** A final state of a workflow, failed or successful. nFlow executes the state method (if it exists) and then stops processing the workflow.

The state types are also used for visualizing the state diagram of a workflow.

```java
public class CreditApplicationWorkflow extends WorkflowDefinition<State> {
...
  public static enum State implements WorkflowState {
    createCreditApplication(start, "Credit application is persisted to database"),
    acceptCreditApplication(manual, "Manual credit decision is made"),
    grantLoan(normal, "Loan is created to loan system"),
    finishCreditApplication(normal, "Credit application status is set"),
    done(end, "Credit application process finished"),
    error(manual, "Manual processing of failed applications");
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

For each start and normal state there must exist a state handler method with the same name. For manual and end states the state handler method is optional. The state handler method must be a `public` method that returns [`NextAction`](https://github.com/NitorCreations/nflow/blob/master/nflow-engine/src/main/java/com/nitorcreations/nflow/engine/workflow/definition/NextAction.java) (start and normal states) or void (manual and end states) and takes [`StateExecution`](https://github.com/NitorCreations/nflow/blob/master/nflow-engine/src/main/java/com/nitorcreations/nflow/engine/workflow/StateExecution.java) as an argument. `NextAction` class contains static methods for creating return values that control nFlow execution, like `NextAction.moveToState(...)`, `NextAction.retryAfter(...)` etc. `StateExecution` contains the main interface through which workflow implementation can interact with nFlow (see next section). `StateExecution` can be followed by optional state variable definitions ([see state variables](#state-variables)).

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

### <a name="child-workflows"></a>Child Workflows

In addition to defining and scheduling the next state execution, the state handler methods may create child workflows by calling `StateExecution.addChildWorkflows()`. The child workflows are workflow instances that are executed independently of the parent workflow, allowing asynchronous and concurrent processing of tasks related to the workflow.

Even though the execution of the child workflows is independent, nFlow provides methods to coordinate the execution of the parent and child workflows. For example, the child workflows may notify the parent workflow when they reach a final state by calling `StateExecution.wakeUpParentWorkflow()`, and the parent workflow can get the child workflows by calling `StateExecution.getAllChildWorkflows()` or `StateExecution.queryChildWorkflows()`.

nFlow guarantees that the child workflows are created if and only if the state method is processed successfully. nFlow also guarantees that calling `StateExecution.wakeUpParentWorkflow()` multiple times will wake up the parent only once, unless the parent workflow execution was started before the last wake up call. In other words, the parent is always woken up if and only if needed. However, nFlow does not enforce calling the `StateExecution.wakeUpParentWorkflow()` - it is up to the child workflow to call it if needed. In some cases the parent workflow may proceed to final state before the child workflows are completed, in which case there is no need to wake up the parent from the child workflows. The parent workflow may also be scheduled to check the child workflow statuses after some time to handle the case where the child workflows fail to finish.

The child workflows can also create their own child workflows. nFlow does not limit the number of the child workflows nor the depth of the workflow hierarchy.

nFlow Explorer supports child workflows by providing links from parent workflow to child workflows and vice versa. Archiving workflows support child workflows by only archiving workflow hierarchies that are completely in final state.

For an example on how to use child workflows, see [FibonacciWorkflow.java](https://github.com/NitorCreations/nflow/blob/master/nflow-tests/src/main/java/com/nitorcreations/nflow/tests/demo/FibonacciWorkflow.java).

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
* **businessKey:** optional business identifier (e.g. application id) for the workflow instance (read-only)
* **requestData:** initial workflow instance business parameters (read-only)
* **variables:** business process variables

### <a name="state-variables"></a>State Variables

State variables are persistent objects/values that are workflow instance specific. State variables are stored after state handler method execution and are available in subsequent states of the process.

Optionally you can define `@StateVar`-annotated POJOs (must have zero argument constructor) or Java primitive types as additional arguments after `StateExecution` argument. The additional arguments are automatically persisted by nFlow after state execution. In `CreditApplicationWorkflow` class `WorkflowInfo` is instantiated automatically (`instantiateNull=true`) before `createCreditApplication`-method is entered. 

### <a name="workflow-settings"></a>WorkflowSettings -interface

`WorkflowSettings` can be accessed through `WorkflowDefinition.getSettings()`-method. Currently it contains timing and retry related parameters. 

## <a name="setting-up-your-nflow"></a>Setting Up Your nFlow

### <a name="using-spring-framework"></a>Using Spring Framework

Spring is the preferred way of integrating nFlow with your own application. You need to import/declare a Spring configuration bean in your Spring application context. The configuration bean type depends on the usage scenario (see section [Usage Scenarios](#usage-scenarios)) that you selected.
 * `com.nitorcreations.nflow.engine.config.EngineConfiguration` ([Embedded Engine Only](#usage-scenarios-embedded-engine-only))
 * `com.nitorcreations.nflow.rest.config.RestConfiguration` ([Inside Your Application Server](#usage-scenarios-inside-your-application-server))
 * `com.nitorcreations.nflow.jetty.config.NflowJettyConfiguration` ([Full nFlow Stack](#usage-scenarios-full-nflow-stack))

nFlow will autodetect your `WorkflowDefinitions` that are defined as Spring beans in the same Spring application context.

### <a name="without-spring-framework"></a>Without Spring Framework

If you don't want to learn Spring, you can only use [Full nFlow Stack](#usage-scenarios-full-nflow-stack)-scenario. 

Define a start class for nFlow like in [1 Minute Guide](#one-minute-guide). Then add the fully qualified class names of your WorkflowDefinitions in a text file. Package the text file with nFlow and define the name of the text in nFlow property called `nflow.non_spring_workflows_filename`. 

See `nflow-tests`-module for an example.

## <a name="archiving"></a>Archiving

Workflow instance archiving is a maintenance process that moves finished workflow hierarchies that have been inactive for some time period to archive tables in the database. The purpose of archiving is to avoid growing the database table infinitely to maintain nFlow performace.

nFlow does not automatically perform archiving, it must be triggered either programmatically or manually via Java or REST API. There are two parameters controlling the archiving process: `olderThan` defines how long the workflow must have been inactive to be eligible for archiving, and `batchSize` defines how many workflow hierarchies are moved to archive tables in one transaction.

Workflows hierarchies are always archived as one unit. If any workflow in the hierarchy has been modified after the `olderThan` limit, the hierarchy will not be archived. The hierarchy will also be counted as one regarding the `batchSize` limit, regardless of how many child workflows it has.

Archiving moves data from tables `nflow_workflow`, `nflow_workflow_action` and `nflow_workflow_state` to tables `nflow_archive_workflow`, `nflow_archive_workflow_action` and `nflow_archive_workflow_state`. The archive tables contain exactly the same columns as the source tables.
