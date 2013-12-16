## Description

Storm is a real-time stream processing computation system. It could be described as real-time Hadoop.

## Terminology

## Resources

* [Apache Incubator - Storm](http://incubator.apache.org/projects/storm.html)
* [Github - Documentation](https://github.com/nathanmarz/storm/wiki/Documentation)
* [Github - Source](https://github.com/apache/incubator-storm)
* [Github - Wiki](https://github.com/nathanmarz/storm/wiki)

## Other

Description from Jim Baker:

**Realtime aggregation.** This is the direct correspondence of Storm and say Hadoop - think wordcount, but done incrementally. One component to follow in this space is Twitter's Algebird. Among other things, Algebird directly supports such niceties as hyper-log-log cardinality estimation (such as percentile computations), but again done incrementally.

_I am curious how we can also employ something like Algebird (or work that builds on it like Summingbird) in Python code. Should be doable and with high efficiency where Python would not have to be in the path for unwrapping/wrapping, but instead simply sets up the desired computations in Algebird._

**Realtime decision making.** This architecture is what we will be using in autoscaling. The storm topology collects information about the state of the world (MaaS, atom feeds) and combines it with estimators (built with machine learning techniques), along with scheduling requirements and of course user-defined policies, to make decisions on scaling up and down. Because of Storm's strong support for grouping, we can ensure that decision making for an autoscaling group is only done in one place (a given instance of a decision bolt; note that Storm may map many such ASGs to one bolt instance; this is a good thing for scalability).

**Realtime dashboards.** Similar to the data flows for aggregation or decision making, but instead Storm writes out to a distributed key-value store (Rackspace cloud files, Redis, maybe memcached, in the case Ted Dunning was presenting MapR's distributed file system) a chunk of data keyed to the realtime state of some topic - eg a given Rackspace customer. Note that we make the usual tradeoff here of space for time, so instead of having to integrate in one realtime topic many queries - maybe 100s - at the client or in app server, we preemptively are writing out values. Such values can then directly be served; for cloud files they are just static files. Note this is very similar to how Google's Caffeine works in publishing its search index to GFS. A couple more pieces to this puzzle: 1) this would not be fully rendered pages, but instead something D3 (for example) could render. 2) We also need some sort of notification scheme that Storm could trigger, such as pusher.com and its support for efficient, scalable notification with client web sockets. Issues here to consider include eventual consistency and recovery in the case of a failure of a node in a KV store.

**Distributed RPC.** We cannot publish on every possible topic, and in general we may have queries that combine topics together. Storm also supports a distributed RPC mechanism that leverages Storm's support for realtime aggregation, but for a given query. The underlying mechanism is that the DRPC publishes a query tuple on a spout; the topology spreads out the work. This architecture is also very much how Google's Caffeine works to spread out the computation to say a 1000 servers to answer a multikeyword query. Such DRPC would work very well with a realtime dashboard.

**Data pipeline management for batch big data.** Sometimes our batch big data jobs are one-off analyses, but frequently they are done in a recurring fashion. One key aspect is to manage the metadata in our pipeline, so as the world we are analyzing changes, our batch jobs adapt. So consider analyzing the performance of our servers. The population of servers is changing over time, and the sources for this data may be changing as well. So one possibility is we might use the Storm topology to stage the data directly; perhaps more interestingly we instead use it to ensure that we have all the necessary metadata about the data we need to pull in the Hadoop/Graphlab/etc batch job.