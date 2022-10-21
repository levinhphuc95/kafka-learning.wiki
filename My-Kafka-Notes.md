Welcome to the Kafka-learning wiki!

## Topic: a particular stream of data
- Like a table in a database (without all the constraints)
- You can have as many topics as you want
- A topic is identified by its **name**
- Any kind of message format
- The sequence of messages is called a **data stream**
- You **cannot query** topics, instead, use Kafka Producers to send data and Kafka Consumers to read the data

## Partitions and offsets
- Topics are split in **partitions**
	- Messages within each partition are ordered
	- Each message within a partition gets an incremental id, called **offset**
- **Kafka topics** are **immutable**: once data is written to a partition, it cannot be changed
- Data is **kept** only for a **limited time** (default is one week - configurable)
- Data is **assigned randomly** to a partition **unless a key is provided**

![Screenshot from 2022-10-21 09-35-28](https://user-images.githubusercontent.com/72752302/197098221-e151dd15-6b97-4609-8b39-3ae53d7aea50.png)

## Producers
- Producers write data to topics
- Producers know to which partition to write to (and which Kafka broker has it)
- In case of Kafka broker failures, Producers will automatically recover
- **Message keys**:
	- Producers can choose to send a key with the message (string, number, binary...)
	- If key=null, data is sent round-robin
	- If key != null, then all messages for that key will always go to the same partition (hashing)
	- A key is typically sent if you need message ordering for a specific field
	
![Screenshot from 2022-10-21 09-39-30](https://user-images.githubusercontent.com/72752302/197098680-08d3903b-deed-4df9-8089-cdbc049ff44b.png)

- **Kafka message Serializer**
	- Kafka only accepts bytes as input from producers and sends bytes out as output to consumers
	- Message Serialization means transforming objects/data into bytes
	- Common Serializers: String (incl. Json), Int, Float, Avro, Protobuf

- **Producer Acknowledgment**
	- acks=0: Producer won't wait for an acknowledgment (possible data loss)
	- acks=1: Producer will wait for leader acknowledgment(limited data loss)
	- acks="all": Leader + replicas acknowledgment (no data loss)

## Consumers
- Consumers read data from a topic - pull model
- Consumers automatically know which broker to read from
- In case of Kafka broker failures, Consumers know how to recover
- Data is read in order from low to high offset **within each partition**

![Screenshot from 2022-10-21 09-50-28](https://user-images.githubusercontent.com/72752302/197099891-85676030-6835-4cb0-8391-d11da81b7df8.png)

- **Consumer Deserializer**
	- Revert the process of serialization
	- The serialization/deserialization type must not change during a topic lifecycle (create a new topic instead)
- **Consumer Groups**
	- All the consumers in an application read data as a consumer group
	- Each consumer within a group reads from exclusive partitions
	- If you have more consumers than partitions, some consumers will be inactive
- **Multiple Consumers on one topic**
	- It acceptable to have multiple consumer groups on the same topic

![Screenshot from 2022-10-21 09-53-20](https://user-images.githubusercontent.com/72752302/197100376-fd9f5367-c7f2-4c17-84fa-d862bebd1567.png)

- **Consumer Offsets**
	- Kafka stores the offsets at which a consumer group has been reading
	- The offsets committed are in the Kafka topic named **__consumer_offsets**
	- When a consumer in a group has processed data received from Kafka, it should be periodically committing the offsets (the Kafka broker will write it to **__consumer_offsets**, not the group itself)

	- If a consumer dies, it will be able to read back from where it left off thanks to the committed consumer offsets
	- By default, Java Consumers will automatically commit offsets (at least once)
	- There are 3 delivery semantics if you choose to commit manually
		- At least once (usually preferred)
			- Offsets are committed after the message is processed
			- If the processing goes wrong, the message will be read again
			- This can result in duplicate processing of messages. Make sure your processing is **idempotent** (processing again the message won't impact the systems)
		- At most once
			- Offsets are committed as soon as messages are received
			- If the processing goes wrong, some messages will be lost (they won't be read again)
		- Exactly once

![Screenshot from 2022-10-21 10-07-14](https://user-images.githubusercontent.com/72752302/197102142-3dc65e6d-17be-4657-acf7-f6c16abce995.png)

## Kafka broker
 - A Kafka cluster is composed of multiple brokers (servers)
 -  You only need to connect to one broker, and the Kafka clients will know how to be connected to the entire cluster
 -  Each broker knows about all brokers, topics, and partitions (metadata)

![Screenshot from 2022-10-21 10-15-14](https://user-images.githubusercontent.com/72752302/197103290-0a32b1a1-cee3-4169-b90c-1db50a695ddc.png)

![Screenshot from 2022-10-21 10-40-11](https://user-images.githubusercontent.com/72752302/197106364-c28fa0ec-58c6-4410-873b-8aa736291f3a.png)

## Topic replication factor
- Topic should have a replication factor > 1 (usually between 2 and 3, in case a broker is down, another broker can serve the data)

![Screenshot from 2022-10-21 10-18-57](https://user-images.githubusercontent.com/72752302/197103651-efbae1df-d9c6-4b95-a8dd-45c11534a3fe.png)

- At any time only one broker can be a leader for a given partition, producers can only send data to the broker that is the leader of a partition
- Since Kafka 2.4, it is possible to configure consumers to read from the closest replica, this may help improve latency, and also decrease network costs if using the cloud


## Kafka Stream API
- Kafka Streams is a client library for processing and analyzing data stored in Kafka.

Read more about Kafka Stream API:
https://kafka.apache.org/33/documentation/streams/core-concepts

![Kafka Stream](https://www.baeldung.com/wp-content/uploads/2021/06/Screenshot-2021-05-28-at-10.14.34.png)
