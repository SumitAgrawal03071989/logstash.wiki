# Logstash introduction

Logstash is an open source data collection engine with real-time pipelining capabilities.

While Logstash originally drove innovation in log collection, its capabilities extend well beyond that use case. Any type of event can be enriched and transformed with a broad array of input, filter, and output plugins, with many native codecs further simplifying the ingestion process. Logstash accelerates your insights by harnessing a greater volume and variety of data.

# The power of logstash 
1. The ingestion workhorse for Elasticsearch and more
2. Pluggable pipeline architecture 
3. Community extensible and developer-friendly plugin ecosystem

![](https://www.elastic.co/guide/en/logstash/current/static/images/logstash.png)

# Installing logstash
1. Download binary
2. Move it to /usr/local/ directory

# Stashing your first event 
The input plugins consume data from a source, the filter plugins modify the data as you specify, and the output plugins write the data to a destination.

![](https://www.elastic.co/guide/en/logstash/current/static/images/basic_logstash_pipeline.png)

To test your Logstash installation, run the most basic Logstash pipeline. For example:

`cd logstash-7.6.1`

`bin/logstash -e 'input { stdin { } } output { stdout {} }'`

The -e flag enables you to specify a configuration directly from the command line. Specifying configurations at the command line lets you quickly test configurations without having to edit a file between iterations. The pipeline in the example takes input from the standard input, stdin, and moves that input to the standard output, stdout, in a structured format.

# Parsing logs with logstash
In this section, you create a Logstash pipeline that uses Filebeat to take Apache web logs as input, parses those logs to create specific, named fields from the logs, and writes the parsed data to an Elasticsearch cluster. Rather than defining the pipeline configuration at the command line, you’ll define the pipeline in a config file.

# Configuring Filebeat to Send Log Lines to Logstash

The Filebeat client is a lightweight, resource-friendly tool that collects logs from files on the server and forwards these logs to your Logstash instance for processing

```In a typical use case, Filebeat runs on a separate machine from the machine running your Logstash instance. For the purposes of this tutorial, Logstash and Filebeat are running on the same machine.```

1. Install filebeat
2. Configure filebeat
```
filebeat.inputs:
- type: log
  paths:
    - /path/to/file/logstash-tutorial.log 
output.logstash:
  hosts: ["localhost:5044"]
```
3. Run filebeat with command
```
sudo ./filebeat -e -c filebeat.yml -d "publish"
```
4. Filebeat will attempt to connect on port 5044. Until Logstash starts with an active Beats plugin, there won’t be any answer on that port, so any messages you see regarding failure to connect on that port are normal for now.

# Configuring Logstash for Filebeat Input
[Reference ](https://www.elastic.co/guide/en/logstash/current/advanced-pipeline.html#configuring-filebeat)

Next, you create a Logstash configuration pipeline that uses the Beats input plugin to receive events from Beats.

The following text represents the skeleton of a configuration pipeline:

```
# The # character at the beginning of a line indicates a comment. Use
# comments to describe your configuration.
input {
}
# The filter part of this file is commented out to indicate that it is
# optional.
# filter {
#
# }
output {
}
```



