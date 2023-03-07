This is a work in progress wiki, there's some stuff still missing; however, it should be just enough to get started with making themes.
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
`theme.js` is the file where all the theme's code is located. `config.json` contains all controllable parameters saved by the user like colours, values, text, etc.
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
```javascript
let config = JSON.parse(fs.readFileSync(path.join(__dirname, "config.json")));
```
This line of code will load the configuration file, and turn it into a JavaScript object from which values can be loaded.
## Creating the Canvas.
Now, we need to create the object onto which we will be drawing stuff.
```javascript
const width = 480;
const height = 480;

const canvas = createCanvas(width, height);
const context = canvas.getContext("2d");
````
We're using constants because it's unlikely to change. These lines create the Canvas and allow us to draw.
## Drawing stuff.
Now, onto the good part, let's draw stuff onto the display. Most of the hard work is already done for you in the background; however, there's still some stuff we need to take care of
### The renderFrame() function.
This function is where all the drawing happens, let me explain how it works first. The theme renderer will call this function every time a new frame is needed (at the moment its 25 times per second; however, in the future, users will be able to adjust the FPS limit), therefore, it's worth remembering to optimise everything as much as you can to not eat up too much CPU. This function **has to** return a base64d JPEG frame of your theme. This is handled by the return statement which will stay pretty much the same throughout most themes so you don't really have to worry about it.
### Okay, let's actually draw something.
Let's start with a boilerplate template for the renderFrame() function.
```javascript
function renderFrame() {
  context.clearRect(0, 0, 480, 480);
  // your theme's code goes here
  return canvas.toBuffer("image/jpeg", 100).toString("base64");
}
```
### Let there be light.
This is enough to get a lovely black screen on the cooler. Of course, we don't want it to have nothing on so let's get some text onto there. The lines below use the Canvas element and explaining how it works is a bit beyond the scope of this. You can learn how it works [here](https://www.w3schools.com/html/html5_canvas.asp).
```javascript
function renderFrame() {
  // Clear the previous frame's content to not have any weird overlaps etc.
  context.clearRect(0, 0, 480, 480);

  // These lines of code draw our background colour.
  context.fillStyle = config.backgroundColour;
  context.fillRect(0, 0, width, height);

  // These lines of code draw our text.
  context.font = "bold 40pt Menlo";
  context.textAlign = "center";
  context.fillStyle = config.textColour;
  context.fillText("Hello World!", 240, 240);

  // This line sends it to the display.
  return canvas.toBuffer("image/jpeg", 100).toString("base64");
}
```
You might have noticed that we mention the config a few times. That is because we want the user to be able to control the background and text colour. This will be explained in the subsequent parts of this guide.
### Rendering previews.
You might notice that the app renders previews of each and every theme before running. We need a function in our theme to handle this.
First, let's talk about what happens when parameters are changed. When the user changes a controllable parameter (colour, text, whatever) the theme needs to reload its configuration to reflect the changes. Why not contain that in a function? Here's one that all my themes use and should work for you.
```javascript
function reloadConfig() {
  config = JSON.parse(fs.readFileSync(path.join(__dirname, "config.json")));
}
```
Now that we have something to update the theme when changes are applied, let's render a preview
```javascript
function renderPreview() {
  reloadConfig();
  return renderFrame();
}
```
First, we reload the configuration to apply all changes, and then we render a single frame to be displayed in the theme picker. Easy peasy. You might notice here that you can do a bunch of things while rendering the preview. You might choose to render a different frame while previewing, you might choose to simply load a pre-created preview and display it, etc.
## Letting the app know what the theme is, what it can do, and what it isn't.
The app needs to know the capabilities, needs, and relevant functions of the theme to work. Here's the section for this theme:
```javascript
module.exports = {
  // Giving the app access to the functions for recreating previews and rendering frames.
  renderFrame,
  renderPreview,

  // Providing the app with information about the theme.
  info: {
    title: "Hello world", // This will be displayed in the UI.
    description: "My first theme.", // This can be much longer and can talk a bunch about the theme.
    preview: renderPreview(), // This just inserts the preview here.
    hasConfig: true, // We're using a configuration file, so we're keeping this on.
    requiresSensors: false, // We're not using system sensors, so we're keeping this off.
    controllableParameters: { // This contains the controllable parameters for user customisation.
      backgroundColour: { // We can reference these in the code, as above.
        type: "colour", // This sets how the parameter is understood by the app and shown in the UI.
        title: "Background Colour", // This is the custom title that'll be displayed next to the UI element for changing its value.
        defaultValue: "#000000", // This gives the user some baseline to return to.
      },
      textColour: {
        type: "colour",
        title: "Text Colour",
        defaultValue: "#ffffff",
      },
    },
  },
};
```
# How to use system sensors.
This app comes bundled with a library for accessing system sensors that's available to themes. Let's make our hello world theme display the CPU temperature instead of text.
## Adjusting the theme info.
Change `requiresSensors` to `true`. This will allow the theming system to properly initialise your theme. Also, if sensors are unavailable, this will prevent your theme from loading to stop any instability coming from no sensor errors.
You'll also need to add a new controllable parameter, the sensor to be displayed and a parameter to control how often that sensor is polled. Here's out new theme info.
```javascript
module.exports = {
  // Giving the app access to the functions for recreating previews and rendering frames.
  renderFrame,
  renderPreview,

  // Providing the app with information about the theme.
  info: {
    title: "Hello world", // This will be displayed in the UI.
    description: "My first theme.", // This can be much longer and can talk a bunch about the theme.
    preview: renderPreview(), // This just inserts the preview here.
    hasConfig: true, // We're using a configuration file, so we're keeping this on.
    requiresSensors: true, // We're not using system sensors now, let's keep it true.
    controllableParameters: { // This contains the controllable parameters for user customisation.
      backgroundColour: { // We can reference these in the code, as above.
        type: "colour", // This sets how the parameter is understood by the app and shown in the UI.
        title: "Background Colour", // This is the custom title that'll be displayed next to the UI element for changing its value.
        defaultValue: "#000000", // This gives the user some baseline to return to.
      },
      textColour: {
        type: "colour",
        title: "Text Colour",
        defaultValue: "#ffffff",
      },
      sensorPath: {
        type: "sensor",
        title: "Sensor",
      },
      refreshFrequency: {
        type: "range",
        title: "Sensor refresh frequency (in ms)",
        defaultValue: 3000,
        min: 50,
        max: 6000,
        step: 2,
        typeofValue: "integer",
      },
    },
  },
};
```
## Importing the library.
The sensor library can be imported as follows:
```javascript
const Sensors = require("../../libraries/sensors.js");
```
## Initialising sensor access.
After your width and height definitions, add this line.
```javascript
let sensors = new Sensors();
```
This will start up your theme's sensor access and get everything ready.
## Gracefully wrapping up.
To make sure your theme exits gracefully, you might want to add a wrap up function. This is **required** when using sensors.
```javascript
function wrapUp() {
  sensors.disableSensors();
}
```
## Now, let's show a value.
The sensors API exposes a few ways to get values, but for now we'll focus on rateLimitedGetSensorValueByPath(sensorPath, valueType, ms). This function asks for a sensor path, which value we're looking for (current, min or max), and how much time should be between sensor value requests in ms.
### Preparing to use a value.
After our sensor definition, let's add a fallback value because the sensor info won't be received immediately.
```javascript
let sensorValue = "0";
```
### Making sure our sensor exists.
The following code makes sure that the chosen sensor exists. Sometimes hardware changes. If it doesn't, it gives us one that a 100% exists and saves the config.
```javascript
if (!sensors.checkIfSensorExists(config.sensorPath)) {
  config.sensorPath = sensors.provideExistingSensor();
  fs.writeFileSync(path.join(__dirname, "config.json"), JSON.stringify(config));
}
```
### Fetching values.
Now, inside our renderFrame function, let's add this line:
```javascript
sensorValue = sensors.rateLimitedGetSensorValueByPath(config.sensorPath, "current", config.refreshFrequency);
```
This will fetch the sensor value every x ms and provide it to the theme, if it hasn't been x ms yet, it'll provide the old value.
Now, edit our text line to:
```javascript
context.fillText("Hello Sensor: " + sensorValue, 240, 240);
```
This will show the value on the screen.
### Housekeeping.
Now, to render previews correctly, you need to reinstantiate sensors every time parameters are applied. To make things simple, just change your renderPreview function to this:
```javascript
function renderPreview() {
  sensors = new Sensors();
  reloadConfig();
  return renderFrame();
}
```
## Final code.
If you've followed this guide, this is the code you should end up with:
```javascript
const { createCanvas } = require("@napi-rs/canvas");
const fs = require("fs");
const path = require("path");
const Sensors = require("../../libraries/sensors.js");

