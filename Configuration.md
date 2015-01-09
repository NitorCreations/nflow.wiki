## Table of Contents

* [nFlow Properties](#nflow-properties)
  * [nflow-engine](#nflow-properties-nflow-engine)
  * [nflow-rest-api](#nflow-properties-nflow-rest-api)
  * [nflow-jetty](#nflow-properties-nflow-jetty)
* [Database](#database)
  * [Create nFlow Database](#database-create-nflow-database)
  * [Initialize and Use nFlow Database](#database-initialize-and-use-nflow-database)
* [Security](#security)
* [Logging](#logging)

## <a name="nflow-properties"></a>nFlow Properties

Default values for nFlow properties can be overridden by adding *<env>*.properties file to classpath and specifying *env* as system property. For instance, add *dev.properties* to classpath and add *-Denv=dev* to JVM startup parameters. Similarly, you can override property values through system properties (e.g. *-Dnflow.db.user=mydbuser*).

Common property values for all environments can also be set to a file *common.properties* on classpath.

Properties whose name ends to _.ms_ define milliseconds.

### <a name="nflow-profiles-nflow-engine"></a>nflow-engine spring profiles

| Profile       | Description |
| ------------- | ----------- |
| nflow.db.mysql | Enables MySQL database support |
| nflow.db.postgresql | Enables PostgreSQL database support |

### <a name="nflow-properties-nflow-engine"></a>nflow-engine

| Property name | Default value | Description |
| ------------- | ------------- | ----------- |
| nflow.executor.group | nflow | nFlow Instances that process same workflows have same executor group name. |
| nflow.dispatcher.sleep.ms | 1000 | Polling frequency for new workflow activations, when no new activations are found |
| nflow.transition.delay.immediate.ms | 0 | Delay for immediate next activation of workflow instance |
| nflow.transition.delay.waitshort.ms | 30000 | Delay for next activation of workflow instance after e.g. starting async operation |
| nflow.transition.delay.waiterror.ms | 7200000 | Delay for next activation of workflow instance after an error/exception |
| nflow.max.state.retries | 3 | Maximum amount of automatic retries for normal state, after which the failure or error transition is taken |
| nflow.db.driver | Autoselect between h2, mysql or postgresql DataSource | Fully qualified class name of datasource |
| nflow.db.url | Autoselect between jdbc: <br>h2:mem:test <br>mysql://localhost/nflow <br>postgresql://localhost/nflow | nFlow database JDBC URL |
| nflow.db.user | sa | nFlow database user |
| nflow.db.password | _empty_ | nFlow database user password |
| nflow.db.max_pool_size | 4 | Maximum size of database connection pool |
| nflow.db.create_on_startup | true | Automatically create missing database structures (note: cannot manage nflow version updates) |
| nflow.non_spring_workflows_filename | _empty_ | Filename in classpath that contains fully qualified class name of non-Spring bean WorkflowDefinitions |
| nflow.executor.thread.count | _2 x number of CPU cores_ | Maximum amount of concurrent nFlow execution threads |
| nflow.workflow.instance.query.max.results | 10000 | Maximum number of workflow instances to be returned by the workflow instance query. The maxResults parameter value provided by user will be limited to this value. |
| nflow.workflow.instance.query.max.results.default | 100 | The maximum number of workflow instances to be returned when the user does not provide the maxResults parameter for the workflow instance query. |
| nflow.dispatcher.await.termination.seconds | 60 | Time to wait for dispatcher to terminate gracefully on shutdown before interrupting it. |
| nflow.dispatcher.executor.queue.wait_until_threshold | 0 | The dispatcher will wait as long as the queue size is above this limit before dispatching more workflows to be processed. |
| nflow.dispatcher.executor.thread.keepalive.seconds | 0 | The time before idle executor threads are terminated from the pool. 0 means that the threads are never terminated. |
| nflow.autostart | true | Controls whether the workflow dispatcher is automatically started when the Spring application starts up. |
| nflow.executor.timeout.seconds | 900 | The time after which the executor is considered as terminated unless it updates it's active timestamp in the database. If the timeout happens, other executors in the same executor group can start recovering the workflow instances of the terminated executor. |
| nflow.executor.keepalive.seconds | 60 | Interval of executor activity updates to the database. This defines the minimum value, the actual interval may be longer depending on how long it takes to dispatch the workflows for processing from the database. |
| nflow.db.h2.tcp.port | 8043 | Server port for the H2 database. |
| nflow.db.h2.console.port | 8044 | Port for the H2 database console. |
| nflow.transition.delay.error.min.ms | 60000 | The minimum delay on execution retry after an error. |
| nflow.transition.delay.error.max.ms | 86400000 | The maximum delay on execution retry after an error. |

### nflow-rest-api

| Property name | Default value | Description |
| ------------- | ------------- | ----------- |
| nflow.rest.allow.origin | * | The value for the Access-Control-Allow-Origin header in the HTTP response. |

### <a name="nflow-profiles-nflow-jetty"></a>nflow-jetty spring profiles

| Profile       | Description |
| ------------- | ----------- |
| jmx | Enables JMX statistics. |

### nflow-jetty properties

| Property name | Default value | Description |
| ------------- | ------------- | ----------- |
| host | localhost | The network interface nFlow server is bind to as an IP address or a host name. If 0.0.0.0, bind to all interfaces. |
| port | 7500 | The port nFlow server listens to. If 0, uses a random port. |
| spring.profiles.active | not set | Comma separated list of profiles to enable. See [nflow-engine](#nflow-profiles-nflow-engine) and [nflow-jetty](#nflow-profiles-nflow-jetty) spring profiles |
| terminate.timeout | 30 | Time to wait (in seconds) for previous process using the same port to terminate gracefully before killing it. |
| extra.resource.directories | not set | Additional directories that Jetty will use as source for static resources. |

## <a name="database"></a>Database

nFlow supports the following databases:
* PostgreSQL (version 9.3.4 tested)
* MySQL/MariaDB (MariaDB version 10.0 tested)
* H2 (version 1.4.178 tested)

### <a name="database-create-nflow-database"></a>Create nFlow Database

First you need to create a database for nFlow, unless you're using memory-based H2 which is suitable for development and testing. 

**MySQL 5.6 or newer, MariaDB 5.5 or newer**

Execute the following commands:
```
sudo mysql -e "create database nflow character set utf8mb4;"
sudo mysql -e "create user 'nflow'@'%' identified by 'nflow';"
sudo mysql -e "grant create,drop,delete,insert,update,index,select on nflow.* TO 'nflow'@'%';"
sudo mysql -e "flush privileges;"
```

**PostgreSQL 9.x or newer**

Add following line before other host lines in _/var/lib/pgsql/data/pg_hba.conf_:
```
host	nflow	nflow	samenet	md5
```

Execute the following commands:
```
sudo -u postgres createuser --echo --pwprompt nflow
sudo -u postgres createdb --echo --owner nflow nflow
sudo systemctl reload postgresql.service
```

### <a name="database-initialize-and-use-nflow-database"></a>Initialize and Use nFlow Database

After creating nFlow database, override the default nFlow database properties whose name is prefixed by _nflow.db_ as described [above](#nflow-properties).

There're two options for creating nFlow database structures:
 1. Start nFlow with _nflow.db.create_on_startup_ property set to true: missing database objects will be created automatically.
 2. Connect to the database using your favourite client and execute the database specific DDL in _nflow-engine/src/main/resources/scripts/db_ directory.

## <a name="security"></a>Security

Currently nFlow does not come with any security framework. You can add your own layer of security e.g. through Spring Security if you wish.

## <a name="logging"></a>Logging

nFlow implements logging via [SLF4J](http://www.slf4j.org/) API. [nflow-jetty](https://github.com/NitorCreations/nflow/tree/master/nflow-jetty) uses [Logback](http://logback.qos.ch/) as the logging implementation.

You can specify location of [logback.xml](http://logback.qos.ch/manual/configuration.html) file using ```-Dlogback.configurationFile=/path/to/config.xml``` command line parameter.