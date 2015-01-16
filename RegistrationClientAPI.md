This page describes RegistrationClient API  

# RegistrationClient

**package** - net.es.lookup.client  

This is used for registering records to the sLS.  

**Constructor**:  
`  RegistrationClient(SimpleLS server) `-  Creates a RegistrationClient instance  
`  RegistrationClient(SimpleLS server, Record record) `-  Creates a RegistrationClient instance and sets the record filed  

**Methods**:  
`  SimpleLS getServer() `-  Returns the sLS server to which the client will connect to  
`  Record getRecord()  `  Returns Record which is to be registered. If none is set, returns null  
`  void setRecord(Record record) `-  Sets the record. Must be thread safe  
`  String getRelativeUrl() `-  Return the relative url   
`  void setRelativeUrl(String relativeUrl) `-  the relative url to be used for registering the record  
`  Record register() `-  Register the record with LS and return the record that was registered  