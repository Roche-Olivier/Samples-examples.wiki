[Back to the home page...](https://github.com/Roche-Olivier/Examples/wiki)

Firstly we need to create directory `renderer` with the following path `src > content > renderer`.

Create a file called `app_main_renderer.js` in the `renderer` directory, this file will be used in the `app_main.html` page. 
This is the reason for the rename of the index.html file in example 3

Your `app_main_renderer.js` file will look like this when we are finished. 
```
const { ipcRenderer } = require('electron')
console.log("renderer loaded")
document.addEventListener('readystatechange', event => {
    if (event.target.readyState === "interactive") {
        console.log("same as  document.addEventListener("DOMContentLoaded"...") 
        console.log("same as  jQuery.ready") 
        console.log("All HTML DOM elements are accessible");
    }
    if (event.target.readyState === "complete") {
        console.log("Now external resources are loaded too, like css,src etc... ");
        console.log("The current user is :" + process.env.USER)
        ipcRenderer.send('opened_main_page', 'User opened page, all content loaded.')
    }
});
```

Lets see how its broken down

The ipcRenderer process is needed to speak to the ipcMain process, so we add that to the file.
The console.log is just to demonstrate what happens at which part of the calls.
```
const { ipcRenderer } = require('electron')
console.log("renderer loaded")
```


This part is an event listener to check when the page is loaded. The method described above catches both the DOM ready and PAGE ready events.
```
const { ipcRenderer } = require('electron')
console.log("renderer loaded")
document.addEventListener('readystatechange', event => {
    if (event.target.readyState === "interactive") {
        ...
    }
    if (event.target.readyState === "complete") {
        ...
    }
});
```

To fire an event to the ipcMain process you call the `ipcRenderer.send` command.
The first parameter is the event name and the second part if the data
```
ipcRenderer.send('opened_main_page', 'User opened page, all content loaded.')
```





Your folder structure should look like this now:
``` 
+-- application_folder
|   +-- node_modules
|   +-- src
|      +-- content
|         +-- css
|         +-- images
|         +-- js
|         +-- pages
|            +-- app_main.html
|      +-- ipc
|         +-- _start.js
|         +-- ipc_main.js
|         +-- ipc_windows.js
|   +-- main.js
|   +-- package-lock.json
|   +-- package.json
|   +-- README.md
```


Save all the files and open your command prompt in your application folder.
Run the following command :

`> npm start `

Your application will start and open an electron window that looks like this:

![applicaiton_image](https://github.com/Roche-Olivier/Examples/blob/master/Images/ex1_electron_screen.png "Application screen")

[Back to the home page...](https://github.com/Roche-Olivier/Examples/wiki)
