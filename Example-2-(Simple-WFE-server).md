[Back to the home page...](https://github.com/Roche-Olivier/Examples/wiki)

Firstly we need to initialize the project.

Create a main application directory

Run the following command on the command line in the main application directory
`> npm init`

You will be prompted on the command line to confirm your imput , type "yes"
```
{
  "name": "basicwfe",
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
  "name": "basicwfe",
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

You can now type the command 
`> npm start`
on the command line in your main application directory
This will show 'hello world' on the output and then end the application.





For the web server we will use express.
For the npm package details you can visit the site @

`> https://www.npmjs.com/package/express`


[Back to the home page...](https://github.com/Roche-Olivier/Examples/wiki)
