`Agora 0.5` originally had a RESTful API implementation. We decided to pivot towards a WebSocket implementation to achieve real-time collaboration with other users. We used [`socket.io`](https://socket.io/docs/) as our library for client-to-server and server-to-client connections. Using web sockets, we are able to utilize a bidirectional, event-driven, real-time communication protocol between clients and server nodes for better functionality. 

## Approach

WebSocket's function based on events: listening for events, and emitting events. For example, when a client connects to one of the servers, the client emits an event called "connection" that the server receives as operates upon. 

```ts
const socketIo = require("socket.io");
const http = require("http");
const server = http.createServer(app);
const io = socketIo(server);

io.on("connection", (socket) => {
  ...
});
```

The parameter `socket` is obtained from the client and is the socket connection between the client and the server. From here we can define operations to occur on events specific to each client/server connection. For example, when a client connects to the server, it receives a "handshake" and an "init" payload to update the client with the canvas data.

As the client interacts with the canvas, "updates" will get pushed to the server. 

```ts
io.on("connection", (socket) => {
  ...
  socket.on("update", (data) => {
    db.queueData(...)
  }
  ...  
});
```

The "update" event triggers the data generated from the client to be queued into the database. After the database obtains the data, the socket will broadcast an event called "stroke" that notifies all other clients that are connected to the server. 

```ts
socket.broadcast.emit('stroke', data);
```

The value proposition of using WebSocket is the ability for realtime collaboration, a feature that is core to `Agora`. 

## Notes

`Socket.io` also has some really neat interaction between application servers. Specifically, we utilized [`socket.io-redis`](https://github.com/socketio/socket.io-redis) to allow application servers to communicate through a centralized instance.  

Essentially, `socket.io-redis` allows for super easy integration of a pub/sub interaction between applications servers, allowing for horizontal scalability. How would two application servers get updates from the others' clients? `socket.io-redis` allows your broadcasting to also be sent to a centralized `redis` instance the then routes it to the other application servers. See our wiki page on `redis` [here](https://github.com/UCLA-Creative-Labs/agora-ouranos/wiki/Horizontal-Scalability-(Redis)). 