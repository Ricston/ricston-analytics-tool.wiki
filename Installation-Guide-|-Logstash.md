###Installing LogStash

LogStash has a very simple procedure to install. Download from http://logstash.net, unzip into a directory of choice, and you are done.

###Configure LogStash

LogStash needs to be configured, mainly it requires:
* What is the input
* How to parse the input
* Where to store the results

All the configuration is ready and made available in GIT here: https://github.com/Ricston/ricston-analytics-tool. In this GIT repository, search for logstash/logstash-mule.conf.

This configuration tells LogStash to monitor log files, and upload them to a locally installed Elastic Search. During the process, it will also parse the log lines into several fields, including:

* Host
* Filename
* Timestamp
* Level
* Thread
* Class
* Log

###Install Grok Pattern

Parsing is done through a LogStash plugin called Grok. Grok comes installed out of the box with LogStash, however a new Grok pattern is required to be added. In the same GIT directory, look for the file logstash/grok-extensions, copy this file and install it in $GROK_HOME/patterns.

###Log Files Location

The only change that is required from this file is the location of your Mule instance. Unfortunately LogStash does not support passing in parameters or reading environmental variables, only full paths. Hence, once you download the LogStash configuration file, open it in your preferred text editor, you should be able to see the following:

```
input {
  file {
    path => "<REPLACE WITH $MULE_HOME>/logs/*.log"
    start_position => beginning
  }
}
```

Change the text: "\<REPLACE WITH $MULE_HOME\>" with the full path of your Mule, for example:

```
input {
  file {
    path => "/opt/mule-standalone-3.5.0/logs/*.log"
    start_position => beginning
  }
}
```

###Elastic Search Location

The default configuration assumes that Elastic Search is installed locally on the default port 9200. If this is not correct, please update the below configuration to point to your Elastic Search installation.

```
elasticsearch {
    host => localhost
  }
```

###Running LogStash

At this point, you are ready to run LogStash. Execute the following command.

```
./bin/logstash -f logstash-mule.conf
```