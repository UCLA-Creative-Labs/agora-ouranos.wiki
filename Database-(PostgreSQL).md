We decided to take our database simply. We chose `PostgreSQL` because of its ACID property. ACID is a property that relational data stores offer, like `PostgreSQL`, offer. ACID stands for Atomic, Consistent, Isolated, Durable. 

- **Atomic**: every operation in a transaction either succeeded or rolled back
- **Consistent**: after every transaction, the database maintains its integrity
- **Isolated**: transactions do not depend on one another
- **Durable**: applying a transaction is permanent

In terms of tradeoffs, it seemed more reasonable to be limited database horizontal scalability for easy use and consistency. 

## Approach

We have a singular table that has two columns: `timestamp` and `data`.

- **`timestamp`**: the time when data is put into the database
- **`data`**: the json data of a singular stroke

## Notes

Improvements would be to implement [read replicas](https://blog.timescale.com/blog/scalable-postgresql-high-availability-read-scalability-streaming-replication-fb95023e2af) to provide high availability to scale.