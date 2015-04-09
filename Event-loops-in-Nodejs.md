By zk
<br>Nodejs is single-threaded and event-based. 
<br> Javascript Runtime only keeps one thread for you:
<br> if you call sleep, the server will stop.
<br> However everything in the background runs in parallel
<br>**Asynchronous I/O:**<br>
Usually things that have to talk to hard drives or networks will be asynchronous. If they just have to access things in memory or do some work on the CPU they will be synchronous. The reason for this is that I/O is reallyyy reallyyy sloowwww. A ballpark figure would be that talking to a hard drive is about 100,000 times slower than talking to memory (e.g. RAM).
<br>When we run this program all of the functions are immediately defined, but they don't all execute immediately. This is a fundamental thing to understand about async programming. When addOne is called it kicks off a readFile and then moves on to the next thing that is ready to execute. If there is nothing to execute node will either wait for pending fs/network operations to finish or it will stop running and exit to the command line.
<br>put everything in a callback function 
<br>At an I/O call, your code saves the callback and returns control to the node.js runtime environment. The callback will be called later when the data actually is available.

An event loop is "an entity that handles and processes external events and converts them into callback invocations". 