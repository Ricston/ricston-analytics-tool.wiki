### Installation

Elastic Search installation is pretty easy. Download Elastic Search from [http://www.elasticsearch.org](http://www.elasticsearch.org) and unzip in your preferred directory.

### Running

Start Elastic Search using the following command:

```
./bin/elasticsearch
```

Elastic Search will start by default on port 9200.

### Clustering

By default, Elastic Search will try to cluster itself when it finds other instances on the same network. To disable the automatic discovery of nodes, update elasticsearch.yml by uncomment the following property:
```
discovery.zen.ping.multicast.enabled: false
```

###Kopf
Elastic Search does not come with an administration UI out of the box. To help you facilitate this job, it is highly suggested that you install the Kopf plugin: [https://github.com/lmenezes/elasticsearch-kopf](https://github.com/lmenezes/elasticsearch-kopf)