*note: replace my-namespace with your controller's name*

**In your back-end Controller**
```javascript
var io = app.socketIo.of('/my-namespace');
io.on('connection', function(socket){
   socket.emit("tada", "hello");
   var i = 0;
   socket.on("clientEVENT", function(msg){
      console.log(msg);
      socket.emit("tada", "hello " + i);
      i += 1;
   });
});
```

**In your front-end AngularApp**
```javascript
var socket = io('/my-namespace');
socket.on("tada", function(msg){
  console.log(msg);
  socket.emit("clientEVENT", "hey there")
});
```


**Socket.io Reference:**

*Server API:* [http://socket.io/docs/server-api/]

*Client API:* [http://socket.io/docs/client-api/]

