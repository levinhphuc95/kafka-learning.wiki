Welcome to the kafka-learning wiki!

## Topic: a particular stream of data
- Like a table in a database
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

## Producers
- Producers write data to topics
- Producers know to which partition to write to (and which Kafka broker has it)
- In case of Kafka broker failures, Producers will automatically recover
- **Message keys**:
	- Producers can choose to send a key with the message (string, number, binary...)
	- If key=null, data is sent round robin
	- If key != null, then all messages for that key will always go to the same partition (hasing)
	- A key are typically sent if you need message ordering for a specific field
	![5cf6564a809dc1c9866e887a04bf4ce5.png](:/a1cfc6479511465ea8377525ff980939)
- **Kafka message Serializer**
	- Kafka only accepts bytes as an input from producers and sends bytes out as an output to consumers
	- Message Serialization means transforming objects/data into bytes
	- Common Serializers
		- String (incl. Json)
		- Int, Float
		- Avro
		- Protobuf
## Consumers
- Consumers read data from a topic - pull model
- Consumers automatically know which broker to read from
- In case of Kafka broker failures, Consumers know how to recover
- Data is read in order from low to high offset **within each partitions**
- **Consumer Deserializer**
	- Revert process of serialization
	- The serialization/deserialization type must not change during a topic lifecycle (create a new topic instead)
- **Consumer Groups**
	- All the consumers in an application read data as a consumer groups
	- Each consumer within a group reads from exclusive partitions
	- If you have more consumers than partitions, some consumers will be inactive
- **Multiple Consumers on one topic**
	- It acceptable to have multiple consumer groups on the same topic
- **Consumer Offsets**
	- Kafka stores the offsets at which a consumer group has been reading
	- The offsets commited are in Kafka topic named **__consumer_offsets**
	- When a consumer in a group has processed data received from Kafka, it should be periodically committing the offsets (the Kafka broker will write it to **__consumer_offsets**, not the gourp itself)
	- If a consumer dies, it will be able to read back from where it left off thanks to the committed consumer offsets
	- By default, Java Consumers will automatically commit offsets (at least once)
	- There are 3 delivery semantics if you choose to commit manually
		- At least once (usually preferred)
			- Offsets are commited after the message is processed
			- If the processing goes wrong, the message will be read again
			- This can result in duplicate processing of messages. Make sure your processing is **idempotent** (processing again the message wont't impact the systems)
		- At most once
			- Offsets are commited as soon as messages are received
			- If the processing goes wrong, some messages will be lost (they won't be read again)
		- Exactly once
			- For Kafka => Kafka workflows: use the Transactional API (easy with Kafka Stream API)
			- For Kafka => External System workflows: use an **idempotent** consumer
## Kafka broker
- A Kafka cluster is composed of multiple brokers (servers)
 ![7463667c0167ce402f3e482dca17f03a.png](:/707845d0d6234f0baa89fa9ab0f59d89)
 -  You only need to connect to one broker, and the Kafka clients will know how to be connected to the entire cluster
 -  Each broker knows about all brokers, topics and partitions (metadata)

## Topic replication factor
- Topic should have a replication factor > 1 (usually between 2 and 3, incase a broker is down, another broker can serve the data)
![5b00b229f24eae636bf8b2d4ca2d95a0.png](:/ccf3afcf96c041489894e5884b148bed)
- At any time only one broker can be a leader for a given partition, producers can only send data to the broker that is leader of a partition
- Since Kafka 2.4, it is possible to configure consumers to read from the closest replical, this may help improve latency, and also decrease network costs if using the cloud
