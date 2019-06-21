[Back to the home page...](https://github.com/Roche-Olivier/Examples/wiki)

Firstly we need to create directory `renderer` under the `content` directory under `src`.

Create a file called `app_main_renderer.js` in the `renderer` directory, this file will be used in the `app_main.html` page. This is the reason for the rename of the index.html file in example 3

Add the following lines of code to your `app_main_renderer.js` file
```
const { ipcRenderer } = require('electron')
console.log("renderer loaded")
```
The ipc renderer is used to communicate back to the IPC main events and back.
So lets add an event to see how this works.

To fire an event to the IPC main controller you do the following :
```
ipcRenderer.send('opened_main_page', 'User opened page, all content loaded.')
```

Now add an event listener to the the `app_main_renderer.js` file, that listens when the page is fully loaded and then calls the ipcRenderer.send event.
Here is an example how to check if the page is fully loaded, or just the DOM.
```
document.addEventListener('readystatechange', event => {
    if (event.target.readyState === "interactive") {      
        // same as:  document.addEventListener("DOMContentLoaded"...   
        // same as  jQuery.ready
        console.log("All HTML DOM elements are accessible");
    }
    if (event.target.readyState === "complete") {
        console.log("Now external resources are loaded too, like css,src etc... ");
        console.log("The current user is :" + process.env.USER)
        ipcRenderer.send('opened_main_page', 'User opened page, all content loaded.')
    }
});
```

Your `app_main_renderer.js` file should look like this now 
```
const { ipcRenderer } = require('electron')
console.log("renderer loaded")
document.addEventListener('readystatechange', event => {
    if (event.target.readyState === "interactive") {      
        //same as:  document.addEventListener("DOMContentLoaded"...   
        // same as  jQuery.ready
        console.log("All HTML DOM elements are accessible");
    }
    if (event.target.readyState === "complete") {
        console.log("Now external resources are loaded too, like css,src etc... ");
        console.log("The current user is :" + process.env.USER)
        ipcRenderer.send('opened_main_page', 'User opened page, all content loaded.')
    }
});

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
