## Module structure

### Module.json
The module json file describes all of the attributes of the module.
Below is a list of all the **REQUIRED** attributes.

* module.name - The modules name.
* module.type - The module's type, either command, event or constant.
* module.target - The module's .js target file.
* module.event / module.command - The event / command that triggers the module.
* module.usage - Only needed for type of command. The commands usage

Any other data may be added, and will be passed on through the config variable in the load and reload function.

(Constants: Constants are a type of module only ever triggered through load(), it needs no trigger, usage, event or command)

### Module.js
The file that contains the modules code.
Inside the module.exports, the following are all the functions that are triggered.

* load(config) - **NOT OPTIONAL** - Function is triggered on module load. The modules .json gets parsed through.
* reload(config) - **OPTIONAL** - Function is triggered on module reload, similar to load(), is gets parsed the .json. If not present, load() will be re-triggered
* trigger(event / message, command, args) - **OPTIONAL** - Function is triggered when the event or command specified is triggered. Parsed is either the event data for events, or the message object, command and args for command modules.

## Creating modules

### Step 1
Make sure you have a `modules/` folder in cRob's base directory, creating one if it dosen't exist.
![](https://i.imgur.com/L0MLe6m.png)

### Step 2
Hop inside that folder, and create a folder with the name of your module, for this tutorial, we'll be naming it `tutorial`.
![](https://i.imgur.com/o2q6U6Z.png)

### Step 3
Enter the folder, then create two files. `modulename.json` and your target file, which can have any name you want, but must end in `.js. For this tutorial, we'll be creating `tutorial.json` and `tutorial.js` just to keep it nice and simple.
![](https://i.imgur.com/Y6ogoS4.png)

### Step 4
Start editing your `.json` file, and create a few fields.
```json
{

"name": "Your module's name",
"author": "Optional, put your name here!",
"website": "Optional, put a link to your website here!",
"version": "Optional, the module's version",
"description": "What your module does",
"type": "command / event, what your module is. We're creating a command",
"command": "Command that the module gets triggered by",
"target": "The .js file you created. Our's is tutorial.js",
"usage": "The commands usage. <mandatory> [optional]

}
```

![](https://i.imgur.com/eJ5DsSe.png)
### Step 5
Start editing your `.js` file, we need to add a few functions.

```js
var config = {} // Creates a blank version of the config object, this will be populated later.

module.exports = {

load: function(_config) { // The function that gets called on function load
config = _config; // Load the config file into the config object.
log(`${config.name} v${config.version} loaded!`); // Logs "tutorial v1.0.0 loaded!" to console
},

reload: function(_config) { // The function that gets called on module reload, if this function doesn't exist, it will just re-call the load function
config = _config; // Updates the config file
log(`${config.name} reloaded!`); // Logs "tutorial reloaded!) to console
},

trigger: function(message, command, args) { // The function that gets called when the command is run. 'message' is the message object, 'command' is the command that triggered it and 'args' is an array of arguments parsed with the command
message.reply("Hello World!"); // Reply to whoever triggered the command with "Hello World!"
}

}
```

![](https://i.imgur.com/4s28W43.png)

### You're Done!
Just like that, you're done!

You've made your first module!
Go ahead and run your command by typing `[your bots prefix][your command]` in a server it's on!

![](https://i.imgur.com/jXMvvGc.png)