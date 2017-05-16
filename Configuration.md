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

Properties whose name ends to _.ms_ define milliseconds. The default value is in parenthesis after the property name.

### <a name="nflow-properties-nflow-engine"></a>nflow-engine

| Property name | Description |
| ------------- | ----------- |
| nflow.executor.group<br>(nflow) | nFlow Instances that process same workflows have same executor group name. |
| nflow.dispatcher.sleep.ms<br>(1000) | Polling frequency for new workflow activations, when no new activations are found |
| nflow.db.driver<br>(_autoselect between h2, mysql or postgresql DataSource_) | Fully qualified class name of datasource |
| nflow.db.url<br>(_autoselect between jdbc: <br>h2:mem:test <br>mysql://localhost/nflow <br>postgresql://localhost/nflow_) | nFlow database JDBC URL |
| nflow.db.user<br>(sa) | nFlow database user |
| nflow.db.password<br>(_empty_) | nFlow database user password |
| nflow.db.max_pool_size<br>(4) | Maximum size of database connection pool |
| nflow.db.create_on_startup<br>(true) | Automatically create missing database structures (note: cannot manage nflow version updates) |
| nflow.non_spring_workflows_filename<br>(_empty_) | Filename in classpath that contains fully qualified class name of non-Spring bean WorkflowDefinitions |
| nflow.executor.thread.count<br>(_2 x number of CPU cores_) | Maximum amount of concurrent nFlow execution threads |
| nflow.workflow.instance.query.max.results<br>(10000) | Maximum number of workflow instances to be returned by the workflow instance query. The maxResults parameter value provided by user will be limited to this value. |
| nflow.workflow.instance.query.max.results.default<br>(100) | The maximum number of workflow instances to be returned when the user does not provide the maxResults parameter for the workflow instance query. |
| nflow.dispatcher.await.termination.seconds<br>(60) | Time to wait for dispatcher to terminate gracefully on shutdown before interrupting it. |
| nflow.dispatcher.executor.queue.size<br>(2 x nflow.executor.thread.count) | Workflow dispatcher queue size. |
| nflow.dispatcher.executor.queue.wait_until_threshold<br>(nflow.dispatcher.executor.queue.size / 2) | The dispatcher will wait as long as the queue size is above this limit before dispatching more workflows to be processed. |
| nflow.dispatcher.executor.thread.keepalive.seconds<br>(0) | The time before idle executor threads are terminated from the pool. 0 means that the threads are never terminated. |
| nflow.autostart<br>(true) | Controls whether the workflow dispatcher is automatically started when the Spring application starts up. |
| nflow.executor.timeout.seconds<br>(900) | The time after which the executor is considered as terminated unless it updates it's active timestamp in the database. If the timeout happens, other executors in the same executor group can start recovering the workflow instances of the terminated executor. |
| nflow.executor.keepalive.seconds<br>(60) | Interval of executor activity updates to the database. This defines the minimum value, the actual interval may be longer depending on how long it takes to dispatch the workflows for processing from the database. |
| nflow.executor.stuckThreadThreshold.seconds<br>(60) | The time after which a stack trace is logged for executor threads that may be stuck, e.g. when executor has been processing the same workflow state method. The number of potentially stuck executor threads is also logged. |
| nflow.db.h2.tcp.port<br>(8043) | Server port for the H2 database. |
| nflow.db.h2.console.port<br>(8044) | Port for the H2 database console. |
| nflow.db.idle_timeout_seconds<br>(600) | Database connection pool idle timeout. |
| nflow.definition.persist<br>(true) | True if configured workflow definitions should be stored in database in startup. |
| nflow.illegal.state.change.action<br>(log) | Action to take when executing a state change that has not been explicitly permitted for the workflow. Value can be "ignore" (do nothing), "log" (default, log a warning) or "fail" (move workflow instance to error state). |
| nflow.unknown.workflow.type.retry.delay.minutes<br>(60) | Time to wait in minutes until trying to retry a workflow that has an unknown type. |
| nflow.unknown.workflow.state.retry.delay.minutes<br>(60) | Time to wait in minutes until trying to retry a workflow that is in unknown state. |

### <a name="nflow-properties-nflow-rest-api"></a>nflow-rest-api

| Property name | Description |
| ------------- | ----------- |
| nflow.rest.allow.origin<br>(*) | The value for the Access-Control-Allow-Origin header in the HTTP response. |
| nflow.rest.cors.enabled<br>(true) | Controls whether CORS headers are added to nFlow REST API HTTP responses. |
| nflow.rest.allow.headers<br>(X-Requested-With, Content-Type, Origin, Referer, User-Agent, Accept) | The value for the Access-Control-Allow-Headers header in the HTTP response. |

### <a name="nflow-profiles-nflow-jetty"></a>nflow-jetty spring profiles

| Profile       | Description |
| ------------- | ----------- |
| jmx | Enables JMX statistics. |

### <a name="nflow-properties-nflow-jetty"></a>nflow-jetty properties

| Property name | Description |
| ------------- | ----------- |
| host<br>(localhost) | The network interface nFlow server is bind to as an IP address or a host name. If 0.0.0.0, bind to all interfaces. |
| port<br>(7500) | The port nFlow server listens to. If 0, uses a random port. |
| spring.profiles.active<br>(_not set_) | Comma separated list of profiles to enable. See [nflow-engine](#nflow-profiles-nflow-engine) and [nflow-jetty](#nflow-profiles-nflow-jetty) spring profiles |
| terminate.timeout<br>(30) | Time to wait (in seconds) for previous process using the same port to terminate gracefully before killing it. |
| extra.resource.directories<br>(_not set_) | Additional directories that Jetty will use as source for static resources. |
| nflow.jetty.accesslog.directory<br>("log") | Directory where accesslogs are stored. Since 3.0.0 |
| nflow.swagger.basepath<br>("/api") | Swagger basepath for REST services. Must point to path to which services from nflow-rest-api are installed. Since 3.0.0 |
| nflow.external.config<br>(_not set_) |  Location for external configuration properties. Examples: `classpath:/com/myco/foo.properties` or `file:/path/to/foo.properties`. Since 3.0.0 |
| nflow.api.basepath<br>("/") | JAXRS server address. Since 4.2.0 |

## <a name="database"></a>Database

nFlow supports the following databases:
* PostgreSQL (version 9.3.4 tested)
* MySQL (version 5.7.10 tested)
* MariaDB (MariaDB version 10.0 tested)
* H2 (version 1.4.178 tested)
* Oracle (version 11g experimental)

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

After creating nFlow database, override the default nFlow database properties whose name is prefixed by _nflow.db_ (see [nflow-engine properties](#nflow-properties-nflow-engine)). Also set the Spring profile that matches your database (e.g. _-Dspring.profiles.active=nflow.db.mysql_ for MySQL).

**<a name="nflow-profiles-nflow-engine"></a>Database Spring profiles**

| Profile       | Description |
| ------------- | ----------- |
| nflow.db.mysql | Enables MySQL database support |
| nflow.db.postgresql | Enables PostgreSQL database support |
| nflow.db.oracle | Enables Oracle database support (experimental) |

There're two options for creating nFlow database structures:
 1. Start nFlow with _nflow.db.create_on_startup_ property set to true: missing database objects will be created automatically.
 2. Connect to the database using your favourite client and execute the database specific DDL in _nflow-engine/src/main/resources/scripts/db_ directory.

## <a name="security"></a>Security

Currently nFlow does not come with any security framework. You can add your own layer of security e.g. through Spring Security if you wish.

## <a name="logging"></a>Logging

nFlow implements logging via [SLF4J](http://www.slf4j.org/) API. [nflow-jetty](https://github.com/NitorCreations/nflow/tree/master/nflow-jetty) uses [Logback](http://logback.qos.ch/) as the logging implementation.

You can specify location of [logback.xml](http://logback.qos.ch/manual/configuration.html) file using ```-Dlogback.configurationFile=/path/to/config.xml``` command line parameter.