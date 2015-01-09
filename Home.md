## Getting Started

* User guide for getting started with nFlow can be found [here](https://github.com/NitorCreations/nflow/wiki/Getting-Started).
* Frequently Asked Questions can be found in [FAQ](https://github.com/NitorCreations/nflow/wiki/FAQ).
* Details on how to configure your nFlow can be found [here](https://github.com/NitorCreations/nflow/wiki/Configuration).
* JavaDocs are available [here](http://nitorcreations.github.io/nflow/apidocs/v1.2.0/).

## <a name="versioning"></a>Versioning

nFlow uses [Semantic Versioning Specification (SemVer)](http://semver.org/). First nFlow production deployments have been done and the latest released major version is 1.

<a href="https://github.com/NitorCreations/nflow/blob/master/CHANGELOG.md">CHANGELOG.md</a> contains the version history.

## <a name="recommendations"></a>Recommendations

* Do not make backward incompatible changes to existing workflow definitions. Instead, create a new workflow definition if the structure of the workflow would change.

## <a name="rest-api"></a>REST API

nFlow REST API supports currently following operations:

* `GET /v1/workflow-definition`
 * Get definition of a workflow: all possible states, transitions between states, and other setting related to the workflow.
* `GET /v1/workflow-instance`
 * Query list of workflow instances with different query criterias
* `GET /v1/workflow-instance/{id}`
 * Fetch full state and history of single workflow instance 
* `PUT /v1/workflow-instance`
 * Create a new workflow instance that will be processed as soon as there are free WorkflowExecutors.
* `PUT /v1/workflow-instance/{id}`
 * Update existing workflow instance. This is typically used in manual step via some UI.

nFlow REST API is described in more detail via [Swagger](https://helloreverb.com/developers/swagger) documentation system. Swagger documentation is included automatically in nflow-jetty.

## <a name="mailing-list"></a>Mailing list

Public mailing list for nFlow users is [nflow-users@googlegroups.com](mailto:nflow-users@googlegroups.com). Archives are available at [https://groups.google.com/forum/#!forum/nflow-users](https://groups.google.com/forum/#!forum/nflow-users).

## <a name="licence"></a>Licence

nFlow is licenced under [European Union Public Licence v1.1](https://joinup.ec.europa.eu/system/files/EN/EUPL%20v.1.1%20-%20Licence.pdf).