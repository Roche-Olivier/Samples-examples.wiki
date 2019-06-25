[Back to the home page...](HTTP://github.com/Roche-Olivier/Examples/wiki)


**Use the WFE template for a quick start to your API site**

> <a href="https://github.com/Roche-Olivier/Examples/tree/master/Examples/Node/_5_web_server__wfe_template"><b>WFE template</b></span></a> 

After you have the files locally, navigate you this application root directory and open a prompt.<br>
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

If you started with the WFE template you will only need to add the `api` and `swagger` folder part

We do this to keep the web pages that is served , away from the routes of the API , and the server away from both. This splits the application in functional parts for the application that is grouped together.

We now have a structure for an API site with a UI to greet the developer when they access the API site.

[Back to the home page...](HTTP://github.com/Roche-Olivier/Examples/wiki)


