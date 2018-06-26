https://www.elastic.co/guide/en/kibana/6.3/introduction.html  

Kibana is an open source analytics and visualization platform designed to work with Elasticsearch. You use Kibana to search, view, and interact with data stored in Elasticsearch indices. You can easily perform advanced data analysis and visualize your data in a variety of charts, tables, and maps.

Kibana makes it easy to understand large volumes of data. Its simple, browser-based interface enables you to quickly create and share dynamic dashboards that display changes to Elasticsearch queries in real time.

Setting up Kibana is a snap. You can install Kibana and start exploring your Elasticsearch indices in minutes — no code, no additional infrastructure required.

Since Kibana runs on **Node.js**, we include the necessary Node.js binaries for these platforms. Running Kibana against a separately maintained version of Node.js is not supported.

### Connect Kibana with Elasticsearche
Before you can start using Kibana, **you need to tell it which Elasticsearch indices you want to explore**. The first time you access Kibana, you are prompted to define an index pattern that matches the name of one or more of your indices. That’s it. That’s all you need to configure to start using Kibana. You can add index patterns at any time from the Management tab.

### Upgrading using a zip or tar.gz archive

1. **Extract the zip or tar.gz archive to a new directory** to be sure that you don’t overwrite the config or data directories.

1. Important
1. If you use X-Pack monitoring, you must re-use the data directory when you upgrade Kibana. Otherwise, the Kibana instance is assigned a new persistent UUID and becomes a new instance in the monitoring data.

1. **Copy the files from the config directory from your old installation to your new installation.** Make sure you remove or update any configurations that are indicated in the breaking changes documentation otherwise Kibana will fail to start.
1. **Copy the files from the data directory from your old installation to your new installation**.
1. **Install the appropriate versions of all your plugins** for your new installation using the kibana-plugin script. Check out the plugins documentation for more information.
1. Stop the old Kibana process.
1. Start the new Kibana process.


### Install the new version of X-Pack into Elasticsearch 
https://www.elastic.co/guide/en/x-pack/5.6/installing-xpack.html  

bin/elasticsearch-plugin install x-pack
```
$ cd D:\Programs2\elasticsearch-6.2.1\elasticsearch-6.2.1\bin\
$ .\elasticsearch-plugin.bat install x-pack
```
```
$ cd D:\Programs2\kibana-6.2.1-windows-x86_64\kibana-6.2.1-windows-x86_64\bin
$ .\kibana-plugin.bat install x-pack
```
### Enabling and Disabling X-Pack Featuresedit
By default, all basic X-Pack features are enabled. You can enable or disable specific X-Pack features in the elasticsearch.yml, kibana.yml, and logstash.yml configuration files.

![](https://res.cloudinary.com/foodception/image/upload/v1529816678/Ggg.Github/Ggg.ElasticSearch/all_basic_X-Pack_features_are_enabled.jpg)

### Pie Chart
![](https://res.cloudinary.com/foodception/image/upload/v1529820217/Ggg.Github/Ggg.ElasticSearch/Pie_Chart.jpg)

### Visualization Spy
To display the raw data behind the visualization, click the images/spy-open-button.png button in the bottom left corner of the container. The visualization spy panel will open. Use the select input to view detailed information about the raw data.

![](https://www.elastic.co/guide/en/kibana/6.3/images/spy-panel.png)

### Grok Debugger

![](https://res.cloudinary.com/foodception/image/upload/v1529976867/Ggg.Github/Ggg.ElasticSearch/grokdebugger-getting-started.jpg)

### Limitations
#### Nested Objects
**Kibana cannot perform aggregations across fields that contain nested objects**. It also cannot search on nested objects when **Lucene Query Syntax** is used in the query bar.