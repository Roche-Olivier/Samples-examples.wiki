[Back to the home page...](https://github.com/Roche-Olivier/Examples/wiki)

Firstly we need to initialize the project.

Create a main application directory

Run the following command on the command line in the main application directory
`> npm init`

You will be prompted on the command line to confirm your input , type "yes"
```
{
  "name": "basicapi",
  "version": "1.0.0",
  "description": "[Examples wiki...](https://github.com/Roche-Olivier/Examples/wiki)",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC"
}


Is this ok? (yes) yes
```
This will initialize your project and create a `package.json` file

Your `package.json` file will look like this now:
```
{
  "name": "basicapi",
  "version": "1.0.0",
  "description": "[Examples wiki...](https://github.com/Roche-Olivier/Examples/wiki)",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC"
}
```

Add an `index.js` file to your main application directory.
Add the following code the the `index.js` file:
```
console.log("hello world")
```

The only thing left to do is add a start command to the  `package.json` file like this:
```
{
  "name": "basicwfe",
  "version": "1.0.0",
  "description": "[Examples wiki...](https://github.com/Roche-Olivier/Examples/wiki)",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "node index.js"
  },
  "author": "",
  "license": "ISC"
}

```

You can now type the command:
 
`> npm start`

on the command line in your main application directory.

This will show 'hello world' on the output and then end the application.


Now that we have a working node application , we can start adding more packages to the application to make it the application type we desire. We will be creating a web application , so we need a web server to handle http request.

For the web server we will use express.
For the npm package details you can visit the site @

`> https://www.npmjs.com/package/express`


In the main application directory run the following command  : 

`> npm install express`

This will install the express package so we can use it.


Open your `index.js` file and change the code to be the following:
```
const express = require('express')
const app = express()
 
app.get('/', function (req, res) {
  res.send('Hello World')
})
 
app.listen(3101)
```

Save the file and run the application.

Run the application in the main application directory with the following command  : 

`> npm start`

The console output will still be 'hello world' but the application does not end , it sits in a wait status listening on port 3100 for any http traffic.

Open your browser and navigate to the following page: http://localhost:3101/

The page will return 'hello world' as well , and that's the express server handling that.

Now that we have the basic express server set up lets set up some routing.

Create a `api` folder under your main application folder. 
Then the following folders under the `api` folder  `infrastructure`, `routes`, `controllers` and `bll`. These folders will be used to abstract the layers from each other to keep the code clear and legible

Now that we have the folder structure , we can start assembling the api parts.

Firstly create a route in the index.js file like this :
```
var api_routes = require('./api/routes/api_routes');
api_routes(app);
```
This specifies that there will be a file called `api_routes` under the `api/routes` directory.
Create this file now.


In the routes file `api_routes.js` add the following code:
```
var controller = require('../controllers/api_controller');
module.exports = function (webserver) {
    webserver.route('/ex1/api/v1/item')
        .post(controller.create_a__item)
        .get(controller.read_all__item);
    webserver.route('/ex1/api/v1/item/:id')
        .get(controller.read_a__item)
        .put(controller.update_a__item)
        .delete(controller.delete_a__item);
};
```

This specifies that there is a controller file under the api/controllers directory
Create this file now.

In the api_controller.js file add the following code:
```
var bll = require('../bll/api_bll');
var _httpresultwrapper = require('../infrastructure/httphandler');

exports.create_a__item = function (req, res) {
    bll.create_a__item(req, function (jsonResult, haserror, code) {
        _httpresultwrapper(res, jsonResult, haserror, code);
    });
};

exports.read_all__item = function (req, res) {
    bll.read_all__item(req, function (jsonResult, haserror, code) {
        _httpresultwrapper(res, jsonResult, haserror, code);
    });
};

exports.read_a__item = function (req, res) {
    bll.read_a__item(req, function (jsonResult, haserror, code) {
        _httpresultwrapper(res, jsonResult, haserror, code);
    });
};

exports.update_a__item = function (req, res) {
    bll.update_a__item(req, function (jsonResult, haserror, code) {
        _httpresultwrapper(res, jsonResult, haserror, code);
    });
};

exports.delete_a__item = function (req, res) {
    bll.delete_a__item(req, function (jsonResult, haserror, code) {
        _httpresultwrapper(res, jsonResult, haserror, code);
    });
};
```

We refer to 2 files this file, the `api_bll.js` file and the `httphandler.js` file.
Create the  `httphandler.js` file under the `infrastructure` folder, this will handle all outgoing requests to format it in a specific way.

Add the following code to the  `httphandler.js` file 
```
module.exports = function (res,jsonResult, haserror, code) {
    if (haserror) { 
        res.status(code).type('application/json').json({success: false, httpStatusCode: code, error: { message: jsonResult }});
    } else {
        res.status(code).type('application/json').json({success: true, httpStatusCode: code, data: jsonResult });
    }
}

```


Create a file called `api_bll.js` under the api/bll directory.
Add the following code to the `api_bll.js` file:
```

exports.create_a__item = function (req, callback) {
    callback("create new item", false, 201)
};

exports.read_all__item = function (req, callback) {
    callback("read all item", false, 200)
};

exports.read_a__item = function (req, callback) {
    callback("read an item", false, 200)
};

exports.update_a__item = function (req, callback) {
    callback("update an item", false, 200)
};

exports.delete_a__item = function (req, callback) {
    callback("delete an item", false, 204)
};
```

We now have a fully functional API set , lets see how this works...

Run the application in the main application directory with the following command  : 

`> npm start`

The console output will still be 'hello world' but the application does not end , it sits in a wait status listening on port 3101 for any http traffic.
When opening the site on that port you still see the hello world message , so you ask what happened to my API ?

Well you have defined the routes in your api_route.js file , and they then point to the controller methods , that in return calls the bll methods and return a value that  is then wrapped in a standard way.

So try the following url in your browser

`> http://localhost:3101/ex1/api/v1/item`

This will return a json object for some application to consume.
> {"success":true,"httpStatusCode":200,"data":"read all item"}

[Back to the home page...](https://github.com/Roche-Olivier/Examples/wiki)
