# How does the theming system work?
Every theme is a script that's ran by the Node.JS runtime in a worker thread. To make things simple, you could say its it's own tiny program. Have you ever used the HTML Canvas element to draw stuff on the screen? It's pretty much that. I'll include a theme template below and explain how each part works.
# Let's create a Hello World theme together!
## Folder structure.
Every theme needs to have a specific folder structure to be correctly loaded by the app. In the app's theme folder (which can be found by opening the app, going to the settings panel, and clicking on the "Open theme folder button"), you'll notice a bunch of stock themes included with the app. A basic theme's folder structure will look as follows:
```
themes/
├─ hello_world/
│  ├─ theme.js
│  ├─ config.json
```
## Importing modules.
First, we need to import all the modules that we need. Since we're creating a basic theme, we only need 3.
````javascript
const { createCanvas } = require("@napi-rs/canvas");
const fs = require("fs");
const path = require("path");
````
The first module is the Canvas, it's what handles drawing on the screen. We're using [this](https://github.com/Brooooooklyn/canvas) implementation. It's VERY similar to the HTML Canvas element and working with it is pretty much identical. More on this will be in the Advanced Theming section.
The 2nd module is `fs` which handles reading and writing to the computer's storage. The 3rd module is `path` which will tremendously help you with loading files.
## Loading a configuration file.
To make use of controllable parameters (a way for users to customise your theme and give it a personal touch), your theme needs a configuration file. It **needs** to be called `config.json` and be in the same folder as the theme's script (`theme.js`).