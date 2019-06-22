[Back to the home page...](https://github.com/Roche-Olivier/Examples/wiki)

Where and how you create your objects and methods is up to you , but i like to create my objects and methods on the following way.

My global values i like to put in the `process.env.var` , that way you can access it anywhere.
This should be a global value as it runs in the main process, and not on the windows, we can add window `process.env.var` as well but that will only be applicable on that window ( or process that kicked off )


Create a folder called `scripts` under your main application directory. This is where we will put all the application scripts into, things that all windows will use.
Then create a folder under the `src > content > js > document_models` this will be where all the page scripts will reside of the doc model.


Lets see how this works.
Create a file called `_general.js` under the `src > content > js > document_models` directory.
We can now put all the general things in here , things that all the window document models will use.


Create a method in the `_general.js` file that will alrer the user something has happened.
```
exports.alerts = {
    loaded: function () {
        alert("loaded")
    }
}
```


***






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
|         +-- renderer
|            +-- app_main_renderer.js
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
