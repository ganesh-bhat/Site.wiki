[Reference video](https://www.safaribooksonline.com/videos/learning-path-kafka/9781491988961/9781491988961-video301659)

[Reference](https://kafka.apache.org/intro)

Whats unique about Kafka
* Messaging system
* Large number of consumers without any scalability issues
* Ad-hoc consumer
* Batch consumers ( Scheduled consumer )  
* Automatic recovery
* Kafka runs on cluster that can span across one or multiple data centers

Some usecases
* Communication between systems or components of a system
* Audit
* Source and target stream processing
* Metrics collection

Limitations/Not so good thins about Kafka
* Coding is must to use it, its not config only system, no ready made consumers or producers
* No data transformations
* No encryption, authorization, authentication


Kafka architecture and basic components
* Kafka Messages are stored as records in streams of categories called topics
* Kafka runs on cluster and nodes or servers are called Brokers
* Producers push messages
* Consumers pull/provided with messages
* Each record has key, value and timestamp


Kafka topic partitions
Topic can have multiple partitions
  - partition allows distribution of topics across brokers and also allows high throughput ( concurrency )
  - each message has id, called offset, while reading consumer speficies which offset to start reading from
  - Kafka maintains order of messages
  - One can identify each message uniquely using - topic, partition and message id
  - Each partition is a log file
  - Kafka maintains the data for particular amount of time, independent of consumed or not etc.
  - Kafka cluster durably persists all published records—whether or not they have been consumed—using a configurable retention period.
  - Each partition has multiple replica, called leader and follower on many servers - allows resiliency ( when node goes down )
 
Consumer group - set of consumers they will get portion of data. but not duplicate. This allows multiple threads consume data in parallel.

If different consumer wants same replica of data, then they should be in different consumer group

Kafka Core API
* Producer API allows an application to publish a stream of records to one or more Kafka topics.
* Consumer API allows an application to subscribe to one or more topics and process the stream of records produced to them.
* Streams API allows an application to act as a stream processor, consuming an input stream from one or more topics and producing an output stream to one or more output topics, effectively transforming the input streams to output streams.
* Connector API allows building and running reusable producers or consumers that connect Kafka topics to existing applications or data systems. For example, a connector to a relational database might capture every change to a table.

In Kafka the communication between the clients and the servers is done with a simple, high-performance, language agnostic TCP protocol

only metadata retained on a per-consumer basis is the offset or position of that consumer in the log

# Distribution
Each partition has one server which acts as the "leader" and zero or more servers which act as "followers". The leader handles all read and write requests for the partition while the followers passively replicate the leader. If the leader fails, one of the followers will automatically become the new leader. Each server acts as a leader for some of its partitions and a follower for others so load is well balanced within the cluster.

# Geo-Replication
Kafka MirrorMaker provides geo-replication support for your clusters. With MirrorMaker, messages are replicated across multiple datacenters or cloud regions. You can use this in active/passive scenarios for backup and recovery; or in active/active scenarios to place data closer to your users, or support data locality requirements

Kafka only provides a total order over records within a partition, not between different partitions in a topic. Per-partition ordering combined with the ability to partition data by key is sufficient for most applications. However, if you require a total order over records this can be achieved with a topic that has only one partition, though this will mean only one consumer process per consumer group.

## Start zookeeper first
bin/zookeeper-server-start.sh config/zookeeper.properties &

## Start first broker/server
Update the location for the log and start the broker
bin/kafka-server-start.sh config/server.properties &

## Start second broker/server
Update the location for the log and start the broker
Change the port value with port  = xyz ( different from first broker )
bin/kafka-server-start.sh config/server2.properties &

## Creating topics
bin/kafka-topics.sh --zookeeper localhost:2181 --create --topic first --partitions 2 --replication-factor 2

## Check the topic creation status
bin/kafka-topics.sh --zookeeper localhost:2181 --describe --topic first

## create console producer on the topic
bin/kafka-console-producer.sh --broker-list localhost:9092 --topic first

## create console consumer on differet window
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic first

( ideally we should use zookeer, but looks like that option was removed, not sure on the reason )

Now type in the console on producer end, consumer end must show the same.