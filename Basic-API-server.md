[Back to the home page...](HTTP://github.com/Roche-Olivier/Examples/wiki)


**Use the WFE template for a quick start to your API site**

> <a href="https://github.com/Roche-Olivier/Examples/tree/master/Examples/Node/_5_web_server__wfe_template"><b>WFE template</b></span></a> 

After you have the files locally ,navigate you this application root directory and open a prompt.<br>
You can run the following command to install all the packages in the package.json file<br>

`> npm install`

***


**Creating a folder structure for a API application**

Create a folder structure that looks like this under your main application folder.<br>
``` 
+-- application_folder
|   +-- api
|      +-- bll
|         +-- app_bll.js
|      +-- controllers
|         +-- app_controller.js
|      +-- infrastructure
|         +-- httphandler.js
|      +-- routes
|         +-- app_route.js
|   +-- content
|      +-- css
|         +-- app_base.css
|         +-- bootstrap.min.css
|      +-- images
|      +-- js
|         +-- pages
|            +-- app_intialize.js
|         +-- app_base.js
|         +-- bootstrap.min.js
|         +-- jquery-3.4.1.min.js
|         +-- knockout-min.js
|         +-- moment.min.js
|      +-- pages
|         +-- index.html
|   +-- node_modules
|   +-- swagger
|      +-- swagger.json
|   +-- index.js
|   +-- package-lock.json
|   +-- package.json
|   +-- README.md
```

> Create the files and the folders , some of the files and folders will be used in the later tutorial, but while we are here lets do it, then its done.

**Setting up the server to find the HTML pages**

For an API site we would at least have a nice front end and a navigator to show the swagger end points.

Change your `index.html` file to look like this.
```
<html>

<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Hello world</title>
    <script type="text/javascript" src="/js/jquery-3.4.1.min.js"></script>
    <link rel="stylesheet" href="/css/bootstrap.min.css">
    <script type="text/javascript" src="/js/bootstrap.min.js"></script>
    <script type="text/javascript" src="/js/knockout-min.js"></script>
    <script type="text/javascript" src="/js/moment.min.js"></script>
    <script type="text/javascript" src="/js/app_base.js"></script>
    <link rel="stylesheet" href="/css/app_base.css">
    <script type="text/javascript" src="/js/pages/app_intialize.js"></script>

</head>

<body>
    <div class="container">
        <nav class="navbar navbar-expand-lg navbar-light bg-light">
            <a class="navbar-brand" href="/pages/index.html">Home</a>
            <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNav"
                aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav">
                    <li class="nav-item">
                        <a class="nav-link" href="/swagger">Open API documentation</a>
                    </li>
                </ul>
            </div>
        </nav>
    </div>
    <div class="container">
        <div class="card">
            <div class="card-body">
                <h5 class="card-title">Welcome to the API site </h5>
                <p class="card-text">
                    <div class="jumbotron">
                        API - template<br>
                    </div>
                </p>
            </div>
        </div>
    </div>
</body>

</html>
```

This will be our main page that shows this is an API site , but has a nice front end so you don't just hit a blank page site.


**Adding routes to your API**

Open the `index.html` file under the pages folder and add the following code to the page.<br>
```
asdasdasdasd
```













Save the files and run the application.

[How to run...](HTTP://github.com/Roche-Olivier/Examples/wiki/Running-a-node-project)

Open your browser and navigate to the following page: HTTP://localhost:3100/


[Back to the home page...](HTTP://github.com/Roche-Olivier/Examples/wiki)
