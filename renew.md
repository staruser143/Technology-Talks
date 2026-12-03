What data differs between mongo store and iceberg
Is that data required for identity matching?

If yes, 
We need to ensure the upstream process which pushes data to the iceberg should also ensure to push that too mongo store , if feasible. 

If we can't use an upstream source then we have to build a pipeline to copy data from the iceberg to the mongo store periodically.

If not required , we can continue reading from the mongo store.

If instead of doing identity matching for a single quote or application we want to do it for a batch of quotes or applications we can process them in batch too via the API. 

For upto 500 records we can process them in batch in real-time or as async execution and test the status of completion.

If beyond 500 records, we can use an offline batch job running in apache glue.


