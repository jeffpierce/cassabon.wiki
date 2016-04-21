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

* ``listen`` is what address and port Cassabon listens for carbon metrics on, such as ``"127.0.0.1:2003"``.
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


