This page describes the client API

# Introduction

The Simple Lookup Service has been designed to be generic and easy to use. Even though, the sLS can be used directly by applications or by users using command line programs like curl, the intention is to make life easier for users by providing client libraries in different languages. Currently, we are working towards Java, Perl and Python libraries.

The aim of this document is to specify a common client API for all the languages. This will allow users to easily switch between different client libraries and in developing their own client libraries in other languages.

We have clients in the following languages:  
1. Command Line  
2. Perl  
3. Java  
4. Python (query only)  

# Installation
## 1. Command Line
The command line arguments can be found here: http://github.com/esnet/simple-lookup-service/tree/master/lookup/simple-lookup-service-client-examples

## 2. Perl 
Perl clients can be found in the perfSONAR repo: http://github.com/perfsonar/perl-shared/tree/master/lib/SimpleLookupService

## 3. Java
Java clients can be downloaded here: http://github.com/esnet/simple-lookup-service/tree/master/lookup/

To build, run  
```
mvn install -DskipTests
```

## 4. Python
Only query client is supported at this time. The python client is available in PyPi. (
https://pypi.python.org/simple/sls-client/)

To install: run

```
easy_install sls-client
```

Two wrapper functions are available:  
1) sls_dig - to retrieve information about a host  
2) find_ps_ma - retrieves a list of MAs that has test results for a given host or IP  

# Client

The following is a curl based example for a registration request:

```
curl -v -H "Content-Type: application/json" –X POST -d '{"type”:[ "service"],"domains”:[ "ESnet"],"service-locator":["locator-url"],"service-name":["ESnet-nash"],"service-type”:[ "ping"]}' http://somehost:8090/lookup/records 
```

If we look at the above example, we see that, we have the data section that specifies the record to be registered and then, there is the actual connection itself(hostname, port, type of connection, etc). At the bare minimum, we need to configure these to send data to lookup service. Same is the case with other operations on the lookup service.

So, the client API has 2 main components:
  - Host
  - Records/QueryObjects

## Host

This component will allow the users to configure the Lookup Service host to talk to. For example, you will be able to configure the hostname, port, wire level connections, etc

   - [SimpleLS](SimpleLS)
 
## Records/QueryObjects

### [Records](Records)

Users can use this to create the record or queries. These will typically come with helper functions for easy creation of records (getters, setters, validation, etc)

For more details, refer to  [Records](Records) document.
![RecordHierarchy](images/RecordHierarchy.png)

**Records API**
  - [Record](Record)
  - [ServiceRecord](ServiceRecord)
  - [HostRecord](HostRecord)
  - [InterfaceRecord](InterfaceRecord)
  - [PersonRecord](PersonRecord)

### QueryObjects (to be deprecated soon)
The QueryObjects are very similar to Records. While the Records represent the record structure in the Simple Lookup Service, the QueryObjects are used to build queries. For example, one difference between Records and QueryObjects is QueryObject has the "Operator" field. QueryObjects will have getters and setters for all the fields. For more details about QueryObjects, please refer to [QueryObjects document](QueryObjects)

**QueryObjects API**
  - [Query](Query)
  - [ServiceQuery](ServiceQuery)
  - [HostQuery](HostQuery)
  - [InterfaceQuery](InterfaceQuery)
  - [PersonQuery](PersonQuery)

## Client
sLS client defines an interface for each of the allowed operations on the lookup service. The interface will take a host and record or queryobject and perform the operation on lookup service. For example, to register a record, a [RegistrationClient](RegistrationClientAPI) will be used. It will take a host and a record and do a HTTP post to register the record with the lookup service.

![Client Diagram](images/LSClient.png)

The following lists the interfaces are defined for the client.
  1. [RegistrationClient](RegistrationClientAPI)
  1. [RecordManager](RecordManagerAPI) (renew, delete, access service)
  1. [QueryClient](QueryClientAPI) (to be deprecated soon)