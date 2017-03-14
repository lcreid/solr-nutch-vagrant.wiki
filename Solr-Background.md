Solr changes a lot of this from release-to-release, it seems. Ugh. As in ugly. For version 4.x.y of Solr:

* In the Solr distribution directory (after untaring), the `solr` directory contains the configuration for a simple, single-core instance.
* The `example/start.jar` launcher looks for some configs or something relative to the current directory on launch.
* `example/start.jar` starts a Jetty server. 
* The Jetty server's configuration is in `example/etc/jetty.xml`.
* Logging configuration is in `examples/etc/logging.properties`.
* According to the `README.txt` in `example`, you can use a different home directory for Solr by running starting the `solr.jar` file like this: `java -Dsolr.solr.home=my-dir -jar start.jar`.
* The `README.txt` also says that the logging properties are in `example/resources/log4j.properties`.
* From the `README.txt`, I believe the default configuration for Jetty is in the `example/solr/solr.xml` directory.
* Lucene is like the index itself. Lucene is where the terms "document", "field", "term", and "index" come from.

For Solr 6.x.y:
* Who knows how to start? Jetty now doesn't start easily by itself. It seems to want more parameters. The Solr start script is still a big cluster.
* OK. The new start-up script seems to be a little better, or better documented, or both.
* You start the server, then create the core (for single instance), or collection (for cloud).
* Start the server with the Solr home directory option to set where collections will be kept (but there has to be a `solr.xml` file there first):
```
~/solr-6.4.2/bin/solr start -s /vagrant/new-solr/
```
* Stop with
```
~/solr-6.4.2/bin/solr stop
```
* Create a core with:
```
~/solr-6.4.2/bin/solr create -c core-name
```

## Solr Setup
It sounds like Solr will start with no configuration, and give you a core called `collection1` by default. I wonder if Nutch could populate that? That doesn't seem to happen in the latest version.

Each Solr core will have a `conf` directory and a `data` directory, according to the book.

The `bin/solr` script does a tonne of fiddling, to eventually start or stop a Jetty instance. This might make sense for the complicated set-ups, like a cluster of Zookeeper-controlled instances, but it's way overkill for my purposes.

Start Jetty (this doesn't work; started from random place complains about no config file):
```
java -Dsolr.solr.home=new-solr -DSTOP.PORT=7983 -DSTOP.KEY=solrrocks -jar $DIST_DIR/start.jar
```
Then stop Jetty:
```
java -DSTOP.PORT=7983 -DSTOP.KEY=solrrocks -jar $DIST_DIR/start.jar --stop
```

## Vagrant-Specific
* The start-up waits for the `/vagrant` directory to be mounted.
* Provisioning has to populate `/vagrant` with a `solr` directory.
* If no `/vagrant/solr/solr.xml` config file, Solr starts with a single core called `collection1` -- doesn't seem to be true for Solr 6.4.2.

## Nutch
