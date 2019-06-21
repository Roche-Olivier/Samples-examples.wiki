[Back to the home page...](https://github.com/Roche-Olivier/Examples/wiki)

This part is how i like to set up my directory structure for an application.

We would not like to have hundreds of files in the root directory, so lets create a directory structure where we can group things together.

The html is the first glaring item we would like to get into a separate directory. This represents the client side of things.

Create a `src` directory under your application directory. Then create a sub directory under `src` called `content`.

We have created an area for all the pages and their content.

Now lets create all the parts within the `content` folder.
Create the following folders under `content`  : `css`, `images`, `js`, `pages`


All ready to go , all that we need to do now is add the `index.html` to the `pages` directory.To do this cut the `index.html` from the main application directory and paste it into the `pages` sub directory.


We have effectively broken our application now , and need to correct the folder structure.
When we work with the folder structure we need a new module of node called `path`.
Open your command prompt to the main application directory and type the following command:

`> npm install path`

This will install path under your `node-modules` and we can use it in the code.
Note:
Your package.json file has been updated to look like this:
``` 
 "dependencies": {
    "electron": "^5.0.4",
    "path": "^0.12.7"
  }
```

Open you `main.js` file and add the following to the top:
``` 
const path = require('path')
```
We need to change the path of the window that needs to be loaded , and this gets done by changing the `win.loadFile` command.
``` 
win.loadFile(path.join(__dirname + './content/pages/index.html'))
```

Change the event listener to be able to call a function in another directory 
``` 
app.on('ready', () => {
  createWindow()
})
```
Your main.js file should look like this now 
``` 
const { app, BrowserWindow } = require('electron')
const path = require('path')

function createWindow () {
  // Create the browser window.
  let win = new BrowserWindow({
    width: 800,
    height: 600,
    webPreferences: {
      nodeIntegration: true
    }
  })

  // and load the index.html of the app.
  win.loadFile(path.join(__dirname + './content/pages/index.html'))
}

app.on('ready', () => {
  createWindow()
})

```



















***





Create an application folder.

Change your directory to the newly created folder.
Initialize the application with the following command:

`> npm init`

Complete all the relevant fields , and make the entry point 'main.js'
Now that the application is initialized , you can start to add the packages we are going to use.

This is an electron example so we would have to install electron.
Use the following command in the directory you are in.

`> npm install electron`

Electron gets installed into your application and you now have a `node_modules` folder in your application.
Remember to omit this from check-ins.

> Electron apps are developed in JavaScript using the same principles and methods found in Node.js development. All APIs and features found in Electron are accessible through the `electron` module, which can be required like any other Node.js module:


Create a file with the name `main.js` in your application root folder.

Start the application by adding the electron module to the `main.js` file

`const electron = require('electron')`

> The electron module exposes features in namespaces. As examples, the lifecycle of the application is managed through electron.app, windows can be created using the electron.BrowserWindow class. A simple main.js file might wait for the application to be ready and open a window:

Below is the simple example to just open a window.
Edit your `main.js` file to look like this:

``` 
 const { app, BrowserWindow } = require('electron')

 function createWindow () {
   // Create the browser window.
   let win = new BrowserWindow({
     width: 800,
     height: 600,
     webPreferences: {
       nodeIntegration: true
     }
   })

   // and load the index.html of the app.
   win.loadFile('index.html')
 }

app.on('ready', createWindow)
```

Create a new file called `index.html` in the application root folder.

Edit your `index.html` file to look like this:

``` 
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <title>Hello World!</title>
  </head>
  <body>
    <h1>Hello World!</h1>
    We are using node <script>document.write(process.versions.node)</script>,
    Chrome <script>document.write(process.versions.chrome)</script>,
    and Electron <script>document.write(process.versions.electron)</script>.
  </body>
</html>
```

Create a `README.md` file to detail you application.
Read-me files are normally done in mark down

For example:
``` 
# Electron example 1  - A very basic application

[Consult the wiki for more info.](https://github.com/Roche-Olivier/Examples/wiki/Electron-example-1)

```


Your folder structure should look like this now:
``` 
+-- application_folder
|   +-- node_modules
|   +-- index.html
|   +-- main.js
|   +-- package-lock.json
|   +-- README.md
```

Edit your `package.json` file , and add the `start` command to the `scripts` item for example:
``` 
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "electron ."
  },
```

Save all the files and open your command prompt in your application folder.
Run the following command :

`> npm start `

Your application will start and open an electron window that looks like this:

![applicaiton_image](https://github.com/Roche-Olivier/Examples/blob/master/Images/ex1_electron_screen.png "Application screen")

[Back to the home page...](https://github.com/Roche-Olivier/Examples/wiki)
