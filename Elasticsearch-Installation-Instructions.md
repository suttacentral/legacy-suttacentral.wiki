Elasticsearch is quite easy to install - it has deb packages available and comes nearly pre-configured. The following instructions are for a development environment on Ubuntu/Debian.

## Install Java (if required)
Elasticsearch is a java application, and requires a java runtime environment, in [the docs](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/setup-service.html#_installing_the_oracle_jdk) it is recommended to use the Oracle JDK, altough in practise OpenJDK 7 works fine.
```sh
sudo apt-get install openjdk-7-jre
```

## How to remove a past install of Elasticsearch

```bash
sudo apt-get purge elasticsearch
sudo rm /etc/apt/sources.list.d/elasticsearch*
```
*It may also be possible that `/etc/apt/sources.list` will contain an elasticsearch entry, but not if it was installed via past instructions on this wiki*

## Install Elasticsearch 1.7 via PPA
A ppa is provided for Ubuntu/Debian, instructions are given here:
https://www.elastic.co/guide/en/elasticsearch/reference/1.7/setup-repositories.html

Follow the instructions on that page under 'APT' for Ubuntu/Debian.

## Modify Configuration
Once Elasticsearch has been installed modify the config, open `/etc/elasticsearch/elasticsearch.yml` in your text editor of choice.

You will find a comment about development environments, uncomment the lines:
```
index.number_of_shards: 1
index.number_of_replicas: 0
```
This will reduce memory use and improve performance when running on a single cpu.

In the section on plugins, add the following line:
`plugin.mandatory: analysis-icu`
Sutta Central requires the ICU plugin for all the exotic languages.

Finally in order to have the new Pali Lookup dictionary work on localhost, you should add the CORS settings to the end of the file:

```text
http.cors.enabled: true
http.cors.allow-origin: /https?:\/\/localhost(:[0-9]+)?/
http.cors.allow-methods: ['GET', 'OPTIONS']
```
*(Technically you can also run Elasticsearch behind Nginx and have Nginx do the CORS, this is how it is done on staging/production, but is overkill for development)*

Those are the only modifications to be done to `elasticsearch.yml`, but if you want to further restrict memory use, open `/etc/default/elasticsearch`
And set `ES_HEAP_SIZE=512m`

This will result in ES using about 1GB of memory. Do not set ES_HEAP_SIZE to less than 256m as you will get OOM (out of memory) errors. A value of less than 512m is not recommended as SuttaCentral's indexes take up quite a lot of memory and ES will probably start swapping excessively, which defeats the purpose of trying to restrict ES's resource use.

## Install Plugins
To install the icu plugin and polish analysis plugin, run:
```bash
sudo /usr/share/elasticsearch/bin/plugin -install elasticsearch/elasticsearch-analysis-icu/2.7.0
sudo /usr/share/elasticsearch/bin/plugin -install elasticsearch/elasticsearch-analysis-stempel/2.7.0
```

This is how you generally install plugins - there are some useful plugins for development such as marvel/sense although these are of not much benefit if you don't intend to interact directly with ES, and they do slightly increase the load on the elasticsearch server. If you do wish to use marvel/sense, install the plugin like so:
```bash
sudo /usr/share/elasticsearch/bin/plugin -install elasticsearch/marvel/latest
```

Kibana (service monitoring): http://localhost:9200/_plugin/marvel/kibana/index.html
Sense (interactive queries): http://localhost:9200/_plugin/marvel/sense/index.html

## Run Elasticsearch
To start elasticsearch (one time) run:
```sh
sudo service elasticsearch start
```

You can also `restart` and `stop` in the same way. You might not want to have elasticsearch running all the time on your development machine as it's a bit of a pig.

If you **do** want Elasticsearch to run all the time, add it as a service as instructed in the installation instructions.
```bash
sudo update-rc.d elasticsearch defaults 95 10
```