replace my-namespace with your controller's name
**Controller**
`var io = app.socketIo.of('/my-namespace');

 io.on('connection', function(socket){
   socket.emit("tada", "hello");
  
   var i = 0;

   socket.on("clientEVENT", function(msg){
     console.log(msg);
     socket.emit("tada", "hello " + i);
     i += 1;
   });
 });`

**AngularApp**
`var socket = io('/my-namespace');
 socket.on("tada", function(msg){
   console.log(msg);
   socket.emit("clientEVENT", "hey there")
 });`