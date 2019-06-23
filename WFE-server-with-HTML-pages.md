[Back to the home page...](HTTP://github.com/Roche-Olivier/Examples/wiki)

**Initialize the application**

Initialize your application with the relevant info.<br>
[How to initialize...](HTTP://github.com/Roche-Olivier/Examples/wiki/Initializing-a-node-project)

**Add a web server to the application**

Add a `express` web server to your application <br>
[How to add express...](https://github.com/Roche-Olivier/Examples/wiki/Basic-WFE-server)


**Adding 'path'**

We need to add the `path` package to be able to navigate the folders.

For the NPM package details you can visit the site:

> https://www.npmjs.com/package/path

In the project root folder run the following command :

`> npm install path`

We now have the path package to work with in our application. Lets create the folder structure next to keep the server separate from the client code.


**Creating a folder structure for a WFE application**

Create a folder structure that looks like this under your main application folder.<br>
``` 
+-- application_folder
|   +-- content
|      +-- content
|         +-- css
|         +-- images
|         +-- js
|            +-- app_base.js
|         +-- pages
|            +-- index.html
|   +-- node_modules
|   +-- index.js
|   +-- package-lock.json
|   +-- package.json
|   +-- README.md
```

> Create the files and the folders , some of the files and folders will be there already


**Setting up the server to find the HTML pages**

Change your index.js file to look like this.
```
const express = require('express')
const path = require('path')
const app = express()

app.use('/css/', express.static(path.join(__dirname, '/content/css')));
app.use('/images/', express.static(path.join(__dirname, '/content/images')));
app.use('/js/', express.static(path.join(__dirname, '/content/js')));

app.get('/', function (req, res) { res.sendFile(path.join(__dirname + '/content/pages/index.html')); });
app.get('/home/', function (req, res) { res.sendFile(path.join(__dirname + '/content/pages/index.html')); });

app.listen(3100)
```

This shows the express server where all the files is that you will need to render the web page.

**Adding content to the HTML page**


[Back to the home page...](HTTP://github.com/Roche-Olivier/Examples/wiki)
