# This page describes Query API for client.

# Query

### ***package*** - net.es.lookup.queries

This is the "base" class for all the queries. 

**Constructor**:
|| Query()|| Creates a Query instance||
|| Query(Map key-Values)|| Creates a Query instance and populates the key-values. ||

**Methods**:
|| Map<String,Object> getMap()|| This method returns a map of the key-value pairs that forms the record.||
|| void setMap(Map map)  || generates the Record's key-value pairs from the map. The key-value pairs must be validated and if they cannot be validated return error. ||
|| void add(Listkey, Object value) || Add the key-value pair to the Record.||
||  Object getValue(String key)  || Return the value for the specified key ||
|| List  getTTL()|| convert the TTL to long integer and return it||
|| void setTTL(List  ttl) || Convert the long integer to ISO 8601 format and save it ||
|| List getRecordState() || Return the state of the record. Note: ||
|| void setRecordState(List states) || Set the record-state. ||
|| List getRecordType() || Return the type of record.||
|| void setRecordType(List types) || Set the record-type. ||
|| List getURI() || Return the relative URI of the record.||
|| void setRecordURI(List uri) || Set the record uri(s). ||
|| List getExpires() || Convert ISO 8601 to language supported Date format. Note: This does not have a corresponding setter method.||
|| void setRecordExpires(List expires) || Convert to ISO8 601 string. ||