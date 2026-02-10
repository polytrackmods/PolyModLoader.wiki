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
    "0.5.0": "0.3.1",
    "0.5.1": "0.3.2"
}
```

Inside an individual version's root directory, a `manifest.json` should be preset, looking like this:
```json
{
    "polymod": {
        "name": "Example Mod",
        "id": "examplemod",
        "author": "Example Man",
        "targets": ["0.5.0-beta5"],
        "main": "main.mod.js"
    },
    "dependencies": []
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
"dependencies": [
    {
        "id": "examplemod",
        "version": "1.0.0"
    },
    {
        "id": "anothermodid",
        "version": "0.6.4"
    }
]
```

You can also have an image (preferably square) named `icon.png` for the mod's icon in the mod list provided by PMLCore.

Even more optionally, you can have an HTML file called `description.html` that gets shown to users when clicking the question mark icon.

## Setting up a basic mod file.

Your main mod file *(as pointed by the `main` entry of your `manifest.json`)* would look like this:
```js
import { PolyMod } from "https://cdn.polymodloader.com/cb/PolyTrackMods/PolyModLoader/<**put your target polytrack version here**>/PolyModLoader.js";
class YourModClass extends PolyMod {
    
}


export let polyMod = new YourModClass();
```



This is the most basic form of a mod, literally doing nothing but showing up in the mod list. A few things to note:
- `<target>` *(in the PolyModLoader import)* should be replaced with your mod's target PolyTrack version.
- **The export *has* to be named polyMod.**

## Next Steps:
- Add some [[Init Functions]] to your mod
- Register some [[Mixins]]