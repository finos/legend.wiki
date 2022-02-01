# Plan Executor 

The plan executor executes plans. To do so it makes use of store executors.

Before Legend can be used, the plan executor and its store executors have to be configured.

## Store Executor 

A store executor is loaded from the classpath using the Java service loader mechanism.

Using the Java service loader, Legend loads a builder ```StoreExecutorBuilder``` from the classpath.
 
In cases where a builder requires configuration, the builder can be invoked with a ```StoreExecutorConfiguration```.

# Server Mode Initialization

In this mode Legend is run as a Dropwizard server. The server's initialization code configures a ```PlanExecutor```.

Initialization code looks like the following ...

```java

RelationalStoreExecutor relationalStoreExecutor = (RelationalStoreExecutor) Relational.build(serverConfiguration.relationalexecution);
PlanExecutor planExecutor = PlanExecutor.newPlanExecutor(
            relationalStoreExecutor, 
            ServiceStore.build(), 
            InMemory.build());
```

# Library Mode Initialization 

In this mode Legend is consumed as a library. Application code invokes either a service class directly or uses the service runner API to instantiate a service runner class. 

## Service Class Usage 

Initialization code looks like the following ... 

```java

StoreExecutorConfiguration relationalExecutionConfiguration = RelationalExecutionConfiguration.newInstance()
        .withTempPath(x)
        .withTemporaryTestDbConfiguration(new TemporaryTestDbConfiguration(9090))
        .withDatabaseAuthenticationFlowProvider(LegendDefaultDatabaseAuthenticationFlowProvider.class, new LegendDefaultDatabaseAuthenticationFlowProviderConfiguration())
        .build();

StoreExecutorConfiguration otherExecutorConfiguration = ...

MyGeneratedService service = new MyGeneratedService(relationalExecutionConfiguration, otherExecutorConfiguration );
service.execute(..)
```

## Service Runner Usage 

Initialization code looks like the following ... 

```java

RelationalExecutionConfiguration relationalExecutionConfiguration = RelationalExecutionConfiguration.newInstance()
        .withDatabaseAuthenticationFlowProvider(LegendDefaultDatabaseAuthenticationFlowProvider.class, new LegendDefaultDatabaseAuthenticationFlowProviderConfiguration())
        .build();

StoreExecutorConfiguration otherExecutorConfiguration = ...

ServiceRunner myServiceRunner = (SimpleRelationalServiceRunner) ServiceRunnerBuilder.newInstance()
        .withAllowJavaCompilation(true)
        .withServiceRunnerClass(MyGeneratedService.class.getCanonicalName())
        .withStoreExecutorConfigurations(relationalExecutionConfiguration)
        .build();

ServiceRunnerInput serviceRunnerInput1 = ServiceRunnerInput
        .newInstance()
        .withArgs(Collections.singletonList(Collections.singletonList("John")))
        .withSerializationFormat(SerializationFormat.PURE);

String result1 = simpleRelationalServiceRunner.run(serviceRunnerInput1);
```
