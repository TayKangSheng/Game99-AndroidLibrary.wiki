```javascript   
var fs = require('fs');
var mod = require('./mymod.js'); 
```
**Making it Modular**
<br> in module to be imported
```javascript
module.exports = function(){};
```
**Using callback functions**
```javascript
fs.readFile('filename', function(error, data){});
```
We add a callback function because I/O takes a lot of time. This function returns a *buffer*. We can use 
`data.toString();` to transform it.
<br> 
**Using command line**<br>
`process.argv[2]` *first argument in command line*

**Using filter**
```javascript
list = list.filter(function (file) {
     return path.extname(file) === '.' + filterStr
     });
```
**Using bl(buffer list)**
```javascript
var http = require('http');
var bl = require('bl');

    http.get(process.argv[2], function (response) {
      response.pipe(bl(function (err, data) {
        if (err)
          return console.error(err);
        data = data.toString();
        console.log(data.length);
        console.log(data);
      }));
    });
```
**Generic tcp servers**
```javascript
var net = require('net');
net.createServer(function(socket){
   socket.write('hi I speak TCP');
   socket.end();
}).listen(4000);
```
**Using http server to read and write**
```javascript
var http = require('http');
var fs = require('fs');
http.createServer( function(req, res){
   //req and res are both streams;
   res.writeHead(200, {"content-type", "text/plain"});
   fs.createReadStream(process.arg[3]).pipe(res);
}).listen(3000);
```
**Using Date object**
```Javascript
var date = new Date();
date.getFullYear(); 
date.getMonth();
```