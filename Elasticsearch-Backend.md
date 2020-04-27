Starting from v3.0 the lookup service uses elasticsearch as its backend. Elasticsearch uses REST/JSON and has an extensive search/Query DSL API. Clients can leverage this API to query the data extensively and provide interesting insights about the data. 

The existing Lookup Service API will continue to work with elasticsearch. However, the Lookup Service Query API will be deprecated in future.

## Installation
Instructions can be found [here](https://www.elastic.co/guide/en/elasticsearch/reference/current/install-elasticsearch.html)

## Configuration
Host: localhost (default)  
Port: 9200 (default port)

elasticsearch can be accessed only by processes running on the same host. To allow clients to send search queries, we allow HTTP GET and POST methods on specific lookup-service indices using apache rules.

