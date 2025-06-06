PolyModLoader has a few built in functions to make it easier for mod makers to add their own settings and keybinds to the base game.

## Custom Settings

Adding your own settings is fairly easy:
First, add your own category
```js
pml.registerSettingCategory("<category name>");
```
Then, you can register settings in one simple function: 
```js
pml.registerSetting("<name>", "<unique id>", SettingType.<type>, <default option>, optionalArgs);
```
* Please note you will have to import `SettingType` from `PolyModLoader.js`.
### Types of settings:
- `BOOL`: A simple true/false (on/off) *ex: anti aliasing toggle*
- `SLIDER`: A slider between 0 and 1, do math accordingly for the values you want. *ex: sound stuff*
- `CUSTOM`:  a setting with as many options as you want. *ex: language setting, render scale*
For `CUSTOM`, you are going to need some optional options. Those come in this format:
```js
[ // optionalArgs takes a list of these
    {
        title: "<title here>" // what actually shows on the UI
        value: <value here (can be string, boolean, you name it> // the value that your setting has when this option is selected
    { ,
    // add more options at will
]
```
