* **Status**: Proposal
 * **Author**: [Sanjeev Kulkarni](https://github.com/srkukarni), [Jerry Peng](https://github.com/jerrypeng)
 * **Mailing List discussion**: 
 * **Target Release**: 2.6.0

## Background

Currently Pulsar IO provides a very simple SDK and flexible runtimes for sources and sinks. The SDK is oriented towards supporting streaming sources and sinks(like reading from say a AWS Kinesis stream). However numerous sources of data are of non-streaming nature. Consider an example of reading from a file/object service. Files/Objects are added to this service on a regular basis that are needed to be copied to Pulsar. There may be some ways the service can notify when new data is available(for example S3 notification service for new object creation). Other times we might just want to do this on a regular cron like schedule(for example FTP service). In either case there is a (1. discover new data to be ingested and 2. ingest it) cycle triggered by some trigger. There are other nuances with these batch sources as well. For instance, discover needs to happen only at one place and not in all source instances. And once items are discovered, these can be ingested parallelly across all instances of the source in a work-queue manner. 
This document proposes adding explicit sdk support for these batch type sources. We outline the sdk interfaces as well as some implementation directions. 

### BatchSource API and Workflow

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

### Executor based implementation

In Pulsar, a topic exists within a particular tenant/namespace hierarchy. Similarly a function
exists within a particular tenant/namespace. Thus the triplet (tenant, namespace, function name)
uniquely identifies a function. We refer to this triplet as Fully Qualified Function Name or FQFN to
be short.


### Intermediate topic for discovered task distribution

The core element of Pulsar Function execution framework is an Instance. An instance is pictured below.

[[img/functions-instance.png]]


A few features about Instance

1. A collection of Consumers each consuming different topics represent the input side of a function.
   These consumers append to some sort of producer consumer queue. The consumers uses the FQFN as
   the subscriber name. This way one can run many instances of a function and the load will be
   automatically shared between them based on the subscription type. The subscription type can be
   specified at a per function level.
2. The Executor consumes the PC queue and invokes the function.
3. If the function returns any output, it is sent via a producer to the outgoing topic
4. The instance is implemented in different programming languages. This way we can support multiple
   different languages.

### Runtime

The instance is invoked inside a runtime. Different types of runtimes are provided each with
different costs and isolation guarantees. The following runtimes are supported:

1. Process Runtime in which each instance is run as a process.
2. Docker Runtime in which each instance is run as a docker container
3. Threaded Runtime in which each instance is run as a thread. This type is applicable only to Java
   instance since Pulsar Functions framework itself is written in Java.

### Running A Pulsar Function

The easiest way to run a Pulsar Function would be to instantiate a Runtime/Instance and run them
locally. A helper command line tool makes all of this simple. In this mode called localrun, the
function is running as a standalone runtime and can be monitored and controlled by any
process/docker/thread control mechanisms available. Users can spawn these runtime across machines
manually or use sophisticated schedulers like Mesos/Kubernetes to distribute them across a cluster.

One can also run a function inside the Pulsar cluster alongside the broker. In this mode users can
‘submit’ their functions to a running pulsar cluster and Pulsar will take care of distributing them
across the cluster and monitoring and executing them. This model allows developers to focus on
writing their functions and not worry about managing their life cycle. The component of Pulsar that
embodies this functionality is called as Pulsar Function Worker.

### Pulsar Function Worker
The purpose of the Pulsar Function Worker is monitor, orchestrate, and execute individual Pulsar
Functions. The Pulsar Function Worker is a process that can be run inside a Pulsar broker or by
itself in a cluster.  The Pulsar Function Worker was designed to be standalone and self-contained
thus the user does not need to worry about external dependencies other than their own to run a
Pulsar Function.

The Pulsar Function Worker can be run as part of a Pulsar Broker or standalone to form a cluster of
“worker” nodes.  Pulsar Function Worker reuses many existing mechanism in Pulsar, e.g. leader
election and topics to manage state, thus it does not bring in any external dependencies and reuses,
as much as possible, already tested code.

A user can interact with workers via REST endpoints exposed by a web server that is run on every
worker. These REST endpoints allows users to create, update, delete and get various information
about the status of functions executing. We piggyback on the Pulsar admin webserver to expose these
endpoints.

#### Function Metadata Topic

All state change requests to a function(create/delete/update) are published to a special topic called
Function Metadata Topic (FMT).  Every message written to this topic is keyed by FQFN and topic
compaction is used to maintain only the latest update for each function. This prevents the topic
from growing too large.

Each worker consumes the FMT and uses the *Function Metadata Manager* to keep track of all the
metadata related to all submitted Pulsar Functions. The Function Metadata Manager uses the *Function
Metadata Topic* (FMT) as a replicated state machine to persist all updates to functions so that a
global state of functions can also be derived from the FMT. In this way, each worker knows about all
the metadata of all functions.

#### Membership Management and Assignment Leader

The task of function assignment aka which workers handle which instances of a function is determined
by the Membership Manager leader. A special topic called membership topic is used for this purpose.
Upon startup, each worker writes into the membership topic, indicating that it is joining the worker
ensemble. All workers subscribe to the membership topic in a failover subscription. This guarantees
that there is only one active consumer for this topic at any point. The active worker becomes the
leader and performs function assignment. In case of the leader fails, the failover subscription
mechanism built into Pulsar chooses another worker to be the leader. This way there is a guaranteed
leader despite worker failures.
The elected leader performs function assignment using the Scheduler Manager. Currently we do a
simple round robin assignment of function instances among all workers.

####  Assignment Topic

The assignment information is kept in a special topic called assignment topic. Anytime the leader
notices a create/delete/update in its Function Metadata Manager, it triggers the scheduler manager
to compute an assignment. The scheduler manager computes an assignment which is then written into
the assignment topic. Each assignment message contains all assignments for all functions and workers
at the point of time the assignment is computed.  Thus only the latest assignment update needs to be
preserved.  Workers will acknowledge all all previous assignments updates allowing them to be
garbage collected thus preventing the topic from growing large with old entries.

All workers subscribe to this assignment topic. In each worker the Function Runtime Manager listens
to the Assignment Topic for assignment updates.  When an assignment update is received, the Function
Runtime Manager updates its internal state that contains the global view of all assignments for all
workers and functions.  If the assignment update changes the assignment on the current worker, the
Function Runtime Manager materializes the new assignment via starting or stopping executing function
instances.

The diagram below (Figure 1.) is a depiction of the architecture of the Pulsar Function Worker.

[[img/functions-worker.png]]

1. User sends REST Server request
2. REST Server responds to user requests
3. Function Metadata Manager writes updates to FMT
4. Function Metadata Manager read updates from FMT
5. Scheduler Manager writes assignment updates to assignment topic
6. Function Runtime Manager reads assignment updates and materializes the new assignment if necessary
7. The Membership Manager uses the Coordination Topic for leader election
8. The Membership Manager uses the Coordination Topic for maintaining an active membership


Here is an example of a typical workflow of a Pulsar Function Worker:

1. A user submits request to the REST server to run a function. This request can be submitted to any
   worker, as the assignment of the function does not depend on which worker the user request is
   sent to.
2. The REST server will pass the request to the Function Metadata Manager, and the Function Metadata
    Manager will write that request into the Function Metadata Topic (FMT).
3. The Function Metadata Manager also listens for new entries in the FMT.  When the Function
    Metadata Manager receives a new message from the FMT.  It will examine the message to see if the
    message is out of date or not.  If the message is out of date, the message will be discarded. If
    not, the Function Metadata Manager uses the message to update its internal state that contains
    the global view of all functions that are running. Since every worker runs a Function Metadata
    Manager, every worker has a eventually consistent global view of all the state of all functions
    running.  Thus, read request like one that gets the status of a running function can be
    submitted to any worker.
4. When the Function Metadata Manager updates its internal state, the Scheduler Manager will also
   be triggered. Since there is an update to the system, a new schedule needs to be computed.  One
   worker, the leader (chosen through leader election), will execute a scheduling strategy, e.g.
   round robin, to compute a new assignment and that new assignment is written to the Assignment
   Topic.  The Membership Manager is used for maintaining a leader in the cluster as well as a list
   of all active workers.
5. The Function Runtime Manager listens to the Assignment Topic for assignment updates.  When an
   update arrives, the Function Runtime Manager updates its internal state that contains a global
   view of all assignments for every worker.  If the assignment update, changes the functions
   assignment it, the Function Runtime Worker will also start or stop function instances accordingly.

Pulsar Functions are not limited to be run via Pulsar Function Workers.  Pulsar Functions can also
be run via other schedulers such as Kubernetes.  The Pulsar Function Worker just provides an out of
box solution for users to run Pulsar Functions but should be in no way limit how and where
individual functions can be run.

### State Store

One of the most well known use cases for an event driven computing framework is to keep track of
something aka state. Typically this involves computing the state and saving/caching it in another
system. When using most of the other compute frameworks, one has to rely on some external service
to provide this functionality.

Pulsar uses Apache BookKeeper as the stream storage for persisting its messages. BookKeeper provides
a ledger based API that allows Pulsar to do so. Similarly BookKeeper has a built-in key value store
to store its meta-data information. Pulsar functions exposes this BookKeeper API to allow functions
to store any kind of persistent state. Since Pulsar already uses bookkeeper here is no additional
component to run and manage. This provides a unified message + storage solution for pulsar functions
to execute lightweight computation.

This key/value table service provides common key/value operations, such as Get/Put/Delete/Increment
operation, allowing pulsar functions to persistent its computation results (aka state) and
application can query these computation results via CLI tools, storage client or restful api.

#### Distributed Counter

Although Apache BookKeeper provides a generic key/value table service, currently we only expose
`Increment` operation to pulsar function in the first version. As what we have been seeing in the
real-time use cases (such as ETL, streaming analytics), distributed counting is the most common use
case, provide a built-in `counter` service is vastly simplifying people using pulsar function for
ETL, streaming analytics and various use cases.

#### API

Pulsar functions expose the state in the `Context` object which can be accessed in the function
method. The function writers can use the `incrCounter` to increment the amount of keys.

```java
/**
 * The counter object that can be used for counting.
 */
void incrCounter(String key, long amount);
```

The modification of the counter is applied globally and is available for queries after the execution of a pulsar function. Pulsar Functions provides a built-in CLI for querying the counters.

```shell
bin/pulsar-functions functions querystate --tenant <tenant> --namespace <namespace> \
            --function-name <function-name> --key <counter-key> [--watch]
```

#### Processing Guarantees

The function processing guarantee is also applied to the state updates. These guarantees include:
 * At-Most Once
 * At-Least Once
 * Effectively Once

The effectively once is basically achieved by at-least once processing and guaranteed server side
deduplication. This means a state update can happen twice, but the same state update will only be
applied once, the other duplicated state updates will be discarded at the server side.

#### Request Flow

Figure 2 illustrates the request flow of how pulsar functions update function state and how the user
can use the CLI tool to query the function state. Each pulsar function instance issues an increment
operation to the key/value table used by a pulsar function, which the increment operation will
increment the amount for a given key. All the increment operations are journaled in the bookkeeper,
and aggregated and materialized into a key/value table representation. The application can later use
the CLI tool or storage api for access the aggregated value for keys.

[[img/functions-state.png]]

#### Implementation

The state for each pulsar function is powered by a key/value table in Apache BookKeeper. The
key/value table is partitioned into N key ranges, each key range stores and serves a subset of keys.
Each key range stores its WAL and checkpoints as bookkeeper ledgers, and indexed in a local rocksdb
instance for caching and querying purpose.

See more details at BookKeeper [BP-30: Table Service](https://docs.google.com/document/d/155xAwWv5IdOitHh1NVMEwCMGgB28M3FyMiQSxEpjE-Y/edit#heading=h.56rbh52koe3f).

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
     * @param trigger The function to be called when its time to trigger the discover
     * @param sourceContext The source context associated with the source
     * The parameter passed to this trigger function is an optional description of the event 
     * that caused the trigger
     * @throws Exception throws any exceptions when initializing
     */
    void init(Map<String, Object> config, Consumer<String> trigger, SourceContext sourceContext) throws Exception;

    /**
     * Triggerer should actually start looking out for trigger conditions.
     *
     */
    void start();

    /**
     * Triggerer should stop looking out for trigger conditions.
     *
     */
    void stop();
}
```
