###Introduction

The Data Analysis connector is a DevKit connector written to collect data from within Mule flows to be used later for statistical analysis. The main idea is to let the user/developer choose what data to collect from within the Mule flows. Instead of collect the whole payload, which might contain sensitive data, the user/developer choses what data to store. Also, who better knows the data flowing in the flows?
The connector is written with the help of DevKit (http://www.mulesoft.org/documentation/display/current/Anypoint+Connector+DevKit).

###Architecture
The following list denotes main requirements that needed to be solved with this connector:
* Allow the user to choose when and what data to collect
  * possibly none, once, or many times in the same flow
* Data should be collected by the Collector Service in the same way as other data is collected, i.e. through JMX
* Data collection should not have a major impact on performance
* Data collection should not have a major impact on heap usage
* Data should not be lost even if the collector service is down

###DevKit
To solve the first requirement, this project was implemented as a DevKit project. The final result is a Mule connector that can be installed in Anypoint Studio and dragged within Mule flows on request. The connector has 1 single operation, which is collect-for-analysis, and accepts 2 parameters, the KPI name, and the data to be stored in the form of a Java Map. The following is an example configuration.
Data Analysis Connector Usage

```
<flow name="UnsecureServiceFlow" doc:name="UnsecureServiceFlow">
    <http:inbound-endpoint host="${service.host}" port="${service.port}" path="register/unsecure" doc:name="HTTP" exchange-pattern="request-response"/>
    <cxf:jaxws-service serviceClass="com.ricston.component.IRegistration" doc:name="CXF" />
    <dataanalysis:collect-for-analysis config-ref="DataAnalysis" doc:name="DataAnalysis Age" kpiName="age" >
        <dataanalysis:data ref="#[['name' : payload.name, 'age' : payload.age]]"/>
    </dataanalysis:collect-for-analysis>
    <component class="com.ricston.component.Registration" doc:name="Java"/>
</flow>
```

And the flow looks like the following:

![](http://ricston.com/blog/wp-content/uploads/2015/04/Screen-Shot-2014-12-22-at-13.50.23.png)

###Map DB
To solve requirements 3, 4 and 5, a way had to be devised in such a way that collected data is temporary stored on disk, but preferably asynchronously. This will lower the memory footprint especially when bursts of messages come in, or when the collector service is down for maintenance or other reasons. Also the asychronicity will reduce the impact on performance. There were several options available to solve these issues, for example using an embedded database such as H2 (http://www.h2database.com), but the chosen method was to use the Map DB (http://www.mapdb.org) library.

Map DB is a library that offers storing data on disk just like a database, but the data does not need to be translated into tables. Instead, you create persistent data structures such as lists, queues, stacks ... and Map DB takes care of all the persistency while you enjoy the ease of use of the normal data structures. Since the data finally has to be returned back as Java objects through JMX, using Map DB avoids the need of having to first translate the data from Java objects to database structures, and then back to Java objects before sending them over JMX. Map DB can also be configured such that the "insert" statements are asynchronous. This fits our scenario perfectly.

Map DB is initialised on startup of the connector. The procedure is as follows:
* Create a directory for persistency if it does not already exist
  * $MULE_HOME/.mule/dataanalysis/<application name>
* Start Map DB using file mapdb.dat with the following configuration:
  * transactions disabled
  * asynchronous writes
  * commit file sync disabled
* If it was the first time, mapdb.dat will be created
* If it was not the first time, mapdb.dat will be analysed for existing data
* If startup fails, it means mapdb.dat is corrupted in this case:
  * the current file is backed up by renaming it using a UUID
  * a new mapdb.dat file is created

Remember that with Map DB, we are trying to achieve the best performance with minimum data loss possible. While we try to achieve this, in some cases like a hard restart, mapdb.dat might become corrupted. In this case, the corrupted file is backed up and a new mapdb.dat is created. While we understand that this data is important, it is also considered as NON critical (which is why this approached was chosen).

On shutdown, the Map DB engine is gracefully closed.

The collect-for-analysis processor, creates a persistent Map DB stack for each KPI name. When data needs to be stored, the stack is retrieved from KPI, and the Map (KPI data) is added to the stack.
When the Collector Services asks for the data, the getData() (see below) method will loop through all stacks and drain them one by one into a List of Maps to be consumed by the Collector Service.

###JMX
The Collector Service will collect the statistical data through JMX. On startup, the connector registers itself with the platform MBean service as: 

```
Mule.<application name>:type=com.ricston.dataanalysis,name=kpi
```
One method is exposed over JMX:

```
List<Map<String,Object>> getData()
```

This will show as a JMX attribute Data. This method will loop through all Map DB stacks and drain them one by one into a List of Maps to be consumed by the Collector Service.

###Packaging
This connector is built with Maven, hence a simple Maven command initiates the whole build, and packaging will be complete and available in the target directory. Package the connector using:

```
mvn package
```

The final packaging includes:
* Java JAR file
  * includes all the compiled classes
* Update site ZIP
  * includes the plugin to be installed within Anypoint Studio

###Tests
Automated Unit tests are available in src/test/java with the configuration file available in src/test/resources. The test will run a couple of flows with the collect-for-analysis processor set up, and the data within Map DB is retrieved using the getData() method and checked to confirm it was collected as expected.