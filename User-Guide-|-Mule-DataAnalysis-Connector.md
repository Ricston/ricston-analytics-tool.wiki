###DataAnalysis Connector

The connector is very easy to use. When the developer need to collect some data, he should drop the Data Analysis message processor, and use Mule expressions to extract data from the payload, or supply the whole payload (see image below). The data returned by the message processor should be nothing more than a Map, with key value pairs of the data the developer needs to collect. This data will be stored temporarily on the Mule machine asynchronously, until the statistics collector agent retrieves it. Data is retrieve in the same way other data is collected, through JMX.

![](http://ricston.com/blog/wp-content/uploads/2015/04/Screen-Shot-2014-12-22-at-13.50.23.png)

![](http://ricston.com/blog/wp-content/uploads/2015/04/connector.png)

```xml
<flow name="UnsecureServiceFlow" doc:name="UnsecureServiceFlow">
    <http:inbound-endpoint host="localhost" port="${service.port}" path="register/unsecure" doc:name="HTTP" exchange-pattern="request-response"/>
    <cxf:jaxws-service serviceClass="com.ricston.component.IRegistration" doc:name="CXF" />
    <dataanalysis:collect-for-analysis config-ref="DataAnalysis" doc:name="DataAnalysis" kpiName="person" >
        <dataanalysis:data ref="#[['name' : payload.name, 'age' : payload.age]]"/>
    </dataanalysis:collect-for-analysis>
    <component class="com.ricston.component.Registration" doc:name="Java"/>
</flow>
```