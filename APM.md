https://www.elastic.co/guide/en/kibana/6.3/xpack-apm.html  

### APM
Elastic Application Performance Monitoring (APM) automatically collects in-depth performance metrics and errors from inside your applications.

The APM page in Kibana is provided with the X-Pack basic license. It enables developers to drill down into the performance data for their applications and quickly locate the performance bottlenecks.

# Welcome to apm-server 6.2.1

Sends events to Elasticsearch or Logstash

## Getting Started

To get started with apm-server, you need to set up Elasticsearch on your localhost first. After that, start apm-server with:

     ./apm-server -c apm-server.yml -e

This will start apm-server and send the data to your Elasticsearch instance. To load the dashboards for apm-server into Kibana, run:

    ./apm-server setup -e

For further steps visit the [Getting started](https://www.elastic.co/guide/en/apm/get-started/6.2/) guide.

## Documentation

Visit [Elastic.co Docs](https://www.elastic.co/guide/en/apm/server/6.2/) for the full apm-server documentation.
