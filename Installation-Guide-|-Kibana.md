### Installation

Kibana requires no more than a very simple web server, such as Apache ([http://httpd.apache.org](http://httpd.apache.org)) or Nginx ([http://nginx.org](http://nginx.org)). It is written in Javascript (Angular JS, Require JS ...) and needs no extra modules such as PHP or CGI, servlet ...

Installation is as simple as download from [http://www.elasticsearch.org/overview/kibana/](http://www.elasticsearch.org/overview/kibana/), extract and place in a web server of your choice.

###Configuration

The only configuration required from Kibana is the location of Elastic Search. Once Kibana is downloaded and extracted, open the $KIBANA_HOME directory, and edit the configuration file config.js. Look for:

```
elasticsearch: "http://"+window.location.hostname+":9200"
```

The default configuration will assume that Elastic Search is on the same IP address as Kibana. If this is not correct, update the above line to something like

```
elasticsearch: "http://myelasticsearch.mydomain.com:9200"
```

###Importing Dashboards
A bunch of default dashboards for all data collected by the Statistics Collector Service, including Mule KPIs, have already been set up. All dashboards are available in GIT at this location: https://malta.ricston.com/gitblit/git/mule-statistics-collector.git in folder /kibana-dashboards.

Dashboards can be imported into Kibana by:
* Log into Kibana
* Top right, there is a folder like button, click it
* Advanced
* Choose File

![](http://ricston.com/blog/wp-content/uploads/2015/04/Screen-Shot-2014-12-19-at-17.50.20.png)