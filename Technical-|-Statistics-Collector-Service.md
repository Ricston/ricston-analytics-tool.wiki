###Introduction
As documented in the Architectural Overview, the purpose of the Statistics Collector Service is to collect data through the JMX interface and store it in Elastic Search for later retrieval.
Architecture

The Statistics Collector Service is built as a Spring application. A series of collectors use JMX to collect statistical data and convert it into a data model. Once the data is available as Java beans, Jackson is used to transform this data into JSON and uploaded to Elastic search using the bulk API.

###JMX
All statistical data is collected through the JMX API. To help with connectivity, a class _com.ricston.statistics.jmx.Connector_ was developed. This takes care to connect with JMX given a host, port and path. Currently, authentication is not supported.

Connection is established by calling the method connect(). Once connected, an instance of _javax.management.MBeanServerConnection_ is kept and made available through the getter. This instance is used by all collectors to be able to query JMX and retrieve the respective data.

In the Statistics Collector Service, an instance of _com.ricston.statistics.jmx.Connector_ is configured in the Spring configuration XML spring-context.xml so that properties can be used for host, port and path. These properties are configured through collector.properties, and look like the following:
collector.properties

```
jmx.host=localhost
jmx.port=1099
jmx.path=server
```

###Collectors
Collectors are the classes that make the actual collection from JMX. If you need to collect more data through JMX, all you have to do is write a new collector.

All collectors must inherit _com.ricston.statistics.collector.AbstractCollector_, and must implement the following method:

```java
public abstract List<? extends AbstractCollectorStatistics> collect(MBeanServerConnection mbeanServer) throws IOException, MalformedObjectNameException, AttributeNotFoundException, InstanceNotFoundException, MBeanException, ReflectionException;
```

This method is where the actual collection should happen. An instance of javax.management.MBeanServerConnection will be passed as parameter which can be used to query the JMX API. A list of AbstractCollectorStatistics should be returned. The following shows an example of a simple collector, the _com.ricston.statistics.collector.OperatingSystemCollector_.

```java
@Component
public class OperatingSystemCollector extends AbstractCollector{
     
    /**
     * Collect statistics for open file descriptor count
     */
    @Override
    public List<OperatingSystem> collect(MBeanServerConnection mbeanServer) throws IOException, MalformedObjectNameException, AttributeNotFoundException, InstanceNotFoundException, MBeanException, ReflectionException{
        logger.debug("Collecting operating system statistics");
         
        List<OperatingSystem> stats = new ArrayList<OperatingSystem>();
         
        ObjectName objectName = new ObjectName(ManagementFactory.OPERATING_SYSTEM_MXBEAN_NAME);
        OperatingSystem stat = new OperatingSystem();
        stat.setName("OperatingSystem");
        stat.setOpenFileDescriptorCount((Long)mbeanServer.getAttribute(objectName, "OpenFileDescriptorCount"));
        stats.add(stat);
         
        logger.debug("Collecting open file descriptor count statistics completed");
        return stats;
    }
     
}
```

As you can see from the above collector, MBeanServer is used to get the number of open file descriptors. Once the data is retrieved, a collector model class OperatingSystem is created to store this data, and returned back forming part of a list. In this case, we are collecting one single piece of data, hence our list only contains one element.

One very **IMPORTANT** detail that must be noticed here is that the collector is annotated using _@Component_. Once the collector is annotated, Spring will auto-wire this collector so that data will be collected later by a different class which is explained below (Main Collector). Furthermore, Spring will only look into package _com.ricston.statistics_ for auto-wiring.

Hence, to write a collector, 3 things must be kept in mind:
* should extend _com.ricston.statistics.collector.AbstractCollector_
* should be annotated using _@Component_
* must belong to package _com.ricston.statistics_

###Model & JSON
All the collected data will eventually be written in Elastic Search, but first, it is converted to JSON. _com.ricston.statistics.json.StatisticsToJson_ is the class responsible for converting data to JSON, however, it important to notice that the classes which represent the model, MUST extend _com.ricston.statistics.model.AbstractCollectorStatistics_. This is the same class that all collectors (explained above) have to return.

The AbstractCollectorStatistics class contains 3 important properties that all collectors are required to have:
* name
* type
* timestamp

Each collector can add any property to the above list, for example, the Garbage model adds 2 properties:
* collectionCount
* collectionTime

Every property is required to have getters and setters, otherwise the transformer mention above will not be able to include the property when converting the class into JSON.

###Main Collector
The main collector class _com.ricston.statistics.main.Collector_ is the one responsible for collecting all data from all existing collectors in the classpath. All collectors that satisfy the requirements mentioned above will be automatically auto-wired into the main collector class by Spring. The main collector class will:
* open connection with JMX using the auto-wired _com.ricston.statistics.jmx.Connector_ class
* loop through all auto-wired collectors and call _collect(MBeanServer)_
* close JMX connection
* return a Map of Lists of all collected statistics _Map\<StatisticsType, List\<? extends AbstractCollectorStatistics\>\>_

###Elastic Search Upload
Uploading to Elastic Search is the responsibility of the class _com.ricston.statistics.main.ElasticSearchUpload_. Host and port of Elastic Search are retrieved from properties in collector.properties:

```
elasticsearch.host=localhost
elasticsearch.port=9200
```

Elastic Search Upload uses Apache Commons HTTP Client to perform the HTTP requests. It has 2 main methods to upload the data:
* _uploadData(AbstractCollectorStatistics stat)_
  * given one single statistic, convert to JSON using com.ricston.statistics.json.StatisticsToJson and upload to Elastic Search using Apache HTTP Client
* _uploadBulkData(StatisticsType type, List\<? extends AbstractCollectorStatistics\> stats)_
  * given a list of statistics, and what statistic type the list contains, convert to JSON using _com.ricston.statistics.json.StatisticsToJson_, and upload to Elastic Search using the bulk API using Apache HTTP Client

###Schedule
All the above logic is tied together in the class com.ricston.statistics.schedule.CollectAndUpload. This class uses cron to kick off the logic. The cron expression is configurable in collector.properties as follows:

```
cron=0/1 * * * * ?
```

The above cron expression is configuring the collector to execute every second.
Having documented all the logic above, the job of this class is now very simple, and it can be described in a few steps:
* call _collectAllStatisticalData()_ on the main collector to retrieve the JMX data from all collectors
* call _uploadBulkData()_ on the Elastic Search Upload for each statistic type (loop)

That's it, job is done.

###Main
The main class _com.ricston.statistics.main.Main_ is the class that kicks off the application. Here, the Spring context is loaded and started. Also a shutdown hook is registered so that the Spring context is gracefully closed.

###Tanuki Wrapper & Packaging
To be able to easily install the application as a service in many commonly known operating systems, Tanuki Wrapper is used http://wrapper.tanukisoftware.com.

"The Java Service Wrapper enables a Java Application to be run as a Windows Service or UNIX Daemon. It also monitors the health of your Application and JVM."

The wrapper is already configured and is available as part of the GIT repository under the folder tanuki-wrapper. This contains all the files and configuration necessary to execute our Statistics Collector Service. When building the Statistics Collector Service, Maven is configured such that first it builds and packages the Statistics Collector Service itself, and then using an assembly, it copies over the wrapper files to produce the final ZIP. The zip will be available in the target directory of the Statistics Collector Service. To build the Statistics Collector Service, simply execute the following command:

```
mvn package
```