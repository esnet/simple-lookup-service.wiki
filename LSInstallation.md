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
  - 5672 

# Download

### RPM

The SimpleLookupService rpm is available in yum repo here: 
http://software.internet2.edu/rpms/el6/i386/main/RPMS/lookup-service-2.2-8.noarch.rpm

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
  1. java-1.8.0-openjdk
	
In addition,

If you are using the rpm to install, then you will need
  1. chkconfig
	
If you are installing from source, then you will need
  1. maven

# Installation
### MongoDB installation:

Download Mongo DB and install it. It’s official site: http://www.mongodb.org/downloads

If you are using CentOS, RedHat or Fedora, you can use yum to install MongoDB.
The instructions can be found here: http://docs.mongodb.org/manual/tutorial/install-mongodb-on-redhat-centos-or-fedora-linux/

To configure MongoDB, refer to [Configuring MongoDB](https://github.com/esnet/simple-lookup-service/wiki/MongoDB-Configuration)  

### Java installation
The Java jdk downloads can be found here: http://www.oracle.com/technetwork/java/javase/downloads/index.html

### Installing Lookup Service

#### CentOS

**RPM Install**  
Download rpm and use yum to install it. 

**Source Install**  

After checking out the source, run the following
  1. cd `<`project`>`/tags/release-2.2/
  1. mvn install -DskipTests
  1. Copy the jar file and config files to wherever you wish to install them

To start/stop the lookup-service: [Starting/Stopping sLS](https://github.com/esnet/simple-lookup-service/wiki/Running-sLS-Core-server)  

## Configuring the Lookup Service
The config files are found in /opt/lookup-service/etc.  

## Core node
A core node allows toolkits and services to register, renew or delete registrations and may or may not run a publisher. But, it does not run *subscriber*.  

The core nodes are the source of truth in the sLS system.

To configure the core node the following config files need to be edited.
  - lookupservice.yaml
  - queueservice.yaml  

For configuration details, please refer [here ](https://github.com/esnet/simple-lookup-service/wiki/Configuring-sLS-Core-Server)

## Aggregator/Cache node
A cache node aggregates information from all the core nodes. These nodes do not allow any registrations, renewals or deletions directly from the services. Only the sLS core nodes can pass this information to the cache nodes.   

The files that need to be edited to configure a node as cache are:  
  - subscriber.yaml
Please follow the sections below for the configuration details


## Monitoring  
We recommend monitoring the VM/host using Nagios. 

### Plugins
   - Basic checks - (port - 8090 and ping)
   - Custom - perfSONAR project has a custom Nagios plugin. It can be found here: http://github.com/perfsonar/nagios/blob/master/bin/check_sls.pl. The plugin checks the number of records registered in the sLS. The best way to configure the critical and warning threshold values for the plugin will be to let the sLS run in production for a day or two to get an idea of the load on sLS and set the values based on the number of registrations in the sLS. 