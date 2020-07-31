One of the downsides of horizontally scaling your backend is the work needed to allow for horizontal distribution. In other words, how do you get your `X-amount` of application servers to communicate the same data across all clients? Essentially, we need a method that allows application servers to communicate data to one another that then gets sent to their respective clients.

Introducing `Redis`, a fast, in-memory dictionary (key-value) data store. `Redis` stands for **Re**mote **Di**ctionary **S**erver and is primarily used as a database, cache, and message broker. For our use case, we only use it as a message broker, allowing us to broker messages between application servers.

Learn more about `Redis` [here](https://redis.io/topics/introduction).

## Approach

One of the main reasons why we decided to choose `Redis` was the easy integration of [`socket.io-redis`](https://github.com/socketio/socket.io-redis). `socket.io-redis` offers [`pub/sub`](https://redis.io/topics/pubsub) functionality between application servers and a `Redis` instance that allows one application server to channel data through `Redis` to other servers. Thereby solving our horizontal distribution dilemma.  

To use `Redis` on `Oracle Cloud Infrastructure` you need to start a `Redis` instance. We followed this [`tutorial`](https://blogs.oracle.com/cloud-infrastructure/deploying,-securing,-and-scaling-redis-on-oracle-cloud-infrastructure) made by Oracle and it was pretty straightforward to configure. 

Using `socket.io-redis` is quite simple and requires very little work if you have existing `socket.io` implementation. 

Simply add the following and configure `Redis` properly and watch the pub/sub magic take over.

```js
// Existing socket.io requirements
const port = 3000;
const app = express();
const server = http.createServer(app);
const io = socketIo(server);

// Enable Redis requirements
var redis = require('socket.io-redis');
io.adapter(redis({host: process.env.REDIS_HOST, port: process.env.REDIS_PORT, auth_pass: process.env.REDIS_PWD}))
```

## Notes

While we could have used `Redis` as our database as well because our schema is essentially structured as a `key-value` system, the additional optimization to allow for using `Redis` with PostgreSQL already configured just didn't seem worth it. However, if we were to start from scratch, it could be advantageous to start by utilizing `Redis` for both data storage and message brokerage. 