# This page describes Record API for client.

# Record

### ***package*** - net.es.lookup.records

This is the "base" class for all the records. 

**Constructor**:
|| Record (String type)|| Creates a Record instance based on record type||
|| Record(Map key-Values)|| Creates a Record instance and populates the key-values. After population, the, it is mandatory to check if record-type is specified. Else, throw an error. ||

**Methods**:
|| Map<String,Object> getMap()|| This method returns a map of the key-value pairs that forms the record.||
|| void setMap(Map map)  || generates the Record's key-value pairs from the map. The key-value pairs must be validated and if they cannot be validated return error. ||
|| void add(String key, Object value) || Add the key-value pair to the Record.||
||  Object getValue(String key)  || Return the value for the specified key ||
|| Record duplicate() || create an instance copy of this Record and return it. Throw error if it cannot be created ||
|| boolean validate()  || check if the Record has been created with a type. Also, check if values are list of one or more string ||
|| long getTTL()|| convert the TTL to long integer and return it||
|| void setTTL(Long ttl) || Convert the long integer to ISO 8601 format and save it ||
|| String getRecordState() || Return the state of the record. Note: There is no corresponding setter method. ||
|| String getRecordType() || Return the type of record. Note: there is no corresponding setter method.||
|| String getURI() || Return the relative URI of the record. Note: There is no corresponding setter method||
|| DateTime getExpires() || Convert ISO 8601 to language supported Date format. Note: This does not have a corresponding setter method.||