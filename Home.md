# RAT Ricston Analytics Tool

In today’s world, business is not just about selling a product. It is much more complicated than that. Analysing the market to be able to target your products to the right consumers will give you a much better result than just “shooting in the dark”. Marketing needs to be focused so that you don’t spend money on advertising to irrelevant audiences.

This is what RAT is all about. It’s a tool to help you analyse your data in your IT systems to be able to use it to your advantage. In real-time! It can also help the operations team to monitor your IT systems.

### What are the advantages of RAT?

* It’s based on open source and is easy to implement
* It presents data visually and instantly
* It serves the needs of operations, marketing and IT teams

### How does it work?

RAT is based on 4 components:

* Elastic Search
* Log Stash
* Kibana
* Statistics Collector

The first three components are off the shelf open source products.

Elastic Search is a fast no-SQL database based on the Lucene indexing engine. Connections to Elastic Search are made through a REST interface using JSON rather than through a database driver. It supports clustering and sharing.

Log Stash is a tool to monitor logs. It can monitor log files, parse and then store them in a different location for analysis. Log Stash can be very easily connected to Elastic Search to store the parsed logs.

Kibana is the visual component. It can be very easily configured to connect with Elastic Search, pull the data from it and represent it in graphs and charts. Creating dashboards in Kibana is very easy, and each of the dashboards look great.

The Statistics Collector is a bespoke product built by Ricston to collect statistics from any Java VM through JMX. The collected information is stored in Elastic Search for later analysis. Out of the box it comes with all the default JVM configuration. It collects information such as garbage collection, memory pools, CPU usage… RAT also provides pre-configured dashboards that can visualise this information, and it all happens in real-time.

![](http://ricston.com/blog/wp-content/uploads/2015/04/Screen-Shot-2014-12-23-at-12.27.35.png)

While this information might be useless for the business analysis, it is extremely useful to the operations team.

Another very strong feature for the operations team is the log analysis feature. With the use of Log Stash, logs can be collected, parsed and stored in Elastic Search. With Kibana, we can visualise, and query for particular logs. RAT provides out of the box configuration files for Mule for Log Stash, and a dashboard for Kibana.

![](http://ricston.com/blog/wp-content/uploads/2015/04/Kibana_3_-_Mule_Logstash_Search_-_2014-12-23_12.54.33.png)

However this is not the strongest point of RAT. As we said in our introduction, the aim of RAT is to help you analyse your business data to support your business decisions. The way we deal with the data collection is different for each product. In this blog post, we show you how we perform data collection for Mule ESB. This works for both Mule CE and Mule EE.

Assuming that you know what Mule is and how it works, we can now introduce you to the fifth component of RAT. A custom Mule connector called Data Analysis Connector, used to collect selected data from your Mule flows. Let’s start with an example.

### Case Study: Diving Company

Lets say we form part of a diving company that provides a web service implemented within Mule that accepts applications for diving courses. The business wants to analyse what is the most popular age range so it can better target its advertising.

The Data Analysis Connector can be used to extract the age out of the Mule payloads and save it for analysis. For example, this is how our web-service flow would look:

```xml
<flow name="DivingApplicationFlow" doc:name="DivingApplicationFlow ">
    <http:inbound-endpoint host="localhost" port="${service.port}" path="register" doc:name="HTTP" exchange-pattern="request-response"/>
    <cxf:jaxws-service serviceClass="com.ricston.diving.IRegistration" doc:name="CXF" />
    <dataanalysis:collect-for-analysis config-ref="DataAnalysis" doc:name="DataAnalysis Age" kpiName="age" >
        <dataanalysis:data ref="#[['age' : payload.age]]"/>
    </dataanalysis:collect-for-analysis>
    <component class="com.ricston.driving.Registration" doc:name="Java"/>
</flow>
```

_P.S. This connector does not blindly collect all your data unless you explicitly tell it to do so. We leave it in your hands to decide what data to collect in case you have sensitive information in there._

There are two things you need to configure here; a KPI name (key performance indicator) so you can easily search for it through Kibana (especially you have lots of KPIs) and the actual data itself. The actual data is nothing more than a simple map. In this case we are building a map with a single key value pair, key is the ‘age’ string, value is the age of the customer that is applying for the diving course.

This information will first be stored locally in a temporary location, until the Statistics Collector retrieves it and pushes it to Elastic Search. RAT provides an out of the box dashboard for you to easily analyse this information, as below. In this dashboard, we can see the number of applications for the diving course against time:

![](http://ricston.com/blog/wp-content/uploads/2015/04/Screen-Shot-2014-09-12-at-15.17.01.png)

This is all very interesting. But what if now the business wants to check the number of applications received from 18 year olds? Kibana allows you to run queries against your data, so to show this result to your business owner, just use the query ‘age:18’ as shown below:

![](http://ricston.com/blog/wp-content/uploads/2015/04/Screen-Shot-2014-09-12-at-15.20.05.png)

What if now your business owner asks you the big question: ‘Can you please compare for me the number of applications by people aged between 0 to 18, with people aged between 50 to 100?’ In Kibana, using the out of the box dashboard provided with RAT, it is very easy. Just create two queries, ‘age:[0 TO 18]’ and another one ‘age:[50 TO 100]’. As you can see below, you business owner will get this information immediately:

![](http://ricston.com/blog/wp-content/uploads/2015/04/Screen-Shot-2014-09-12-at-15.21.09.png)

Also remember that all this information is almost in real-time!

To sum up, RAT is a tool based on open source products that help you analyse your data. It can be used both by an operations team to monitor the state of the JVM, and by the business team to analyse the market.

If you want to know more about RAT or get the Tech specs, just drop us [a line](http://ricston.com/contact-us) – we’ll be happy to help.