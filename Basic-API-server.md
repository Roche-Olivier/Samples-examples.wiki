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

You will note that in the navbar we have added a new path `/swagger`<br>
Lets see how we are going to add a swagger document to the API site

**Adding swagger to your API**

Firstly we need to add swagger to our application so we can use the package.

In your application root folder type the following:

`> npm install swagger-ui-express`

Open the `swagger.json` file under the swagger folder and add the following code to the file.<br>
```
{
	"swagger": "2.0",
	"info": {
		"description": "",
		"version": "",
		"title": ""
	},
	"host": "",
	"basePath": "",
	"tags": [
		{
			"name": "Health",
			"description": "Ping servers etc , check basic system health."
		},{
			"name": "API heading",
			"description": "The API's will fall under this list."
		}
	],
	"schemes": [
		"http","https"
	],
	"paths": {
		"/items": {
			"post": {
				"tags": [
					"API heading"
				],
				"description": "Create a new item.",
				"parameters": [
					{
						"in": "body",
						"name": "body",
						"description": "Create a new item",
						"required": true,
						"schema": {
							"$ref": "#/definitions/item_model"
						}
					}
				],
				"responses": {
					"201": {
						"description": "Created"
					},
					"400": {
						"description": "Bad Request"
					},
					"503": {
						"description": "Service unavailable"
					}
				}
			},
			"get": {
				"tags": [
					"API heading"
				],
				"description": "Get all the items.",
				"parameters": [],
				"responses": {
					"200": {
						"description": "OK"
					},
					"400": {
						"description": "Bad Request"
					},
					"404": {
						"description": "No records"
					},
					"503": {
						"description": "Service unavailable"
					}
				}
			}
		},
		"/items/{id}": {
			"get": {
				"tags": [
					"API heading"
				],
				"description": "Get a specific item by it's id.",
				"parameters": [
					{
						"name": "id",
						"in": "path",
						"description": "Id to be fetched",
						"required": true,
						"type": "integer",
                        "format": "int32",
                        "example": 1
					}
				],
				"responses": {
					"200": {
						"description": "OK"
					},
					"400": {
						"description": "Bad Request"
					},
					"404": {
						"description": "No records"
					},
					"503": {
						"description": "Service unavailable"
					}
				}
			},
			"put": {
				"tags": [
					"API heading"
				],
				"description": "Update an item with the id supplied.",
				"parameters": [
					{
						"name": "id",
						"in": "path",
						"description": "Id of the item that needs to be edited",
						"required": true,
						"type": "integer",
						"format": "int32"
					},
					{
						"in": "body",
						"name": "body",
						"description": "Model for the update",
						"required": true,
						"schema": {
							"$ref": "#/definitions/item_model"
						}
					}
				],
				"responses": {
					"200": {
						"description": "OK"
					},
					"400": {
						"description": "Bad Request"
					},
					"503": {
						"description": "Service unavailable"
					}
				}
			},
			"delete": {
				"tags": [
					"API heading"
				],
				"description": "Delete an item.",
				"parameters": [
					{
						"name": "id",
						"in": "path",
						"description": "Id of the item that needs to be removed",
						"required": true,
						"type": "integer",
						"format": "int32",
						"example": 1
					}
				],
				"responses": {
					"204": {
						"description": "No content"
					},
					"400": {
						"description": "Bad Request"
					},
					"503": {
						"description": "Service unavailable"
					}
				}
			}
		}
	},
	"definitions": {
		"item_model": {
			"type": "object",
			"required": [
				"name",
				"description"
			],
			"properties": {
				"name": {
					"type": "string",
					"example": "jack"
				},
				"description": {
					"type": "string",
					"example": "jack description"
				}
			}
		}
    }
}
```

Now that you have added the swagger.json we need to add the swagger path to the server

Open the `index.js` file under the application root folder change the file to look like this.<br>
```
const express = require('./node_modules/express')
const path = require('path')
const app = express()

// SWAGGER
//-----------------------------------------------------------------------
process.env.SWAGGER_FILE='swagger.json'
process.env.SWAGGER_HOST='http://localhost:3100'
var pjson = require('./package.json');
const swaggerUi = require('swagger-ui-express');
const swaggerDocument = require('./swagger/' + process.env.SWAGGER_FILE);
var showExplorer = false;
var options = {
  validatorUrl: null
};
swaggerDocument.host = process.env.SWAGGER_HOST
swaggerDocument.info.version = pjson.version
swaggerDocument.info.description = pjson.name
swaggerDocument.info.title = pjson.description

swaggerDocument.basePath = '/api/v1/'
app.use('/swagger', swaggerUi.serve, swaggerUi.setup(swaggerDocument, showExplorer, options));
//-----------------------------------------------------------------------


app.use('/css/', express.static(path.join(__dirname, '/content/css')));
app.use('/images/', express.static(path.join(__dirname, '/content/images')));
app.use('/js/', express.static(path.join(__dirname, '/content/js')));
app.use('/pages/', express.static(path.join(__dirname, '/content/pages')));

app.get('/', function (req, res) { res.sendFile(path.join(__dirname + '/content/pages/index.html')); });
app.get('/home/', function (req, res) { res.sendFile(path.join(__dirname + '/content/pages/index.html')); });

app.listen(3100)
```











Save the files and run the application.

[How to run...](HTTP://github.com/Roche-Olivier/Examples/wiki/Running-a-node-project)

Open your browser and navigate to the following page: HTTP://localhost:3100/


[Back to the home page...](HTTP://github.com/Roche-Olivier/Examples/wiki)
