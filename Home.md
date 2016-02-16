### Cassabon Wiki

## About

Cassabon is a carbon receiver that stores received metrics in Cassandra and indexes them in ElasticSearch, allowing for easy scaling.  It also has an HTTP API for retrieving those statistics so that they can be processed/displayed by [graphite-web](http://graphite.wikidot.com/) and [graphite-api](https://github.com/brutasse/graphite-api), using the [cyanite reader](https://github.com/brutasse/graphite-cyanite) plugin.

We recommend building Cassabon with Go 1.5 or greater.

## Installation

[[Installation|Installation]]

## Configuration

[[Configuring ElasticSearch|Configuring ElasticSearch]]

[[Configuring Cassandra|Configuring Cassandra]]

[[Configuring Cassabon|Configuring Cassabon]]

[[Configuring graphite-web|Configuring graphite-web]]

[[Configuring graphite-api|Configuring graphite-api]]