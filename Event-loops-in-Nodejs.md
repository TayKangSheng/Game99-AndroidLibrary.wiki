By zk
<br>Nodejs is single-threaded and event-based. 
<br> Javascript Runtime only keeps one thread for you:
<br> if you call sleep, the server will stop.
<br> However everything in the background runs in parallel
<br>**Asynchronous I/O:**<br>
Usually things that have to talk to hard drives or networks will be asynchronous. If they just have to access things in memory or do some work on the CPU they will be synchronous. The reason for this is that I/O is reallyyy reallyyy sloowwww. A ballpark figure would be that talking to a hard drive is about 100,000 times slower than talking to memory (e.g. RAM).
<br>put everything in a callback function 
<br>At an I/O call, your code saves the callback and returns control to the node.js runtime environment. The callback will be called later when the data actually is available.

An event loop is "an entity that handles and processes external events and converts them into callback invocations". 