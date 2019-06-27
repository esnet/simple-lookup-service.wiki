The lookup service supports bulk renewals from version 2.3 onwards. Bulk renewals allow clients to renew multiple record-ids in the same request. 
## Http Request
**Service EndPoint:** /lookup/records

**HTTP Method:** PUT

**Content-type:** application/json

**Request Body:**
```
    {
     "record-uris": [list of record uris to be renewed],
     "ttl": <iso duration> 
    }
```

## Http Response

### 200 OK
**Status:** Success 

Server processed request. The Http Status refers to overall status of the request. Client must check the response body for renewal errors

**Response**
    
 ```
    {  
     “total”: <count of total records sent>,  
     “renewed”: \<count of renewed records\>,  
     “failures”: \<count of failures\>,  
     “failed-uris”: \[list of failed uris\],  
     “error-codes”: \[list of error codes - corresponds to failed_uris\],  
     “error-message”: \[list of error messages - corresponds to failed uris\]  
     }
```

**Error codes:**
```
    21: expired record
    22: record not found
```

---

### 400 
**Status:** Bad Request

Request invalid. Server failed to process request.

---

### 500 
**Status:** Internal Server Exception

Server failed to process request.

---

