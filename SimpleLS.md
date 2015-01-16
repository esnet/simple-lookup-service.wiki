This page describes the SimpleLS API  

# SimpleLS  
**package** - net.es.lookup.client  

This describes the SimpleLS server and properties of its connection. For example, type of connection, data to be sent, etc  

**Constructor**  
`  SimpleLS(String host, int port) `-  Creates a SimpleLS instance with host and port and connectionType set to GET  
`  SimpleLS(String host, int port, String connectionType) `-  Creates a SimpleLS instance with host,port and connectionType. Check if connection is GET,POST,DELETE  

**Methods**  
`  String getHost() `-  Returns the host information  
`  int getPort() `-  Return the port information  
`  String getResponse() `-  Returns the response received the last time send() was called  
`  int getResponseCode() `-  Returns the response code received the last time send() was called  
`  String getErrorMessage() `-  Returns the error response received the last time send() was called  
`  int getTimeout() `-  Return Timeout in milliseconds  
`  void setTimeout(int milliseconds) `-  Set the timeout  
`  String getRelativeUrl() `-  Returns the relative part of url  
`  void setRelativeUrl() `-  Set the relative part of url  
`  String getConnectionUrl() `-  Returns the complete url  
`  String getConnectionType() `-  Return the http connection type. Valid types for sLS are GET,POST and DELETE  
`  void setConnectionType(String connectionType) `-  set the http connection type. Valid types for sLS are GET,POST and DELETE  
`  String getStatus() `-  Returns the status of the host. Must be used after calling connect(). The possible values are : ALIVE,UNKNOWN, UNREACHABLE  
`  long getLatency() `-  Returns the latency recorded when connect() was called. It is measured in milliseconds  
`  String getData() `-  Returns the data to be sent  
`  void setData(String data) `-  Sets the data. Used for POST operation  
`  void connect() `-  Sends a ping request and measures RTT  
`  void send() `-  Sends HTTP request(GET,POST or DELETE). Throws error if there is an error in connection  