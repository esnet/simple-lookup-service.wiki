# Observations

## PC specs
* 2012 Mac mini
* 16GB memory
* i7-2.3GHz

## Invoker
* Has periodic rise and fall of memory usage if no process being executed on it
* Ridge like memory usage when process is being executed
* Inserting 1,000 records takes 5-min 15-sec

## Service Elastic Search
* Slower than MongoDbDAO as creating a connection to the server and closing it every time rather than using a single instance
* All tests conducting on single instance of elastic search

## Tests
## Insert Single Stress Test (Locust)

### Test 1
* Users - 10
* Hatch rate - 1 user/second
* Average response time - 400ms

***

### Test 2
* Users - 10
* Hatch rate - 10 user/second
* Average response time - 470ms

***

### Test 3
* Users - 100
* Hatch rate - 10 user/second
* Average response time - 2,000ms

***

### Test 4
* Users - 100
* Hatch rate - 25 user/second
* Average response time - 2,100ms

***

### Test 5
* Users - 1000
* Hatch rate - 10 user/second
* Average response time - 99,710ms

***

### Test 6
* Users - 1000
* Hatch rate - 25 user/second
* Average response time - 94,972ms

***

## Insert Bulk Stress Test (Locust)

### Test 1
* Users - 10
* Hatch rate - 1 user/second
* Average response time - 70ms

***

### Test 2
* Users - 10
* Hatch rate - 10 user/second
* Average response time - 54ms

***

### Test 3
* Users - 100
* Hatch rate - 10 user/second
* Average response time - 106ms

***

### Test 4
* Users - 100
* Hatch rate - 25 user/second
* Average response time - 95ms

***

### Test 5
* Users - 1000
* Hatch rate - 10 user/second
* Average response time - 32,482ms

***

### Test 6
* Users - 1000
* Hatch rate - 25 user/second
* Average response time - 31,000ms

***