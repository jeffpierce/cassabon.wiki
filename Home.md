### Cassabon Wiki

## About

Cassabon is a carbon receiver that stores received metrics in Cassandra and indexes them in ElasticSearch, allowing for easy scaling.  It also has an HTTP API for retrieving those statistics so that they can be processed/displayed by [graphite-web](http://graphite.wikidot.com/) and [graphite-api](https://github.com/brutasse/graphite-api), using the [cyanite reader](https://github.com/brutasse/graphite-cyanite) plugin.

We recommend building Cassabon with Go 1.5 or greater.

## Installation

[[Installation|Installation]]

## Configuration

[[Configuring Cassabon|Configuring Cassabon]]

## Using the Cyanite finder

If you'll be using graphite-api or graphite-web to view stats stored in Cassabon, you'll need to install [graphite-cyanite](https://github.com/brutasse/graphite-cyanite) and edit the finders as described in the linked readme file.