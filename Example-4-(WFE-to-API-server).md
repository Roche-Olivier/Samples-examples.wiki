[Back to the home page...](https://github.com/Roche-Olivier/Examples/wiki)

Firstly we need to initialize the project.

Create a main application directory

Run the following command on the command line in the main application directory
`> npm init`

You will be prompted on the command line to confirm your input , type "yes"
```
{
  "name": "basicinteract",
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
  "name": "basicinteract",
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
  "name": "basicinteract",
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
 
app.listen(3102)
```

Save the file and run the application.

Run the application in the main application directory with the following command  : 

`> npm start`

The console output will still be 'hello world' but the application does not end , it sits in a wait status listening on port 3102 for any http traffic.

Open your browser and navigate to the following page: http://localhost:3102/

The page will return 'hello world' as well , and that's the express server handling that.

Now that we have the basic express server set up lets set up some interaction with the api site.

In your index.js file add the following line at the top

`process.env.API_URI = 'http://localhost:3101'`

We will use this as a static value that we can append API versions and endpoints to.
Now that we have the url of the api , lets add a page that the site will open in stead of just sending a response.

Lets create a folder structure that the pages will reside in.

Under the main application folder create a folder called `content`
Under the `content` folder create the following folders, `css`, `images`, `js`, `pages`

In your `pages` folder, create a new file called `index.html`


We have the index file now but there is nothing in it , we can leave that for now , lets update the index.js file to be able to view this new file we created.

We need to add a couple of packages to view html pages. The first one is `path`

In the command line under your main application folder type in the following command

`> npm install path`

We now have path to work with , and this will allow us to reach the index.html file.


Update your index.js file as follows:
```
process.env.API_URI = 'http://localhost:3101'

console.log("hello world")
const express = require('express')
const path = require('path')
const app = express()

app.get('/', function (req, res) {
  res.send('Hello World')
})
 
app.get('/api-interact/', function (req, res) { res.sendFile(path.join(__dirname + '/content/pages/index.html')); });

app.listen(3102)
```

We have added the path package and can ow use it to view the page.

Open your `index.html` page and update it as follows:
```
<html>

<head>
</head>

<body>
    body of the page
</body>

</html>
```

We can now save all the open files and run the application again.
Try the following url in your browser

`> http://localhost:3102/api-interact`

You will now see the 'body of the page' message on the screen, and 

`> http://localhost:3102/`

will show your hello world message.


To call the API from this web site we would need use an ajax call. Create a file called `app_base.js` in the `js` folder.

Add the following code to the file:

```

var ajax_calls = {
    get: function (context, onDoneFunction, url, token, params, callbackData, additionalHeaders) {
        return ajax_base.call('GET', context, onDoneFunction, url, token, params, callbackData, additionalHeaders);
    },

    post: function (context, onDoneFunction, url, token, params, callbackData, additionalHeaders) {
        return ajax_base.call('POST', context, onDoneFunction, url, token, params, callbackData, additionalHeaders);
    },

    put: function (context, onDoneFunction, url, token, params, callbackData, additionalHeaders) {
        return ajax_base.call('PUT', context, onDoneFunction, url, token, params, callbackData, additionalHeaders);
    },

    delete: function (context, onDoneFunction, url, token, params, callbackData, additionalHeaders) {
        return ajax_base.call('DELETE', context, onDoneFunction, url, token, params, callbackData, additionalHeaders);
    },
}
var ajax_base = {
    call: function (method, context, onDoneFunction, url, token, params, callbackData, additionalHeaders, asyncMethod) {
        var returnData = new ajax_obj._ajax_data();
        returnData.callbackData = callbackData;

        var requestHeaders = (token) ? {
            Authorization: "Bearer " + token
        } : {};

        if ((additionalHeaders !== undefined) && (additionalHeaders !== null)) {
            $.each(additionalHeaders, function (index, headerItem) {
                for (var attribName in headerItem) {
                    requestHeaders[attribName] = headerItem[attribName];
                }
            });
        }
        return $.ajax({
            async: true,
            type: method,
            url: url,
            headers: requestHeaders,
            contentType: 'application/json; charset=utf-8',
            context: context,
            crossDomain : true,
            cache: false,
            data: params,
            xhrFields: {
                withCredentials: true
            },
            success: function (data) {
                returnData.success = true;
                returnData.errorMessage = data.errorMessage;
                returnData.data = data;
                returnData.additionalInfo = data.additionalInfo;
                onDoneFunction.call(context, returnData);
            },
            error: function (jqXhr, textStatus, errorThrown) {
                var success = false;
                var errorcode = "-1";
                var errormessage = textStatus;
                var errorItem = null;
                if (jqXhr.responseJSON) {
                    var error = jqXhr.responseJSON.error;
                    errorcode = jqXhr.responseJSON.httpStatusCode;
                    if (error != null) {
                        errormessage =  error.message;
                        errorItem = error;
                    }
                }
                returnData.success = success;
                returnData.error = errorItem;
                returnData.errorCode = errorcode;
                returnData.errorMessage = errormessage;
                onDoneFunction.call(context, returnData);
            }
        });
    }
}
var ajax_obj = {
    _ajax_data: function () {
        var success = false;
        var httpStatusCode = 0;
        var errorMessage = "";
        var data = {};
        var count = 0;
        var additionalInfo = "";
        var callbackData = null;
    },
}

```

This will handle the ajax calls.
Now add jquery to the page header and the  `app_base.js` file you have just created

Your header in the page should look like this :
```
<head>
    <script src="https://code.jquery.com/jquery-3.4.1.min.js"
        integrity="sha256-CSXorXvZcTkaix6Yvo6HppcZGetbYMGWSFlBw8HfCJo=" crossorigin="anonymous"></script>
    <script type="text/javascript" src="/js/app_base.js"></script>
</head>
```


in the body of the page we would like to add a cal now to the API.
This is accomplished by calling the ajax caller and passing the url you would like to call

Your script part of the body should look like this now 
```
    <script>
        var url = 'http://localhost:3101/ex1/api/v1/item/'
        ajax_calls.get(this, callresults, url, null, null, null, null)
        function callresults(results) {
            console.log(results)
            alert('done')
        }
    </script>
```
 
To access the js files in the relevant folder you need to specify to the server what the path is.
Edit your `index.js` file to include the following paths 
```
app.use('/css/', express.static(path.join(__dirname, '/content/css')));
app.use('/images/', express.static(path.join(__dirname, '/content/images')));
app.use('/js/', express.static(path.join(__dirname, '/content/js')));
```
Save all the files and run the application.


You will see an error in the dev tools on the page , and it reads like this :
> Access to XMLHttpRequest at 'http://localhost:3101/ex1/api/v1/item/?_=1561214103274' from origin 'http://localhost:3102' has been blocked by CORS policy: Response to preflight request doesn't pass access control check: No 'Access-Control-Allow-Origin' header is present on the requested resource

This means the API site does not have CORS enabled.

We will work with cord in the next lesson on enabling cross domain calls with WFE and API sites.









***














[Back to the home page...](https://github.com/Roche-Olivier/Examples/wiki)
