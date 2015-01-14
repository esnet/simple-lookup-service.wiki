# This page describes RecordManager API

# RecordManager

### ***package*** - net.es.lookup.client

This is used to renew, delete and access the records

**Constructor**:
|| RecordManager(SimpleLS server)|| Creates a RecordManager instance||
|| RecordManager(SimpleLS server, String recordUri)|| Creates a RecordManager instance and sets the record uri ||

**Methods**:
|| SimpleLS getServer()|| Returns the sLS server to which the client will connect to||
|| String getRecordUri() || Return the record-uri ||
|| void setRecordUri(String relativeUrl)|| the record uri (relative part) to be used for accessing or editing record||
|| Record renew() || Renew the Record and return response received. If record uri is not set, then it throws an error.||
|| Record getRecord() || Retrieves the Record and return the response received. If record uri is not set, then it throws an error.||
|| Record getKeyValueInRecord(String key) || Modify the record uri and then Retrieves the key-value Record and return the response received. If record uri is not set, then it throws an error.||
|| Record delete() || Delete the Record and return response received. If record uri is not set, then it throws an error.||