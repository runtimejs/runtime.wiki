API docs
=============


`runtime` object is the main entry point to the system API. It's exported from the `runtimejs` package:

```js
var runtime = require('runtimejs');
```


net.TCPSocket
------

Provides raw TCP protocol connection socket.

### constructor()

Create new socket object in the closed state.

```js
var socket = new runtime.net.TCPSocket();
```

### open(string ip, number port)

Open socket and connect to TCP server using `ip` address and `port`.

Argument | Type | Description
--- | --- | ---
ip | string | Server IP address to connect to.
port | number | TCP server port.

```js
socket.open('127.0.0.1', 8080);
```

### send(Uint8Array buffer)

Push data buffer into socket transmit queue. This does not copy data, buffer will be sent directly to network interface, data modifications made after `send()` call may affect transmitted data.

Argument | Type | Description
--- | --- | ---
buffer | Uint8Array | Buffer to send.
return | bool | Hint to the caller that transmit queue is full.

```js
socket.send(new Uint8Array([1, 2, 3]));
```

### halfclose()

Send stream ended notification (FIN packet), but keep receiving new data.

```js
socket.halfclose();
```

### close()

Close the socket, stop transmitting and receiving new data.

```js
socket.close();
```

### onopen = function()

Handler for socket opened (connection) event.

```js
socket.onopen = function() {
  console.log('connected');
};
socket.open('127.0.0.1', 8080);
```

### ondata = function(buffer)

Handler for received data events.

```js
socket.ondata = function(buffer) {
  console.log('new data', buffer);
};
```

### onend = function()

Handler for `halfclose()` event from the other end (received FIN packet).

```js
socket.onend = function() {
  console.log('received all data');
};
```

### onclose = function()

Handler for socket closed event.

```js
socket.onclose = function() {
  console.log('socket closed');
};
```

net.UDPSocket
------

Provides raw UDP datagram protocol socket.

### constructor()

Create new datagram socket object.

```js
var socket = new runtime.net.UDPSocket();
```

### bind(number port)

Bind socket to UDP port and start receiving data.

Argument | Type | Description
--- | --- | ---
port | number | UDP port to bind to.

```js
socket.bind(5555);
```

### send(string ip, number port, Uint8Array buffer)

Send data to specified `ip` using `port`.

Argument | Type | Description
--- | --- | ---
ip | string | Server IP address to send buffer to.
port | number | UDP port.
buffer | Uint8Array | Buffer to send.

```js
socket.send('127.0.0.1', 4000, new Uint8Array([1, 2, 3]));
```