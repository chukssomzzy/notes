
Measured data from sensor nodes are transmitted to the cloud application through a publisher-subscriber messaging protocol MQTT. 

## What is MQTT
MQTT is a messaging protocol i.e it was designed for transferring messages, and uses a publish and subscribe model.

![[Pasted image 20240217042031.png]]
Fig1: MQTT Publish Subscribe Model
### Important Points to Note About MQTT 

1. Clients **do not have addresses** like in email systems, and messages are not sent to clients.
2. Messages are **published to a broker on a topic**.
3. The job of an MQTT broker is to **filter messages** based on topic, and then **distribute them to subscribers**.
4. A client can receive these messages by subscribing to that topic on the same broker
5. There is **no direct connection** between a publisher and subscriber.
6. **All clients** can publish (broadcast) and subscribe (receive).
7. MQTT brokers do not normally store messages. 

Apache Kafka was used as a realtime broker between the message producer and Consumer. 
> There proposed architecture where able to handle 8000 messages per seconds. 

## Characteristics Of Design 
1. High Availability 
2. Elasticity 
3. A distributed Infastructure 
4. Reduced Latency and High Throughput

Thereby, a Real-time processing Event-Driven cloud-based Architecture (REDA) is designed based on message-driven reactive systems with a high value of resilience and scalability.


The AWS message broker is similar to the MQTT message broker, but it supports in addition HTTPS or MQTT over the WebSocket protocols to publish messages. 

### Processing In AWS IOT
When the message arrives to the AWS IoT, the user can apply same high level tasks such as filtering messages, inserting or updating data in the database or same low level tasks such as data processing or data mining

**Function Of Data Processing** 
Data processing may involve various processes, including:

- [Validation](https://en.m.wikipedia.org/wiki/Data_validation "Data validation") – Ensuring that supplied data is correct and relevant.
- [Sorting](https://en.m.wikipedia.org/wiki/Sorting "Sorting") – "arranging items in some sequence and/or in different sets."
- [Summarization(statistical)](https://en.m.wikipedia.org/wiki/Summary_statistic "Summary statistic") or [(automatic)](https://en.m.wikipedia.org/wiki/Automatic_summarization "Automatic summarization") – reducing detailed data to its main points.
- [Aggregation](https://en.m.wikipedia.org/wiki/Aggregate_data "Aggregate data") – combining multiple pieces of data.
- [Analysis](https://en.m.wikipedia.org/wiki/Statistical_analysis "Statistical analysis") – the "collection, [organization](https://en.m.wikipedia.org/wiki/Organization "Organization"), analysis, interpretation and presentation of data."
- [Reporting](https://en.m.wikipedia.org/wiki/Operational_reporting "Operational reporting") – list detail or summary data or computed information.
- [Classification](https://en.m.wikipedia.org/wiki/Data_classification_(business_intelligence) "Data classification (business intelligence)") – separation of data into various categories.

### Data Mining 

Data mining involves six common classes of tasks:[[5]](https://en.m.wikipedia.org/wiki/Data_mining#cite_note-Fayyad-5)

- [Anomaly detection](https://en.m.wikipedia.org/wiki/Anomaly_detection "Anomaly detection") (outlier/change/deviation detection) – The identification of unusual data records, that might be interesting or data errors that require further investigation due to being out of standard range.
- [Association rule learning](https://en.m.wikipedia.org/wiki/Association_rule_learning "Association rule learning") (dependency modeling) – Searches for relationships between variables. For example, a supermarket might gather data on customer purchasing habits. Using association rule learning, the supermarket can determine which products are frequently bought together and use this information for marketing purposes. This is sometimes referred to as market basket analysis.
- [Clustering](https://en.m.wikipedia.org/wiki/Cluster_analysis "Cluster analysis") – is the task of discovering groups and structures in the data that are in some way or another "similar", without using known structures in the data.
- [Classification](https://en.m.wikipedia.org/wiki/Statistical_classification "Statistical classification") – is the task of generalizing known structure to apply to new data. For example, an e-mail program might attempt to classify an e-mail as "legitimate" or as "spam".
- [Regression](https://en.m.wikipedia.org/wiki/Regression_analysis "Regression analysis") – attempts to find a function that models the data with the least error that is, for estimating the relationships among data or datasets.
- [Summarization](https://en.m.wikipedia.org/wiki/Automatic_summarization "Automatic summarization") – providing a more compact representation of the data set, including visualization and report generation.

## Event Driven Architecture 

An event-driven architecture is commonly used in advanced micro-services-based applications by relying on events to communicate between decoupled services. Generally, the internal event-driven architecture includes the event producer (publisher), event manager and event consumer (subscriber).

> The subscriber is the entity related to generate events, which can be either affected by the events or integrated to process events.


