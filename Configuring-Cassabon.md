The bulk of Cassabon configuration is done via the cassabon.yaml file, which by default should be placed in ``/etc/cassabon.yaml``.

### Logging

The logging portion of the YAML file has two configuration options: ``logdir`` and ``loglevel``.

* ``logdir`` is the absolute path where cassabon should write its log files to.  Example: ``/var/log/cassabon``
* ``loglevel`` is the level that cassabon should be logging at.  Available levels, in order of descending verbosity, are:
 * ``debug``
 * ``info``
 * ``warn``
 * ``error``

### Statsd

The statsd portion of the YAML file instructs Cassabon where to send statsd metrics to and what key to send them under.

It has three directives: ``host``, ``port``, and ``events``.

* ``host`` is a string that contains an IP address or hostname where the stats should be send.  Example: ``"127.0.0.1"``
* ``port`` is the port, in integer format, to send stats to statsd on.  Example: ``8125``
* ``events`` gives instructions for two events, successful receiving of a carbon stat and a failed receiving event.  These events are labeled ``receiveok`` and ``receivefail`` and have two options:
 * ``key`` is a string that defines the key to use for the stat.  Examples: ``"carbon.received.success"`` and ``"carbon.received.failure"``.
 * ``samplerate`` is a floating point decimal between 0 and 1, inclusive, that acts as the sampling rate for these stats.  For a 10% sample, you'd use ``0.1``.

### Channels

The channels portion of the cassabon.yaml file defines the channel length for the following channels:

* ``metricstorechanlen`` is the maximum length of the channel that stores received metrics in Cassandra.
* ``metricsrequestchanlen`` is the maximum length of the channel that retrieves metrics stored in Cassandra.
* ``indexstorechanlen`` is the maximum length of the channel that indexes stat paths for searching in ElasticSearch.
* ``indexrequestchanlen`` is the maximum length of the channel that retrieves stat paths from the index when a search request is made via the API.

### Carbon

The carbon portion of the cassabon.yaml file defines how Cassabon clusters together, as well as the address:port and protocol that Cassabon listens on for carbon metrics.

* ``listen`` is what address and port Cassabon listens for carbon metrics on, such as ``"10.0.0.1:2003"``.
* ``protocol`` defines whether Cassabon listens for TCP traffic, UDP traffic, or both.  Valid options are ``"tcp"``, ``"udp"``, or ``"both"``.
* ``parameters`` defines the TCP and UDP timeout periods.
 * ``tcptimeout`` defines the TCP timeout period.
 * ``udptimeout`` defines the UDP timeout period.
* ``peers`` is a hash of two strings. The key is a ID string that can be easily sorted on, such as ``"A"`` or ``"AAA"``.  The value is the address and port that the Cassabon server assigned that ID.  If A was at 10.0.0.1, and B was at 10.0.0.2, the ``peers`` list on both would servers would look like:
```
peers:
    "A": "10.0.0.1:2003"
    "B": "10.0.0.2:2003"
```

### API

The values under the API header provide parameters that tell the HTTP API that stats are retrieved from where to listen, how long a timeout should be in seconds, and where it's health check file is located.

* ``listen`` is the address:port that Cassabon's HTTP API should listen on, such as ``"10.0.0.1:8080"``.
* ``healthcheckfile`` is a path on the filesystem to a file that contains either ``ALIVE`` or something other than alive.  This is used for load balancer health checks as an easy way to remove a node from an HTTP load balancer.
* ``timeouts`` contains directives for certain Cassabon API tasks to specify how long an HTTP request has to return something to the client prior to timing out when those tasks are called.
 * ``getindex`` defines the timeout in seconds for GET requests to ``/paths``.
 * ``deleteindex`` defines the timeout in seconds for DELETE requests to ``/paths``.
 * ``getmetric`` defines the timeout in seconds for GET requests to ``/metrics``.
 * ``deletemetric`` defines the timeout in seconds for DELETE requests to ``/metrics``.

### Cassandra

Cassabon stores its metrics in Cassandra, and the settings under this header manage the keyspace, replication factor, connection information, and write batch size to the Cassandra cluster.

* ``hosts`` is a list of hostnames or IP addresses of Cassandra servers in the Cassandra cluster that Cassabon will be using as storage.
* ``port`` is the port to connect to Cassandra on.  This is usually 9042.
* ``keyspace`` is the keyspace that Cassabon will use to create its tables in.  If the keyspace does not exist when Cassabon starts, it will create it.
* ``strategy`` is the [Cassandra replication strategy](http://docs.datastax.com/en/cassandra/2.1/cassandra/architecture/architectureDataDistributeReplication_c.html) that will be used for Cassabon's data.
* ``createopts`` are options that will be used for keyspace creation, like ``"'replication_factor':1"``.
* ``batchsize`` is the batch size used for Cassandra writes.  Tuning this up will write more rows in one operation, and should be raised from the default of 2.  Larger batch sizes (up to 15,000ish) can increase performance of Cassabon, but run the risk of unbalancing the storage of the Cassandra Cluster.  A value between 1500 and 7500 is recommended for moderate to heavy load.

### Elasticsearch

Cassabon uses Elasticsearch to index the paths of the stats that it stores.  These settings tell Cassabon how to connect to Elasticsearch's HTTP API.

* ``baseurl`` is the URL of the ElasticSearch server, like ``http://localhost:9200``.
* ``index`` is the name of the index that Cassabon will use.  If ``-bootstrap`` is specified at runtime, Cassabon will create the index and provide the proper mapping for it. 

### Rollups

Rollups define the resolution, the time period for that resolution, and the aggregation method to use when rolling up received stats.

Rollups are defined for a set of regex matches, with a default resolution being provided last.  If a stat comes in and the OID does not match any of the regexes provided, it will be rolled up according to the default.  Please look at the [example yaml file](https://github.com/jeffpierce/cassabon/blob/master/config/cassabon.yaml.template) for an example configuration.