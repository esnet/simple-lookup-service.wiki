This page describes Subscriber API  

# Subscriber  
**package** - net.es.lookup.client  

This is used to subscribe to sLS  

**Constructor**:  
`  Subscriber(SimpleLS server, Query query) `-    Creates a Subscriber instance with Simple server and query  
`  Subscriber(SimpleLS server, Query query, String subscribeRequestUrl) `-    Creates a Subscriber instance and sets the query and subscribe url  

**Methods**:  
`  SimpleLS getServer() `-    Returns the sLS server to which the client will connect to  
`  Query getQuery() `-   Return the query  
`  String getSubscribeRequestUrl() `-   Return the subscribe Request url  
`  String getQueueUrl() `-   Return the queue url to which the client will listen  
`  String String getQueue() `-   Return the Queue id  
`  void initiateSubscription() `-   Create a Http POST to retrieve queue information  
`  void startSubscription() `-   Start listening to the queue. Creates a non-blocking connection. This requires the listener to be set  
`  void stopSubscription() `-   Stop listening to the queue  
`  Record retrieveMessage() `-   A blocking connection that retrieves a single message and returns  
`  SubscriberListener addListener(SubscriberListener listener) `-   Adds the listener.(for non-blocking calls)  
`  SubscriberListener removeListener(SubscriberListener) `-   Removes the listener (for nonblocking calls)  