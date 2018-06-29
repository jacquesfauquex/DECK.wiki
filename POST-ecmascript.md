# POST ecmascript

Ecmascript (javascript) has become a real deal server side since the creation of the non-blocking I/O node.js. Indeed it became posible to write a complete http server written in ecmascript.

JBoss Wildfly and other http servers written in java and other lenguajes are also capable of interpreting and running functions written in ecmascript server-side.

It becomes posible therefore to POST an ecmascript and have it executed on the server in order to create the response body to be received by the client.

## node.js example

### server-side
```
app.post('/post', function(req, res){ 
    var proceso = _eval(req.rawBody,"","",true);  
    res.set('Content-Type', 'application/json');
   res.send(proceso.body); 
});
```

(this example can be improved with obtaining the headers of the request)

eval is the function which executes the ecmascript. eval() is a basic function of javascript. It has been adapted to node.js [[eval]](https://www.npmjs.com/package/eval). It is necessary to install it and require it:

```
npm install eval
var _eval = require('eval')
```

### client side
For this example we will use QIDO-RS to a dcm4chee-arc DICOMweb server accesible from the node.js server.

The client POSTs the following ecmascript: 
```
app.get('/get', function(req, res){
    var options = {
        url: 'http://127.0.0.1:8080/dcm4chee-arc/aets/DCM4CHEE/rs/studies',
        headers: {
            'Content-type': 'application/json'
        }
    };
    request(options, function(error, response, body){
        if (!error && response.statusCode == 200) {
            res.set('Content-Type', 'application/json');
            res.send(body);      
        }
    });
});
```

and as a response obtains the list of studies found in dcm4chee-arc.

##  Evaluation
This is very powerfull and might be a serious security risks. This kind of functionality should be inlined after a WAF (Web Access Firewall) which can evaluate the script submitted and a PEP (Policy Enforcement Point) which limits the sphere of resources accesible.

But on the other hand this offers extreme versality and excellent speed of operations (since the script is executed from the cloud where the PACS resides).