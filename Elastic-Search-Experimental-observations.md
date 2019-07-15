# Observations
## Invoker
* Has periodic rise and fall of memory usage if no process being executed on it
* Ridge like memory usage when process is being executed
* **Sudden spike in memory usage if an operation is forced to cancel between execution** 
* Inserting 1,000 records takes 5-min 15-sec

## Service Elastic Search
* Slower than MongoDbDAO as creating a connection to the server and closing it every time rather than using a single instance

## Tests
### Stress Test
> 10,000 X 2(parallel) requests in serial with 1,000 X 2(parallel) 

Result: 
* Memory usage increases for serial executions 
* Memory usage easily below 40MB for running processes