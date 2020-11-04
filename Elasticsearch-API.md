## Elasticsearch API
Starting from v3.0, users can directly use the elasticsearch API to query the lookup-service. 

The API can be accessed at

**URL**: <hostname>/lookup/_search  
**OPERATION**: GET/POST

Example: http://\<hostname\>/lookup/_search 

## NOTE
* hostname should not contain the lookup service port number (8090).  
* Only GET/POST methods on /lookup/_search are allowed
* No other index operations (creation/deletion) are allowed. 

Example Query: Get host records registered with a specific client-uuid

```
GET http://<hostname>/lookup/_search

{
  "from": 0, "size": 20,
  "query": { 
    "bool": { 
    "must": [
      { "match": { "client-uuid":   "CD9D4FB9-ACEF-11EB-B1E1-89BC720F1250" } }
     ],
     "filter": [ 
        { "term": { "type": "host" } } 
      ]
    }
  }
}
```

Refer to [elasticsearch documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl.html)