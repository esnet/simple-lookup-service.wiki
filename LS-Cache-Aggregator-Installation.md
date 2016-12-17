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
  - 9200 

 

The files that need to be edited to configure a node as cache are:  
  - subscriber.yaml
Please follow the sections below for the configuration details

Instructions coming soon!
