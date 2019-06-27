** **sLS cache never reached GA status and has is now being deprecated.** **

The sLS Cache/Aggregator consists of 2 components:    
* sLS subscriber  
* Elasticsearch storage


## sLS subscriber  
It uses a rabbitmq client to connect to a rabbitmq server and listen to incoming messages. The rabbitmq server is currently deployed at ESnet. If you would like to subscribe to the perfSONAR lookup-service registrations, please contact perfSONAR developers for user credentials.

## Storage
The latest version of elasticsearch (5.0.0) is used as the backend storage. The elasticsearch can be queried directly using the QueryDSL language. Please refer to [elasticsearch docs] (https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html) for details.

Some example queries are given here:

### Querying for all hosts from the cache:
    URL: http://<hostname>/sls-cache/perfsonar/records/_search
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


### Display all es.net domain records using elasticsearch python client
    from elasticsearch import Elasticsearch
    from elasticsearch.helpers import bulk, streaming_bulk
    from sls_client.query import *
    from sls_client.records import *

    es = Elasticsearch([{'host':<REPLACE-HOSTNAME>}])
    index="perfsonar"

    res = es.search(index=index, q='group-domains:es.net')

    print("Got %d Hits:" % res['hits']['total'])

    res = es.search(index=index, q='group-domains:es.net', size=res['hits']['total'])
    for hit in res['hits']['hits']:
        print(hit["_source"])
