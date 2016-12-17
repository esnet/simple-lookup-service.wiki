# Introduction

This page shows you how to upgrade the Simple Lookup Service. If this is a new install, then you may want to refer to this: [LSInstallation](https://github.com/esnet/simple-lookup-service/wiki/LSInstallation)

# System Requirements  
The following hardware configuration is recommended:
  - Hard disk =  50G-100G
  - Memory - 4G
  - Cores - 4

# Ports (ACLs)  
The sLS requires the following ports to be open
  - 8090
  - 5672

# Upgrade process from 2.1
1. Install/Update sLS rpm. 
    * If you have I2 repo configured then run:  
      `yum clean all`  
      ` yum update` 
    * If not, then download rpm from here and install using yum: [lookup-service-2.2-8.noarch.rpm]     (http://software.internet2.edu/rpms/el6/x86_64/RPMS.main/lookup-service-2.2-8.noarch.rpm)  
1. Ensure lookup-service config has the correct host-name and port: (/etc/lookup-service/lookupservice.yaml).   
1. Restart lookup-service: `service lookup-service restart`  
1. Go to: http://<hostname:8090>/lookup/records to check if your lookup service is up and running. 
1. To install sLS cache: please follow instructions here: https://github.com/esnet/simple-lookup-service/wiki/LS-Cache-Aggregator-Installation 

# Upgrade from older versions
Configure MongoDB yum repo and install MongoDB 3.x. Follow instructions from here: [MongoDB Installation](https://docs.mongodb.org/manual/tutorial/install-mongodb-on-red-hat/#configure-the-package-management-system-yum)  
1. Configure MongoDB.  Config file: /etc/mongod.conf.
1. Run mongodb - service mongodb start  
1. Follow instructions in the previous section