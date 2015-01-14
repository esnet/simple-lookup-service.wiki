# This page describes the client API

# Introduction

The Simple Lookup Service has been designed to be generic and easy to use. Even though, the sLS can be used directly by applications or by users using command line programs like curl, the intention is to make life easier for users by providing client libraries in different languages. Currently, we are working towards Java, Perl and Python libraries.

The aim of this document is to specify a common client API for all the languages. This will allow users to easily switch between different client libraries and in developing their own client libraries in other languages.

# Client

The following is a curl based example for a registration request:

```
curl -v -H "Content-Type: application/json" –X POST -d '{"type”:[ "service"],"domains”:[ "ESnet"],"service-locator":[Ping Responder"]("nash-owamp.es.net"],"service-name":["ESnet-nash),"service-type”:[ "ping"]}' http://somehost:8090/lookup/records 
```

If we look at the above example, we see that, we have the data section that specifies the record to be registered and then, there is the actual connection itself(hostname, port, type of connection, etc). At the bare minimum, we need to configure these to send data to lookup service. Same is the case with other operations on the lookup service.

So, the client API has 2 main components:
  - Host
  - Records/ QueryObjects

## Host

This component will allow the users to configure the Lookup Service host to talk to. For example, you will be able to configure the hostname, port, wire level connections, etc

   - [SimpleLS](http://code.google.com/p/simple-lookup-service/wiki/SimpleLS)
 
## [Records](http://code.google.com/p/simple-lookup-service/wiki/Records) /QueryObjects

### [Records](http://code.google.com/p/simple-lookup-service/wiki/Records)

Users can use this to create the record or queries. These will typically come with helper functions for easy creation of records (getters, setters, validation, etc)

For more details, refer to  [Records](http://code.google.com/p/simple-lookup-service/wiki/Records) document.

The diagram is given here for reference:
http://simple-lookup-service.googlecode.com/svn/wiki/images/RecordHierarchy.png

**Records API**
  - [Record](http://code.google.com/p/simple-lookup-service/wiki/Record)
  - [ServiceRecord](http://code.google.com/p/simple-lookup-service/wiki/ServiceRecord)
  - [HostRecord](http://code.google.com/p/simple-lookup-service/wiki/HostRecord)
  - [InterfaceRecord](http://code.google.com/p/simple-lookup-service/wiki/InterfaceRecord)
  - [PersonRecord](http://code.google.com/p/simple-lookup-service/wiki/PersonRecord)

### QueryObjects

The QueryObjects are very similar to Records. While the Records represent the record structure in the Simple Lookup Service, the QueryObjects are used to build queries. For example, one difference between Records and QueryObjects is QueryObject has the "Operator" field. QueryObjects will have getters and setters for all the fields. For more details about QueryObjects, please refer to [QueryObjects document](https://code.google.com/p/simple-lookup-service/wiki/QueryObjects)


**QueryObjects API**
  - [Query](http://code.google.com/p/simple-lookup-service/wiki/Query)
  - [ServiceQuery](http://code.google.com/p/simple-lookup-service/wiki/ServiceQuery)
  - [HostQuery](http://code.google.com/p/simple-lookup-service/wiki/HostQuery)
  - [InterfaceQuery](http://code.google.com/p/simple-lookup-service/wiki/InterfaceQuery)
  - [PersonQuery](http://code.google.com/p/simple-lookup-service/wiki/PersonQuery)

## Client

sLS client defines an interface for each of the allowed operations on the lookup service. The interface will take a host and record or queryobject and perform the operation on lookup service. For example, to register a record, a [RegistrationClient](http://code.google.com/p/simple-lookup-service/wiki/RegistrationClientAPI) will be used. It will take a host and a record and do a HTTP post to register the record with the lookup service.

The following lists the interfaces are defined for the client.

  1. [RegistrationClient](http://code.google.com/p/simple-lookup-service/wiki/RegistrationClientAPI)
  1. [RecordManager](http://code.google.com/p/simple-lookup-service/wiki/RecordManagerAPI) (renew, delete, access service)
  1. [QueryClient](http://code.google.com/p/simple-lookup-service/wiki/QueryClientAPI)
  1. [Subscriber](http://code.google.com/p/simple-lookup-service/wiki/SubscriberAPI)