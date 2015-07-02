Elasticsearch is quite easy to install - it has deb packages available and comes nearly pre-configured. The following instructions are for a development environment on Ubuntu/Debian.

## Install Java (if required)
Elasticsearch is a java application, and requires a java runtime environment, in [the docs](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/setup-service.html#_installing_the_oracle_jdk) it is recommended to use the Oracle JDK, altough in practise OpenJDK 7 works fine.
```sh
sudo apt-get install openjdk-7-jre
```

## Install Elasticsearch via PPA
A ppa is provided for Ubuntu/Debian, instructions are given here:
http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/setup-repositories.html

The following commands will do (roughly) the same thing:
```sh
wget -qO - http://packages.elasticsearch.org/GPG-KEY-elasticsearch | sudo apt-key add -
```

Add the repository to the apt sources:
```sh
echo "deb http://packages.elasticsearch.org/elasticsearch/1.4/debian stable main" | sudo tee /etc/apt/sources.list.d/elasticsearch.list
```

Install elasticsearch
```sh
sudo apt-get update && sudo apt-get install elasticsearch
```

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

The rest of the settings can be left alone.

If you want to further restrict memory use, open `/etc/default/elasticsearch`
And set `ES_HEAP_SIZE=256m`

This will result in ES using 500mb of memory. Do not set ES_HEAP_SIZE to less than 256m as you may get OOM (out of memory errors)

## Install Plugins
To install the icu plugin and polish analysis plugin, run:
```sh
sudo /usr/share/elasticsearch/bin/plugin -install elasticsearch/elasticsearch-analysis-icu/2.4.2
sudo /usr/share/elasticsearch/bin/plugin -install elasticsearch/elasticsearch-analysis-stempel/2.4.2
```

This is how you generally install plugins - there are some useful plugins for development such as marvel/sense although these are of not much benefit if you don't intend to interact directly with ES.

## Run Elasticsearch
To start elasticsearch (one time) run:
```sh
sudo service elasticsearch start
```
You can also `restart` and `stop` in the same way. You might not want to have elasticsearch running all the time on your development machine as it's a bit of a pig.

If you _do_ want Elasticsearch to run all the time, add it as a service:
```sh
sudo update-rc.d elasticsearch defaults 95 10
sudo /etc/init.d/elasticsearch start
```

# How to Update Elasticsearch

## Update from 1.4 to 1.5
Assuming you have followed the previous installation instructions, this is how to upgrade to 1.5

Update the apt-get repository version from 1.4 to 1.5
```sh
sudo sed -ri 's|/1.4/|/1.5/|' /etc/apt/sources.list.d/elasticsearch.list
sudo apt-get update
sudo apt-get install elasticsearch
```

### Ensure that Elasticsearch is reading it's configuration file

For some reason the default Elasticsearch configuration with Ubuntu can result in Elasticsearch not reading its configuration file. To remedy this, edit `/etc/default/elasticsearch`

There are five lines which you should uncomment:
```text
#LOG_DIR=/var/log/elasticsearch

#DATA_DIR=/var/lib/elasticsearch

#WORK_DIR=/tmp/elasticsearch

#CONF_DIR=/etc/elasticsearch

#CONF_FILE=/etc/elasticsearch/elasticsearch.yml
```

### Update the plugins

```sh
cd /usr/share/elasticsearch/
# Clear the old plugin versions
sudo rm -r plugins/*
# Install new versions
sudo bin/plugin install elasticsearch/elasticsearch-analysis-stempel/2.5.0
sudo bin/plugin install elasticsearch/elasticsearch-analysis-icu/2.5.0
sudo bin/plugin install elasticsearch/marvel/latest
```

Finally restart elasticsearch:
```sh
sudo service elasticsearch restart
```