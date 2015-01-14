# This document describes the QueryObjects used by the sLS clients

# Introduction

QueryObjects are very similar to Records but are used for constructing queries to the lookup service. To learn more about Records, please refer to [Records document](https://code.google.com/p/simple-lookup-service/wiki/Records)

The QueryObjects follow a similar hierarchy. The base class is called "Query". Every type of Record will have a corresponding Query. 

The following diagram shows the hierarchy.
http://simple-lookup-service.googlecode.com/svn/wiki/images/QueryHierarchy.png