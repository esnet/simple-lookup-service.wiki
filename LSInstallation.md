# sLS Installation Guide

# Introduction

The SimpleLookupService is used by perfSONAR to search for perfSONAR services, hosts and interfaces. It registers records, which are simply lists of key-value pairs describing the network element. These records can then be searched using one or more key-values. 

We provide an rpm and source based install for CentOS. For any other flavor of linux, the installation must be done from source.

# System Requirements  
The following hardware configuration is recommended:
  - Hard disk =  50G-100G
  - Memory - 2G-4G
  - Cores - 2-4

# Ports (ACLs)  
The sLS requires the following ports to be open
  - 8090
  - 61616 It is recommended to protect this port on message exchange points and caches (Access must be given to other message exchange points and publishers.)



# Installation

## Download

### RPM

The SimpleLookupService rpm is available in yum repo here: 
http://software.internet2.edu/rpms/el6/i386/main/RPMS/lookup-service-2.0-2.noarch.rpm

### Source

Checkout source:
git clone git@github.com:esnet/simple-lookup-service.git

## Dependencies

System Requirements: x86_64+CentOS 6 is recommended. 

Note: 
  1. The RPM has been tested only on CentOS 6. But, the RPM can be installed on CentOS 5 also.
  1. x86_64 architecture is highly recommended because of MongoDB's limitation on i686 places. MongoDB on 32 bit architecture can store only up to 2G of data. If this constraint does not affect you, then you may use 32 bit architecture also.

This software requires the following:
  1. MongoDB
  1. java-1.6.0-openjdk
	
In addition,

If you are using the rpm to install, then you will need
  1. chkconfig
	
If you are installing from source, then you will need
  1. maven

### MongoDB installation:

Download Mongo DB and install it. It’s official site: http://www.mongodb.org/downloads

If you are using CentOS, RedHat or Fedora, you can use yum to install MongoDB.
The instructions can be found here: http://docs.mongodb.org/manual/tutorial/install-mongodb-on-redhat-centos-or-fedora-linux/

#### Configuring and Running MongoDB:
Config file: /etc/mongod.conf
For CentOS, RedHat or Fedora, use the instructions found here: http://docs.mongodb.org/manual/tutorial/install-mongodb-on-redhat-centos-or-fedora-linux/  

For other flavors, find the instructions for your distribution here:   http://docs.mongodb.org/manual/installation/#installation-guides

If you are modifying the port and url, then make a note of it. You will need it when you configure the Lookup Service.

1. **Logging**  
If you want to have logRotation set  
    `logRotate: rename`    
