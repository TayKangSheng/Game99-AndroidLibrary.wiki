By zk
<br>Nodejs is single-threaded and event-based. 
<br> Javascript Runtime only keeps one thread for you:
<br> if you call sleep, the server will stop.
<br> However everything in the background runs in parallel
<br>Asynchronous I/O:
<br>put everything in a callback function 
<br>At an I/O call, your code saves the callback and returns control to the node.js runtime environment. The callback will be called later when the data actually is available.

An event loop is "an entity that handles and processes external events and converts them into callback invocations". 