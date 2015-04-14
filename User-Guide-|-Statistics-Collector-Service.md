###Installing
Statistic Collector Service is available as a zip file. Installing is very simple, unzip into your preferred directory.

###Configuring
Before running the statistics collector, the configuration file found in _${STATISTICS_COLLECTOR_HOME}/conf/collector.properties_ needs to be amended to match your environment. There are only a couple of properties shown below which needs to be configured, mainly include the JMX host, port and path, the Elastic Search host and port, and the cron expression that determine at what time/how often the collector collects the data.

Configuration File
```
cron=0/1 * * * * ?
jmx.host=localhost
jmx.port=1099
jmx.path=server
elasticsearch.host=localhost
elasticsearch.port=9200
```

###Running
Statistics collector can be run either as a normal process in the foreground, or it can be installed as a service on a windows machine, or run as a daemon on a linux machine. Running should be done in the following way:

```
./bin/statistics-collector <mode>
```

Simply executing _./bin/statistics-collector_ will print on the screen the possible modes.

```
./bin/statistics-collector
 
uname: illegal option -- o
usage: uname [-amnprsv]
Usage: ./bin/statistics-collector [ console | start | stop | restart | condrestart | status | install | remove | dump ]
Commands:
  console      Launch in the current console.
  start        Start in the background as a daemon process.
  stop         Stop if running as a daemon or in another console.
  restart      Stop if running and then start.
  condrestart  Restart only if already running.
  status       Query the current status.
  install      Install to start automatically when system boots.
  remove       Uninstall.
  dump         Request a Java thread dump if running.
```