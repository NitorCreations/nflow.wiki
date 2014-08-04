## Getting Started

User guide for getting started with nFlow can be found [here](https://github.com/NitorCreations/nflow/wiki/Getting-Started).

## Frequently Asked Questions

[FAQ](https://github.com/NitorCreations/nflow/wiki/FAQ)

## Configuration

Details on how to configure your nFlow can be found [here](https://github.com/NitorCreations/nflow/wiki/Configuration).

## <a name="javadoc"></a>JavaDocs

JavaDocs are available at http://nitorcreations.github.io/nflow/apidocs/ .

## <a name="versioning"></a>Versioning

nFlow uses [Semantic Versioning Specification (SemVer)](http://semver.org/). Currently nFlow is in initial development phase, and API may change and features may be added or removed. Once API becames stable, we will release version 1.0.0.

<a href="https://github.com/NitorCreations/nflow/blob/master/CHANGELOG.md">CHANGELOG.md</a> contains the version history.

## <a name="rest-api"></a>REST API

nFlow REST API supports currently following operations:

* `GET /v0/workflow-definition`
 * Get definition of a workflow: all possible states, transitions between states, and other setting related to the workflow.
* `GET /v0/workflow-instance`
 * Query list of workflow instances with different query criterias
* `GET /v0/workflow-instance/{id}`
 * Fetch full state and history of single workflow instance 
* `PUT /v0/workflow-instance`
 * Create a new workflow instance that will be processed as soon as there are free WorkflowExecutors.
* `PUT /v0/workflow-instance/{id}`
 * Update existing workflow instance. This is typically used in manual step via some UI.

nFlow REST API is described in more detail via [Swagger](https://helloreverb.com/developers/swagger) documentation system. Swagger documentation is included automatically in nflow-jetty.

## <a name="licence"><a/>Licence

nFlow is licenced under [European Union Public Licence v1.1](https://joinup.ec.europa.eu/system/files/EN/EUPL%20v.1.1%20-%20Licence.pdf).