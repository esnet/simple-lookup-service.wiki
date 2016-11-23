The sLS Cache/Aggregator consists of 2 components:  
1. lookup-service-subscriber for receiving messages  
1. elasticsearch to store the messages  


## lookup-service-subscriber  
It uses a rabbitmq client to connect to a rabbitmq server and listen to incoming messages. The rabbitmq server is currently deployed at ESnet. If you would like to subscribe to the perfSONAR lookup-service registrations, please contact perfSONAR developers for user crdentials.

## elasticsearch
The latest version of elasticsearch (5.0.0) is used as the backend storage. The elasticsearch can be queried directly using the QueryDSL language. Please refer to [elasticsearch docs] (https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html) for details.

Some example queries are given here:

### Querying for all hosts from the cache:
    URL: http://<hostname:port>/perfsonar/records/_search
    {
     "query":{
    	 "bool":{
    	 	 "must":[
    		 	 {"match": {"type": "host"}
    			 }
    			 ]
    	         }
    	
          },
       "_source":["host-name"]
      }

