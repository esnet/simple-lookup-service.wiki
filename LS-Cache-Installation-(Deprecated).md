If you want to deploy a cache or an aggregator to improve the query performance of sLS for your users, then use the following instructions

# Introduction
A cache node aggregates information from all the core nodes. These nodes do not allow any registrations, renewals or deletions directly from the services. Only the sLS core nodes can pass this information to the cache nodes. 

# System Requirements  
The following hardware configuration is recommended:
  - Hard disk = 100G
  - Memory - 16G
  - Cores - 4

# Ports (ACLs)  
The sLS requires the following ports to be open
  - 5672
  - 80/443

# Download

### RPM

The SimpleLookupService Cache rpm is available in yum repo here: 
http://software.internet2.edu/rpms/el6/x86_64/RPMS.main/lookup-service-subscriber-2.2-8.noarch.rpm
### Source

Checkout source:
git clone git@github.com:esnet/simple-lookup-service.git

## Dependencies

System Requirements: x86_64+CentOS 6 is recommended. 


This software requires the following:
  1. elasticsearch
  1. java-1.8.0-openjdk
	
In addition,

If you are using the rpm to install, then you will need
  1. chkconfig
	
If you are installing from source, then you will need
  1. maven

# Installation
### elasticsearch installation:

Download elasticsearch and install it. It’s official site: https://www.elastic.co/products/elasticsearch

Installation Instructions can be found [here](https://www.elastic.co/downloads/elasticsearch)

Make sure you configure elasticsearch to restart after system reboots!!

`sudo chkconfig --add elasticsearch`
  

### Java installation
The Java jdk downloads can be found here: http://www.oracle.com/technetwork/java/javase/downloads/index.html
The files that need to be edited to configure a node as cache are:  
  - subscriber.yaml
Please follow the sections below for the configuration details

## Installing Lookup Service Cache

#### CentOS

**RPM Install**  
Download [rpm](http://software.internet2.edu/rpms/el6/x86_64/RPMS.main/lookup-service-subscriber-2.2-8.noarch.rpm) and use yum to install it. 

**Source Install**  
Coming soon!!

To start/stop the lookup-service-subscriber: `service lookup-service-subscriber start|stop`

The cache can be accessed at: http://<host-name>/sls-cache/

To configure the cache, please refer to [instructions here](https://github.com/esnet/simple-lookup-service/wiki/Configuring-sLS-Cache-Aggregator)

If you are configuring a perfsonar cache, please contact the perfsonar-dev mailing list for auth credentials.