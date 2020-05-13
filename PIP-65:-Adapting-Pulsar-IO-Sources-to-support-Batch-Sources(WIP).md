* **Status**: Proposal
 * **Author**: [Sanjeev Kulkarni](https://github.com/srkukarni), [Jerry Peng](https://github.com/jerrypeng)
 * **Mailing List discussion**: 
 * **Target Release**: 2.6.0

## Background

Currently Pulsar IO provides a very simple SDK and flexible runtimes for sources and sinks. The SDK is oriented towards supporting streaming sources and sinks(like reading from say a AWS Kinesis stream). However numerous sources of data are of non-streaming nature. Consider an example of reading from a file/object service. Files/Objects are added to this service on a regular basis that are needed to be copied to Pulsar. There may be some ways the service can notify when new data is available(for example S3 notification service for new object creation). Other times we might just want to do this on a regular cron like schedule(for example FTP service). In either case there is a (1. discover new data to be ingested and 2. ingest it) cycle triggered by some trigger. There are other nuances with these batch sources as well. For instance, discover needs to happen only at one place and not in all source instances. And once items are discovered, these can be ingested parallelly across all instances of the source in a work-queue manner. 
This document proposes adding explicit sdk support for these batch type sources. We outline the sdk interfaces as well as some implementation directions. 

### BatchSource API

We propose adding a new interface called BatchSource for writing batch sources. The actual api reference can be found in the API Reference section below.  The lifecycle of the BatchSource is as follows
1. open - called once when connector is started.  Can use method to perform
          certain one-time operations such as init/setup operations. This is called on all
         instances of the source and is analogous to the open method of the streaming Source api.
2. discover (called only on one instance (Currently instance zero(0), but might change later))
    - The discovery phase will be executed on one instance of the connector.
    - discover is triggered by the BatchSourceTriggerer class configured for this source.
    - As and when discover discovers new tasks, it will emit them using the taskEater method.
    - The framework will distribute the discovered tasks among all instances
3. prepare - is called on an instance when there is a new discovered task assigned for that instance
    - The framework decides which discovered task is routed to which source instance. The connector
      does not currently have a way to influence this.
    - prepare is only called when the instance has fetched all records using readNext for its previously
      assigned discovered task.
4. readNext - called repeatedly by the framework to fetch the next record. If there are no
              more records available to emit, the connector should return null. That indicates
              that all records for that particular discovered task is complete.
5. close - called when the source is stopped/deleted. This is analogous to the streaming Source api.

### BatchSource Triggerer API

We propose adding a new interface called BatchSourceTriggerer for triggering batch source discovery. The actual api reference can be found in the API Reference section below.  These triggerers trigger the discovery method of the batch source that they are attached to. A BatchSource is configured to use a particular BatchSourceTriggerer at the time of job submission. The lifecycle of the object is as follows
1. init - Called after the object is created by reflection.
     - The triggerer is created on only one instance of the source job.
     - The triggerer is passed its configuration in the init method.
     - Trigger also has access to the SourceContext of the BatchSource that it is attached to.
     - It can use this context to get metadata information about the source as well things like secrets
     - This method just inits the triggerer. It doesn't start its execution.
2. start - Is called to actually start the running of the triggerer.
     -  Triggerer will use the 'trigger' ConsumerFunction to actually trigger the discovery process
3. stop - Stop from further triggering discovers

### BatchSourceConfig


### Executor based implementation

In Pulsar, a topic exists within a particular tenant/namespace hierarchy. Similarly a function
exists within a particular tenant/namespace. Thus the triplet (tenant, namespace, function name)
uniquely identifies a function. We refer to this triplet as Fully Qualified Function Name or FQFN to
be short.


### Intermediate topic for discovered task distribution

The core element of Pulsar Function execution framework is an Instance. An instance is pictured below.


### Packaging concernns

The instance is invoked inside a runtime. Different types of runtimes are provided each with
different costs and isolation guarantees. The following runtimes are supported:

1. Process Runtime in which each instance is run as a process.
2. Docker Runtime in which each instance is run as a docker container
3. Threaded Runtime in which each instance is run as a thread. This type is applicable only to Java
   instance since Pulsar Functions framework itself is written in Java.

## API Reference

#### BatchSource

```java
public interface BatchSource<T> extends AutoCloseable {

    /**
     * Open connector with configuration.
     *
     * @param config config that's supplied for source
     * @param context environment where the source connector is running
     * @throws Exception IO type exceptions when opening a connector
     */
    void open(final Map<String, Object> config, SourceContext context) throws Exception;

    /**
     * Discovery phase of a connector.  This phase will only be run on one instance,
     * i.e. instance 0, of the connector.
     * Implementations use the taskEater consumer to output serialized representation of tasks
     * as they are discovered.
     *
     * @param taskEater function to notify the framework about the new task received.
     * @throws Exception during discover
     */
    void discover(Consumer<byte[]> taskEater) throws Exception;

    /**
     * Called when a new task appears for this connector instance.
     *
     * @param task the serialized representation of the task
     */
    void prepare(byte[] task) throws Exception;

    /**
     * Read data and return a record
     * Return null if no more records are present for this task
     * @return a record
     */
    Record<T> readNext() throws Exception;
}
```

#### BatchSourceConfig

```java
public class BatchSourceConfig {
    public static final String BATCHSOURCE_CONFIG_KEY = "__BATCHSOURCECONFIGS__";
    public static final String BATCHSOURCE_CLASSNAME_KEY = "__BATCHSOURCECLASSNAME__";

    // The class used for triggering the discovery process
    private String discoveryTriggererClassName;
    // The config needed for the discovery Triggerer init
    private Map<String, Object> discoveryTriggererConfig;
    // The name of the pulsar topic that will be used for delivering discovered tasks
    // to instances. If not specified, the system will use a configured source specific default
    private String intermediateTopicName;
}
```

#### BatchSourceTriggerer

```java
public interface BatchSourceTriggerer {

    /**
     * initializes the Triggerer with given config. Note that the triggerer doesn't start running
     * until start is called.
     *
     * @param config config needed for triggerer to run
     * @param sourceContext The source context associated with the source
     * The parameter passed to this trigger function is an optional description of the event that caused the trigger
     * @throws Exception throws any exceptions when initializing
     */
    void init(Map<String, Object> config, SourceContext sourceContext) throws Exception;

    /**
     * Triggerer should actually start looking out for trigger conditions.
     *
     * @param trigger The function to be called when its time to trigger the discover
     *                This function can be passed any metadata about this particular
     *                trigger event as its argument
     * This method should return immediately. It is expected that implementations will use their own mechanisms
     *                to schedule the triggers.
     */
    void start(Consumer<String> trigger);

    /**
     * Triggerer should stop triggering.
     *
     */
    void stop();
}
```
