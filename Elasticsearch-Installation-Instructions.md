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

## Install Elasticsearch 2.0 via PPA
A ppa is provided for Ubuntu/Debian, instructions are given here:
https://www.elastic.co/guide/en/elasticsearch/reference/2.0/setup-repositories.html#_apt

Follow the instructions on that page under 'APT' for Ubuntu/Debian.

But instead of running `sudo apt-get install elasticsearch`, run this:
```
sudo apt-get install elasticsearch=2.0.0
sudo apt-mark hold elasticsearch
```

Which will install precisely version 2.0.0 and prevent apt-get upgrading it. (this is for plugin compatibility reasons).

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
sudo /usr/share/elasticsearch/bin/plugin install analysis-icu
sudo /usr/share/elasticsearch/bin/plugin install analysis-stempel
```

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

## A warning about Upgrades
Elasticsearch will break when upgraded if the plugins are not also updated. Elasticsearch will automatically be upgraded by `sudo apt-get upgrade`, and it might even be the case that the plugins haven't been updated for the latest released version. 
To prevent this, it is a good idea to put the elasticsearch package on hold to prevent apt upgrading it:
`sudo apt-mark hold elasticsearch`