let config = JSON.parse(fs.readFileSync(path.join(__dirname, "config.json")));

const width = 480;
const height = 480;

let sensorValue = "0";
let sensors = new Sensors();

if (!sensors.checkIfSensorExists(config.sensorPath)) {
  config.sensorPath = sensors.provideExistingSensor();
  fs.writeFileSync(path.join(__dirname, "config.json"), JSON.stringify(config));
}

function wrapUp() {
  sensors.disableSensors();
}

function reloadConfig() {
  config = JSON.parse(fs.readFileSync(path.join(__dirname, "config.json")));
}

const canvas = createCanvas(width, height);
const context = canvas.getContext("2d");

function renderFrame() {
  sensorValue = sensors.rateLimitedGetSensorValueByPath(config.sensorPath, "current", config.refreshFrequency);

  // Clear the previous frame's content to not have any weird overlaps etc.
  context.clearRect(0, 0, 480, 480);

  // These lines of code draw our background colour.
  context.fillStyle = config.backgroundColour;
  context.fillRect(0, 0, width, height);

  // These lines of code draw our text.
  context.font = "bold 40pt Menlo";
  context.textAlign = "center";
  context.fillStyle = config.textColour;
  context.fillText("Hello Sensor: " + sensorValue, 240, 240);

  // This line sends it to the display.
  return canvas.toBuffer("image/jpeg", 100).toString("base64");
}

