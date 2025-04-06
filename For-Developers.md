### This page covers how to make a mod with the PolyModLoader.

## The File Structure Of A Mod
The basic file structure of a mod looks like this: *(although this is two mods)*

![{16355BFE-B6EB-4274-9BE5-F19994FB3D21}](https://github.com/user-attachments/assets/44b44c62-5b09-4322-9761-d03b4f678139)

**mod2** is the root directory of a mod *(the name can be whatever)*, a link to this file is what should be given to users.
The folders underneath the mod's root are versions of the mod.

`latest.json` is a file that indicates what is the latest version of your mod that supports a certain PolyTrack version, like this:
```json
{
    "0.5.0-beta5": "0.3.0",
    "0.5.0": "0.3.1"
}
```

Inside an individual version's root directory, a `manifest.json` should be preset, looking like this:
```json
{
    "polymod": {
        "name": "Example Mod",
        "id": "examplemod",
        "author": "Example Man",
        "target": ["0.5.0-beta5"],
        "main": "main.mod.js"
    },
    "dependencies": {}
}
```
"polymod" has to stay as "polymod" and cannot be changed.

- **name**: The fancy display name of your mod.
- **id**: A unique identifier that is used to identify your mod amongst others and therefore needs to be as unambiguous as possible.
- **author**: The author of your mod (you).
- **target**: A list of the target versions of PolyTrack for this version of your mod. *One of those should match the version in `latest.json` that this version is pointed to if any.*
- **main**: The main entry point of your mod, should point to a JavaScript file exporting a variable named `polyMod` that is an instance of a class extending PolyMod, but more on that later.
- **dependencies**: This is where you add your dependencies in the following format:
```json
"dependencies": {
    {
        "id": "examplemod",
        "version": "1.0.0"
    },
    {
        "id": "anothermodid",
        "version": "0.6.4"
    }
}
```

You can also have an image (preferably square) named `icon.png` for the mod's icon in the mod list provided by PMLCore.

Even more optionally, you can have an HTML file called `description.html` that gets shown to users when clicking the question mark icon.

## Setting up a basic mod file.

Your main mod file *(as pointed by the `main` entry of your `manifest.json`)* would look like this:
```js
import { PolyMod } from "http://cdn.jsdelivr.net/gh/0rangy/PolyModLoader@<target>/PolyModLoader.js";

class YourModClass extends PolyMod {
    
}


export let polyMod = new YourModClass();
```

This is the most basic form of a mod, literally doing nothing but showing up in the mod list. A few things to note:
- `<target>` *(in the PolyModLoader import)* should be replaced with your mod's target PolyTrack version.
- **The export *has* to be named polyMod.**

## The Init Functions
All of your code will originate from different `init()` functions.

Feel free to define functions outside of your class, but **NO CODE SHOULD RUN OUTSIDE OF YOUR CLASS.**

There are a few different `init` methods your mod can implement:
- `init(polyModLoader)`: Gets called *before* PolyTrack initializes but *after* everything gets defined in `main.bundle.js`. Ideal for defining mixins *(More on those later)*. This init method also gets called with an instance of the PolyModLoader. It is suggested to store it for future use like shown later.
- `postInit()`: Gets called after PolyTrack fully initializes, when the loading screen fades out.
- `simInit()`: Gets called right after `simulation_worker.bundle.js` gets created, and right before mixins are sent to said worker. Ideal for registering simulation worker mixins.
- `dependencyInit(modDependency)`: Gets called after a dependency gets initiated, `modDependency` being the PolyMod object of the dependency. More on how this works later.

An example use case of `init()`:
```js
class YourModClass extends PolyMod {
    init = function(polyModLoader) {
        this.modPmlInstance = polyModLoader; // What I suggested earlier to keep a reference to the instance of PolyModLoader
        // Register mixins and stuff
    }
}
```
Only `init()` comes with an instance of PolyModLoader, so make sure to not lose it.

## Dependencies

As I said before, dependencies get added to your `manifest.json` in this format: 
```json
"dependencies": {
    {
        "id": "examplemod",
        "version": "1.0.0"
    },
    {
        "id": "anothermodid",
        "version": "0.6.4"
    }
}
```

Upon any of those dependencies getting initialized *(the regular`init()`)*, PolyModLoader will call your mod's `dependencyInit(modDependency)` with the instance of the mod that just got initialized.

It is very important that nothing happens with your dependency outside of the `dependencyInit()` (like in your regular `init()`) since there is no guarantee on which one will be ran first.

## Mixins

