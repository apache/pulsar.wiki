- Status: Draft
- Author: Penghui Li
- Discussion Thread:
- Pull Request: 

## Motivation
In Key_shared subscription, there can be more consumers than partitions and the messages of the same key are routed to one consumer of the subscription in order.

Currently,  changes of membership in Key_shared subscription will result in hash range reassign of active consumers, it means changes of membership lead to changes of key's owner consumer.

This proposal aims to introduce sticky consumer  based on Key_shared subscription. Sticky consumer allows more consumers than partitions and the same key message distribution order guarantee. The difference between sticky consumer is a consumer will be responsible for fixed keys and this can be specified by the user. Changes of membership in subscription does not cause the key's consumer change.

Many scenarios can take advantage of this feature, here are a few examples detailing how to take advantage of this feature.

**Consumer grayscale release**

Enterprise applications are constantly being updated to optimize the business or user experience, and consumers are constantly optimising. Enterprises often need to verify the effect of optimization through grayscale publishing, and the consumer can use this feature to get convenience.
With sticky consumer:
Create a Key_shared subscription hash range size 100.
Old consumer consume messages from slots  [0 - 98] .
New consumer consume messages from slot [99 - 99].
Without sticky consumer:
Create 2 subscriptions with different subscription name and consumer implements its own filter.
Compare these two ways, with sticky consumer avoiding wasted resources for repeated message delivery and bringing convenient tools to developers.

## Approach
Introducing exclusive key hash range mechanism to approach sticky consumer. While a new subscription create, a new fixed size key hash range container will create.

![image](https://user-images.githubusercontent.com/12592133/68456339-786c2980-0238-11ea-893b-58a1d55fc044.png)

There are three areas in the illustration, the yellow area represents consumer-1 responsible for the consumption of messages which routing to this range, the blue area represents consumer-2 responsible for the consumption of messages which routing to this range and the grey area represents this range not yet assigned.

The routing of the message is determined according to the key of the message, is obtained by modulo operation of the total size of the hash ranges and hash of the key. The message has two keys: partition key and ordering key, ordering key has higher priority on message routing than partition key. But ordering key is not required, if no ordering key is specified, it will be routed according to the partition key.

While a new consumer attempt to connect, the following situation will reject consumer:
1. All hash range is assigned to consumers
2. New consumer without responsible hash range
3. The responsible range of new consumer overlaps with the range that the existing consumer is responsible for.
4. New consumer with an invalid slot

While consumer successfully establishes a connection and assign hash range, broker start dispatch messages to the consumer in order.

While a consumer disconnected, hash range assigned to this consumer will change to unassigned state.

![image](https://user-images.githubusercontent.com/12592133/68456438-b701e400-0238-11ea-98f7-ce9c9840e0be.png)

As shown in the illustration, consumer-1 disconnected from broker and the range consumer-1 responsible for changed to unassigned state. The Broker will no longer continue to dispatch messages to this hash range until a new consumer is added and the hash range assigned to it.

Here is a simple usecase :
User create 3 consumers to subscribe a topic with Key_shared subscription and configured with sticky consumer, the subscription with 10 hash range size and consumer-1 consume messages from hash range [0 - 3], consumer-2 consume messages from hash range [4 - 5] and consumer-3 consume messages from hash range [6 - 9].

![image](https://user-images.githubusercontent.com/12592133/68456464-c8e38700-0238-11ea-8d92-378b0a70f7f2.png)

The illustration shows the situation of message routing.

Hash range being unassigned state for a long time will affect the entire message distribution. Broker read entries from mledger and dispatch it to the consumer responsible for the hash range. We need more mechanisms if the not yet entire hash range assigned:
1. Dispatch messages only when all hash range are assigned to consumers.
2. Add a new container to pending the message ids which has no consumer select.

The first way is simpler and the overhead is very low, but messages dispatching will be blocked until entire hash range assigned to consumers. The second way need more memory overhead and can provide a certain buffering effect in the time. We need to make tradeoffs.

## Changes
### Protocol
```proto
message KeySharedMeta {
    required KeySharedMode keySharedMode = 1;
    repeated IntRange hashRanges = 2;
}

enum KeySharedMode {
    AUTO_SPLIT = 0;
    STICKY = 1;
}

message CommandSubscribe {
	optional KeySharedMeta keySharedMeta = 16;
}
```

### Client API

```java
client.newConsumer.keySharedPolicy(KeySharedPolicy.sticky()
	.ranges(Range.of(0, 3), Range.of(6, 9))
).subscribe();
```

represent consumer responsible for hash range [0 - 3] and [6 - 9]

