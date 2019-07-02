Contact perfsonar developers for the perfsonar rabbitmq exchange credentials.  

Sample Configuration file:  

     queue:
       - type: "rabbitmq"
         name: "dev-queue"
         host: "localhost"
         username: "abc"
         password: "xyz"
         vhost: "vhostname"
         port: 5672
         exchange_name: "exhange_name"
         exchange_type: "fanout"
         queue_durability: true
         queue_exclusive: true
         queue_autodelete: true
         queries:
           - "all"
      destination:
       - type: "elastic"
         url: "http://localhost:9200/"
         write_index: "perfsonar_write"
         search_index: "perfsonar"
         document_type: "records"
      thread_pool: 100