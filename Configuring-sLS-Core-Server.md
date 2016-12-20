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

### Sample lookupservice.yaml  
     lookupservice:  
      host: 'localhost'  
      port: 8090   
      lease:   
        max: 2592000   
        default: 7200   
        min: 1800  
      coreservice: 'on'  
      cacheservice: 'off'  
 
     database:
      DBUrl: '127.0.0.1'
      DBPort: 27017
      DBName: 'LookupService'
      DBCollName: 'services'
      username: 'username'
      password: 'password'
      pruneInterval: 3600
      pruneThreshold: 300

## Publisher settings - queueservice.yaml
### queue settings
  - queueservice - on/off, set it to off
  - host -  the message exchange point(s) [ps-mexchg.es.net.ps-mexchg-west.es.net]
  - port - message exchange point port (default: 61616)
  - protocol - protocol to communicate to message exchange point. Set it to 'tcp'
  - batch_size - number of records to be sent in push operation to message exchange point(Default: 500)
  - push_interval - the interval at which push operation needs to be done.

### Messages
    persistent - true/false, false if you do not want message exchange point to store messages
    ttl - ttl of the messages sent to message exchange point. (default: 3600)

### Sample queueservice.yml for publisher  

     queueservice: 'on'
     batch_size: 300
     push_interval: 300000
     polling_interval: 10000

     host: 'ps-mexchg-west.es.net'
     username: "abc"
     password: "xyz"
     vhost: "perfsonar"

     exchange_name: "sls_exchange1"
     exchange_type: "fanout"
     durable: true