Mongodb does not initiate logRotation. To force MongoDB to rotate the logs, add a crontab to send a SIGUSR1 signal to mongod process     
   _kill -s USR1 \`cat /var/run/mongodb/mongod.pid \`_ 

2. **maxIncomingConnections**
The number of maximum connections inthe default pool is 5. To increase this, set
    `maxIncomingConnections: 20`

For more information, refer: http://docs.mongodb.org/manual/reference/configuration-options/


### Java installation
The Java jdk downloads can be found here: http://www.oracle.com/technetwork/java/javase/downloads/index.html

### Installing Lookup Service

#### CentOS

**RPM Install**  
Download rpm and use yum to install it. 

**Source Install**  

After checking out the source, run the following
  1. cd `<`project`>`/tags/release-0.1/
  1. mvn install -DskipTests
  1. Copy the jar file and config files to wherever you wish to install them

# Running Lookup Service

The package will be under /opt/lookup-service. Config file: /etc/lookup-service/lookupservice.yaml.
Log files can be found under: /var/log/lookup-service 

  1. Configure the host and port options.
  1. MongoDB config options are configured for the default host and port (127.0.0.1,  27017). If you have configured differently on your host, then modify the DB config options accordingly.
 
## Starting and Stopping the service

### CentOS
  - To start: service lookup-service start
  - To stop: service lookup-service stop
  - To restart: service lookup-service restart

### Other flavors of linux
    java -jar `<`lookup-service-server-0.1.one-jar.jar`>` -c `<`config-dir`>` -l `<`log-file`>` `>` `<`output-file`>` 2`>`&1 &

## Check if service is running
From a browser, try http://your-sLS.yourdomain.org:8090/lookup/records

## Configuring the Lookup Service
The config files are found in /opt/lookup-service/etc.  

The sLS can be configured as a *core* node or a *cache* node.

## Core node
A core node allows toolkits and services to register, renew or delete registrations and may or may not run a publisher. But, it does not run *subscriber*.  

The core nodes are the source of truth in the sLS system.

To configure the core node the following config files need to be edited.
  - lookupservice.yaml
  - queueservice.yaml  
The config file details are explained have been covered in the next section.  

## Cache node
A cache node caches information from one or more core nodes. The nodes to do not allow any registrations, renewals or deletions directly from the services. Only the sLS core nodes can pass this information to the cache nodes.   

The cache nodes are present to improve query performance. 

The files that need to be edited to configure a node as cache are:  
  - lookupservice.yaml
  - subscriber.yaml
  - queueservice.yaml (turn off service)

For this version of sLS running a publisher in cache has not been tested. So, we must turn off queueservice in the queueservice.yaml file.

## Config files
## sLS general settings - lookupservice.yaml
### Lookup Service settings
  - host - hostname or the ip address of the host where the lookup service is running. Default value: localhost
  - port - port where lookup service listens for connections. Default value: 8090
  - (lease) max - in seconds, maximum lease time that can be granted to a record. Default value: 2592000
  - (lease) min - in seconds, minimum lease time that can be granted to a record. Default value: 7200
  - (lease) default - in seconds, if no lease time is requested, this is granted. Default value: 1800
  - coreservice - on/off, on if you want this node to be core sLS node(not cache)
  - cacheservice - on/off, on if you want this node to be a cache

### Database settings

  - DBUrl - the host name where MongoDB is running. Default value: 127.0.0.1
  - DBPort - the port number where MongoDB is running. Default value: 27017
  - DBName - name of the database. Default value: LookupService
  - DBCollName - name of the collection name. Default value: services
  - username - username for access (future)
  - password - password for access (future)
  - pruneInterval - interval at which the stale entries are removed from the database
  - pruneThreshold -  the duration for which expired records can live in the database before they are renewed or cleaned up

## Publisher settings - queueservice.yaml
### queue settings
  - queueservice - on/off, on if you want the node to act as publisher
  - host -  the message exchange point(s) [ps-mexchg.es.net.ps-mexchg-west.es.net]
  - port - message exchange point port (default: 61616)
  - protocol - protocol to communicate to message exchange point. Set it to 'tcp'
  - batch_size - number of records to be sent in push operation to message exchange point(Default: 500)
  - push_interval - the interval at which push operation needs to be done.

### Messages
    persistent - true/false, false if you do not want message exchange point to store messages
    ttl - ttl of the messages sent to message exchange point. (default: 3600)

### Sample queueservice.yml for publisher
    
    queue:
        queueservice: 'on'
        host: 
           - ['host-name1','host-name2']
        port: 61616
        protocol: 'tcp'
        batch_size: 500
        push_interval: 90

    #Messages
    message:
        persistent: false
        ttl: 3600

## Cache settings - subscriber.yaml

For each cache, set the following:
  - name - name of the cache
  - type - replication/archive. replication performs DBCleanup. archive does not
  - publishers - list of publishers
      - locator - publisher locator
      - queries - key-value filter for data. Only single key-value pair can be used. (Eg: type: "service")Use "*" if you want all.


## Monitoring  
We recommend monitoring the VM/host using Nagios. 

### Plugins
   - Basic checks - (port - 8090 and ping)
   - Custom - perfSONAR project has a custom Nagios plugin. It can be found here: http://github.com/perfsonar/nagios/blob/master/bin/check_sls.pl. The plugin checks the number of records registered in the sLS. So, the best way to configure the critical and warning threshold values will be let the sLS run in production for a day or two to get an idea of the load on sLS and set the values based on the number of registrations in the sLS. 