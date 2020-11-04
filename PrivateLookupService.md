This page describes how to deploy a private lookup-service

# Introduction
Deploying a private perfSONAR LS instance involves the following steps:

1. Installation of sLS 
1. Configuring/Starting sLS
1. Installation of LS "BootStrap" Service
1. Configuring/Starting the bootstrap service
1. Configuring the toolkit instances

## Installation of sLS
The sLS installation instructions can be found [here](https://github.com/esnet/simple-lookup-service/wiki/LS-Installation-(Elasticsearch))

## Configuring sLS
If you use the rpm, the config files will be installed in /etc/lookup-service

_**lookupservice.yml**_: Configure the LS host and port information. The rest of the settings can have the default values.

Start the service by running:

`service lookup-service start`

## Installation of Bootstrap file
Create an activehosts.json file containing the following:
```
{
  "hosts": [
    {
      "priority": 100,
      "locator": "<sls-url>",
      "status": "alive"
    }
  ]
}
```
If you have multiple LS, `priority` can be used to prefer one server over the other. If you would like to balance the load, then set priority to be the same for all the sLS URLs.

Make sure `activehosts.json` is accessible via web.

## Alternate Installation of LS BootStrap Service with Heartbeat
Download and install the rpm: _**perl-perfSONAR_PS-SimpleLS-BootStrap-server**_
    
1. `rpm -hUv http://software.internet2.edu/rpms/el7/x86_64/RPMS.main/Internet2-repo-0.7-1.noarch.rpm`

1. `yum -y install perl-perfSONAR_PS-SimpleLS-BootStrap-server`

## Configuring/Starting the bootstrap service
1. The config file can be found in /opt/SimpleLS/bootstrap/etc
1. Edit the hosts-server.yml file
1. Each host entry contains the following: locator, priority and status  
_**locator**_: the sLS URL of the private instance  
_**priority**_: Currently we do not use the priority field. So, this can be set to ~  
_**status**_: Set it to 'unknown'
1. Save the configuration
1. Start/Restart the bootstrap service using {{{service simple_ls_bootstrap_server start|stop|restart }}}
1. This will output an activehosts.json file. Make sure the file is accessible via web.


## 5. Configuring toolkit instances
The bootstrap client is installed in each toolkit instance. Update it to point at the bootstrap file (activehosts.json).

To change the URL in the client, do the following:
  * The config file is located in /opt/SimpleLS/bootstrap/etc
  * Edit hosts-client.yml.
  * Set the locator information with the complete URL of the activehosts.json file (the one you configured for web access in Step 4. Configuring the bootstrap file)
  * Start/Restart the client by running `service simple_ls_bootstrap_client start|restart|stop`

## A word about Security
The private sLS instance will not be globally visible but can still be accessible if the URL is available. If you want a private sLS for security reasons, there are 2 ways of achieving this:
* you can use a private address that can be accessed only within your network.
* you can secure access by using ACLs or IPTables,
