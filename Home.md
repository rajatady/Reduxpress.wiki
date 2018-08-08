### Welcome to the Reduxpress wiki!

Reduxpress is a utility framework built on top of expressJS to provide single line implementations for commonly used tasks.

***

It provides the following functionality 
* Request Validation
* Formatted Console Logs
* Authentication
* Response Handling
* Error Handling
* Object Logging in File or DB

### Example Usage
1. Install the reduxpress module
* `npm i reduxpress --save`

2. Configure the module before the endpoints
```javascript
// server.js

import reduxpress from 'reduxpress'
// var reduxpress = require('reduxpress')
import api from './api';
// var api = require('./api');

...

reduxpress.setOptions({
    saveTrace : true 
    // default - false | Flag to save the data generated with each request,
    secret : '<YOUR JWT SECRET HERE>'
})

...
```

3. Mount the object as a middleware before the endpoints you want to have reduxpress included in

```javascript
// server.js

... 
app.use(reduxpress.mount);
// OR app.use('/api', reduxpress.mount);

...

app.post('/api', api);

...

```

4. Access the redux object from the request object directly. Each redux object is unique and is saved separately for all the incoming requests

```javascript
// api.js

module.exports = function(request, response) {
    var redux = request.redux;
 
    redux
         .bodyValidator(response, ['name', '^email'])
         .then(function(body) {
            // body should now contain name property and an optional email 
            redux.sendSuccess(response, body, 'body');
         })
         .catch(function(err) {
            // if the name property is not present in the body of the request, an error will be thrown 
            redux.sendError(response, err);
         })
}

``` 



