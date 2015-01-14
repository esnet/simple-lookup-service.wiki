# Some client  examples to interact with sLS

# sLS Clients

We have clients available in the following languages:
  1. [Command Line](http://code.google.com/p/simple-lookup-service/wiki/ClientExamples#Command_Line_Client_examples)
  1. [Perl](http://code.google.com/p/simple-lookup-service/wiki/ClientExamples#Perl_Client_examples)
  1. Java

# Command Line Client examples

The following examples use curl as the command line client

## Registration

**Example 1:**
curl -v -H "Content-Type: application/json" –X POST -d '{"group-domains”:"es.net","service-locator":[Ping Responder"]("nash-owamp.es.net"],"service-name":["ESnet-nash),"service-type”:"ping","type”:"service"}' http://your-sLS.yourdomain.org:8090/lookup/records

**Example 2:**
curl -v -H "Content-Type: application/json" –X POST -d '{"type":[http://your-sLS.yourdomain.org:8090/lookup/records

## Query

curl -v -H "Content-Type: application/js" -X GET http://your-sLS.yourdomain.org:8090/lookup/records/?group-domains=es.net\&service-type=ping\&type=service\&operator=any

## Renew

curl -v -H "Content-Type: application/json" -X POST http://your-sLS.yourdomain.org:8090/lookup/`<`record-type`>`/`<`service-id`>`

## Delete

curl -v -H "Content-Type: application/json" -X DELETE http://your-sLS.yourdomain.org:8090/lookup/`<`record-type`>`/`<`service-id`>`

## Access Record

curl -v -H "Content-Type: application/json" -X GET http://your-sLS.yourdomain.org:8090/lookup/`<`record-type`>`/`<`service-id`>`

## Access key-value pair in Record

curl -v -H -X GET http://your-sLS.yourdomain.org:8090/lookup/`<`record-type`>`/`<`service-id`>`/service-domain

For example, get info for a particular host:

curl -v -H -X GET http://antg.es.net:8090/lookup/records?type=host&host-name=bost-pt1.es.net
 
### Get Service

curl -v -H "Content-Type: application/json" -X GET http://your-sLS.yourdomain.org:8090/lookup/service/<service-id`>`
 

# Perl Client examples

The Perl Client can be found here:
https://code.google.com/p/perfsonar-ps/source/browse/#git%2FShared%2Flib%2FSimpleLookupService
## Registration

Registering a service record to the sLS
```
#!/usr/bin/perl

use SimpleLookupService::Client::SimpleLS;

use perfSONAR_PS::Client::LS::PSRecords::PSService;
use SimpleLookupService::Client::Registration;

my $hostname = "your-sLS.yourdomain.org";
my $port = 8090;

my $server = SimpleLookupService::Client::SimpleLS->new();
$server->init( { host => $hostname, port => $port } );
$server->connect();

//if needed add a check to see if server status is "alive" and do the registration.
my $service = new perfSONAR_PS::Client::LS::PSRecords::PSService();
$service->init(
        serviceLocator => "10.0.1.37",
        serviceType => "ping",
        serviceName => "ESnetPing",
        serviceVersion => "1",
        serviceHost => "10.0.1.37",
        domains => "es.net",
        siteName => "ESnet-Test",
        city => "Berkeley",
        region => "CA",
        country => "US",
        zipCode => "97002",
        latitude => "37.87",
        longitude => "-122.8",
);
my $ls_client = new SimpleLookupService::Client::Registration->new();
$ls_client->init({server => $server, record => $service});
my ($resCode, $res) = $ls_client->register();
```

## Query

The following queries for an interface record and retrieves the MTU
```
use SimpleLookupService::Client::SimpleLS;
use perfSONAR_PS::Client::LS::PSRecords::PSService;
use perfSONAR_PS::Client::LS::PSRecords::PSInterface;
use SimpleLookupService::Client::Bootstrap;
use SimpleLookupService::Client::Query;
use SimpleLookupService::QueryObjects::Network::InterfaceQueryObject;

my $hostname = "ndb1.internet2.edu";
my $port = 8090;

my $server = SimpleLookupService::Client::SimpleLS->new();
$server->init( { host => $hostname, port => $port } );
$server->connect();

my $query_object = SimpleLookupService::QueryObjects::Network::InterfaceQueryObject->new();
$query_object->init();
$query_object->setInterfaceAddresses( '198.129.254.74' );

my $query = new SimpleLookupService::Client::Query;
$query->init( { server => $server } );

my ($resCode, $res) = $query->query( $query_object );

# do something with the result

$res = shift @$res;
my $interface_capacity = $res->getInterfaceCapacity()->[0]("host"],"group-domains":"es.net","host-name":["nash-owamp.es.net"],"host-OS":"Linux"}');
my $interface_mtu = $res->getInterfaceMTU()->[0];
print $interface_mtu;
```
