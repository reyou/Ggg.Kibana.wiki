# Welcome to metricbeat 6.2.1

Metricbeat is a lightweight shipper for metrics.

## Getting Started

To get started with metricbeat, you need to set up Elasticsearch on your localhost first. After that, start metricbeat with:

     ./metricbeat -c metricbeat.yml -e

This will start the beat and send the data to your Elasticsearch instance. To load the dashboards for metricbeat into Kibana, run:

    ./metricbeat setup -e

For further steps visit the [Getting started](https://www.elastic.co/guide/en/beats/metricbeat/6.2/metricbeat-getting-started.html) guide.

## Documentation

Visit [Elastic.co Docs](https://www.elastic.co/guide/en/beats/metricbeat/6.2/index.html) for the full metricbeat documentation.

## Release notes

https://www.elastic.co/guide/en/beats/libbeat/6.2/release-notes-6.2.1.html

### Setup

![](https://res.cloudinary.com/foodception/image/upload/v1529877172/Ggg.Github/Ggg.ElasticSearch/metricbeat-setup.jpg)

### Connect to Elastic

![](https://res.cloudinary.com/foodception/image/upload/v1529877337/Ggg.Github/Ggg.ElasticSearch/metricbeat-connect-elastic.jpg)

### Connect to Kibana

![](https://res.cloudinary.com/foodception/image/upload/v1529877337/Ggg.Github/Ggg.ElasticSearch/metricbeat-connect-kibana.jpg)

### Creating time series visualizations

**Timelion Metricbeat**  

```
.es(index=metricbeat-*, timefield='@timestamp', metric='avg:system.cpu.user.pct'),
.es(offset=-1h,index=metricbeat-*, timefield='@timestamp', metric='avg:system.cpu.user.pct')
```

![](https://res.cloudinary.com/foodception/image/upload/v1529890811/Ggg.Github/Ggg.ElasticSearch/Timelion-Metricbeat.jpg)

## Timelion offers the following six operator values for comparison.

![](https://res.cloudinary.com/foodception/image/upload/v1529892457/Ggg.Github/Ggg.ElasticSearch/Timelion_offers_the_following_six_operator_values_for_comparison.jpg)

