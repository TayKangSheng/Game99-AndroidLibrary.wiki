```javascript   
var fs = require('fs');
var mod = require('./mymod.js'); 
```
**Make it Modular**
<br> in module to be imported
```javascript
module.exports = function(){};
```
**callback functions**
```javascript
fs.readFile('filename', function(error, data){});
```
We add a callback function because I/O takes a lot of time. This function returns a *buffer*. We can use 
`data.toString();` to transform it.
<br> 
**command line**<br>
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