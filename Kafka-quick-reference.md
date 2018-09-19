[Reference video](https://www.safaribooksonline.com/videos/learning-path-kafka/9781491988961/9781491988961-video301659)

Whats unique about Kafka
* Messaging system
* Large number of consumers without any scalability issues
* Ad-hoc consumer
* Batch consumers ( Scheduled consumer )  
* Automatic recovery

Some usecases
* Communication between systems or components of a system
* Audit
* Source and target stream processing
* Metrics collection

Why not use Kafka
* Coding is must to use it, its not config only system, no ready made consumers or producers
* No data transformations
* No encryption, authorization, authentication


Kafka architecture and basic components
* Messages are (organized) sent into topics
* Kafka runs on cluster and nodes or servers are called Brokers
* Producers push messages
* Consumers pull/provided with messages

Kafka topic partitions
Topic can have multiple partitions
  - partition allows distribution of topics across brokers and also allows high throughput ( concurrency )
  - each message has id, called offset, while reading consumer speficies which offset to start reading from
  - Kafka maintains order of messages
  - One can identify each message uniquely using - topic, partition and message id
  - Each partition is a log file
  - Kafka maintains the data for particular amount of time, independent of consumed or not etc.
  - Each partition has multiple replica, called leader and follower on many servers - allows resiliency ( when node goes down )
 
Consumer group - set of consumers they will get portion of data. but not duplicate. This allows multiple threads consume data in parallel.

If different consumer wants same replica of data, then they should be in different consumer group







