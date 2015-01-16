This page describes QueryClient API  

# QueryClient  
**package** - net.es.lookup.client  

This is used to renew, delete and access the records

**Constructor**  
`  QueryClient(SimpleLS server) `-  Creates a QueryClient instance  
`  QueryClient(SimpleLS server) `-  Creates a QueryClient instance and sets the query  

**Methods**  
`  SimpleLS getServer() `-  Returns the sLS server to which the client will connect to  
`  String getRelativeUrl() `-  Return the relative url (constructed from query)  
`  Query getQuery() `-  Return the query  
`  void setQuery(Query query) `-  set the query and construct the relative url  
`  List query() `-  Return the list of records received from the sLS  