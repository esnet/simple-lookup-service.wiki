**MongoDB**

If MongoDB is CPU bound, try adding indexes to see if that helps with the performance. For sLS we recommend adding an index for "type" and "uri".  

Log into mongo shell and type
`db.services.createIndex( { uri: 1 },{background: true} )` 
`db.services.createIndex( { type: 1 },{background: true} )`    

The above command creates indexes for uri and type in the background and in ascending order.


**IllegalStateException error from MongoDB**  
If you get this error and you have lines to the effect, `unable to getLastError().... Connection may have been reused...", then the maxIncomingConnections are too low. Try setting them to a higher value.

_Note_: Usually, the default value in Mongo DB is sufficient for sLS use case.