function renderPreview() {
  sensors = new Sensors();
  reloadConfig();
  return renderFrame();
}

module.exports = {
  // Giving the app access to the functions for recreating previews and rendering frames.
  renderFrame,
  renderPreview,

  // Providing the app with information about the theme.
  info: {
    title: "Hello world", // This will be displayed in the UI.
    description: "My first theme.", // This can be much longer and can talk a bunch about the theme.
    preview: renderPreview(), // This just inserts the preview here.
    hasConfig: true, // We're using a configuration file, so we're keeping this on.
    requiresSensors: true, // We're not using system sensors now, let's keep it true.
    controllableParameters: { // This contains the controllable parameters for user customisation.
      backgroundColour: { // We can reference these in the code, as above.
        type: "colour", // This sets how the parameter is understood by the app and shown in the UI.
        title: "Background Colour", // This is the custom title that'll be displayed next to the UI element for changing its value.
        defaultValue: "#000000", // This gives the user some baseline to return to.
      },
      textColour: {
        type: "colour",
        title: "Text Colour",
        defaultValue: "#ffffff",
      },
      sensorPath: {
        type: "sensor",
        title: "Sensor",
      },
      refreshFrequency: {
        type: "range",
        title: "Sensor refresh frequency (in ms)",
        defaultValue: 3000,
        min: 50,
        max: 6000,
        step: 2,
        typeofValue: "integer",
      },
    },
  },
};
```