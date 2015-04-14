### Introduction

Side note: In this introduction, we use Mule as the system to be monitored. Its important to notice that RAT can monitor not just Mule, but practically any system that runs on top of a JVM.

The Mule Management Console is Mule's solution to monitor and manage Mule instances. MMC offers a wide variety of features which our ELK solution will not touch, such as:

* Deploying applications to Mule instances
* Start and stopping Mule instances
* Start and stopping Mule flows/endpoints
* Setting up/disbanding a Mule cluster
* Debugging Mule flows

However, our RAT solution offers some features which either MMC does not provide, or the current support is minimal. These include:

* A very extensive store of historic data
  * MMC graphs only show up to a couple of hours
* Data reliability
  * Elastic Search can be very easily clusterable to perform data replication
* Data can be easily extracted and used for other projects
  * All data is store in Elastic Search and can be easily queried using a REST API
* Cool and visual dashboards
* Configurable dashboards
* Queries can be applied to show different data in graphs
  * Real time
* No need for a server
  * MMC requires Tomcat, while Kibana is a client application written with Javascript, RequireJS, AngularJS ...
* Log analysis

The following image shows an example of one of the dashboards we have set up in Kibana to show information about Mule flows.

![](http://ricston.com/blog/wp-content/uploads/2015/04/Screen-Shot-2014-12-18-at-15.09.31.png)

### Modules
The statistics collector is split into several modules, each modules is define here below with a very short description of its job.

* The statistics collector service
  * A spring application that polls data from JMX and stores the data in Elastic Search
  * The agent
* Elastic Search
  * very fast no SQL database based on Apache Lucene
  * http://www.elasticsearch.org
* Logstash
  * monitors log files, parses and stores them in Elastic Search
  * http://logstash.net
* Kibana
  * a very nice UI to display nice graphs using data from Elastic Search
  * http://www.elasticsearch.org/overview/kibana/
* Data Analysis Connector
  * can be added to Mule applications to collect data
  * developer chooses at which point data collection should happen
  * developer chooses which data exactly to collect (using Mule expressions)

The following diagram shows a high level architecture of the whole system.

![](http://ricston.com/blog/wp-content/uploads/2015/04/Screen-Shot-2014-12-22-at-19.01.31.png)

Mule runs on top of a JVM. The JVM exposes data such as memory sizes, CPU usage ... through JMX. Mule also exposes a lot of data through JMX such total messages through flows ... All of this data is collected using the statistics collector. This is a simple Java application which can be installed as a service. It polls the JMX interface every 1 second by default (can be easily configured), and once the data is at hand, it uses the Elastic Search bulk API to upload all the information.
Logstash can also be used to analyse the log files Mule writes. Logstash will monitor all log files, and on change, every line will be parsed into several pieces, such as:

* log level
* date and time
* class name
* log line
* host
* log file name

Once all the data is retrieved from the log file, this data is uploaded straight to Elastic Search.
Kibana is our UI. Kibana is a cool dashboarding tool written entirely in Javascript that integrates very nicely with Elastic Search. All the data collected through either the statistics collector agent, or LogStash, can be viewed through Kibana. Graphs can be drawn around this data too, such as the image shown above.
The final missing piece is the Data Analysis Connector. This is a connector that can be used within any Mule flow. It is up to the desecration of the developer to make use of this connector. Our tool will **NOT** automatically collect any payload information. This is due to some sensitive data that might be flowing through your Mule flows. Apart from that, the developer of the Mule application knows exactly what type of data flows through the application, and he is the best to judge what data should and should not be collected.

### JMX

Since all data is collected through JMX, it is very important that JMX is enabled in Mule. The following is a very simple configuration that shows how to enable JMX within your Mule application:

```
<?xml version="1.0" encoding="UTF-8" ?>
<mule xmlns="http://www.mulesoft.org/schema/mule/core"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:spring="http://www.springframework.org/schema/beans"
xmlns:management="http://www.mulesoft.org/schema/mule/management"
xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-current.xsd
http://www.mulesoft.org/schema/mule/core http://www.mulesoft.org/schema/mule/core/current/mule.xsd
http://www.mulesoft.org/schema/mule/management http://www.mulesoft.org/schema/mule/management/current/mule-management.xsd">
 
  <management:jmx-default-config port="1099"/>
 
</mule>
```

### Versions
The following software versions were used for implementation and testing.

| Software       | Version |
| -------------- | -------------- |
| Elastic Search | 1.2.1 |
| Logstash       | 1.4.2 |
| Kibana         | 3.1.0 |