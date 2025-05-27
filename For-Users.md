### This page covers how to use mods with the PolyModLoader.

## Installation

There are 2 primary ways to play with PolyModLoader

### Web version

In order to play with PolyModLoader, go to [the github pages site](https://polytrackmods.github.io/PolyModLoader). It is recommended you install the [PolyProxy Mod](https://discord.com/channels/1115776502592708720/1367863285935902852/1367863285935902852) in order to retain full online functions like leaderboards. Info on how to install mods can be found [further down in this wiki page](https://codeberg.org/polytrackmods/PolyModLoader/wiki/For-Users#the-modified-home-menu).

### App version

You can also download a modified version of the PolyTrack app version from the [releases tab](https://codeberg.org/polytrackmods/PolyModLoader/releases). Just grab the zip file for your system. Note that unlike the web version, the app version does not automatically update, so remember to check the releases tab once in a while for new releases.

### (Deprecated) Userscript

If you are using a Userscript manager like Tampermonkey, you can use the [PolyModLoader userscript](https://greasyfork.org/en/scripts/532371-polymodloader) to play with PolyModLoader on the official kodub website. Note that this is very buggy and playing on the newer web version is recommended.  

## PolyModLoader

The PolyModLoader itself is intentionally made very barebones, doing literally nothing by itself. Therefore, most of these features are actually part of a separete mod called PMLCore.

## Interface

### The modified home menu:
![{7CD1A314-9A99-4E8F-A051-BBF6667DF4D5}](https://github.com/user-attachments/assets/0ae8663f-d4fa-478b-b422-65b6e87842c4)

PMLCore adds a new button to the home screen for **Mods**. Clicking this button will open another screen Where you can add mods, remove mods, load mods, unload mods, and change priority.

![{2BF84790-C3F7-42E4-B62A-8F2AB4F44A56}](https://github.com/user-attachments/assets/74266152-634d-4fe1-9f6c-29cc26dc8919)

Some buttons are grayed out since there is no mod selected. To select a mod, you just have to click it once, and the appropriate options enable themselves.

The **Add** and **Remove** buttons do what you would expect them to, they are used to add and remove mods from your game. It is important to know that having a mod added doesn't mean it will do anything. For that, it has to be loaded using the **Load** button. The **Unload** button does the opposite of the load button, bringing the selected mod's state back into "Available".

_Note: the PMLCore mod has some protections in place to make it extremely hard to accidentally unload._

Each mod will have this little button on its top right:

![{07F54468-D732-45A2-B737-54D1C293A2D9}](https://github.com/user-attachments/assets/3ba8203b-b002-4e72-9514-e00f6c3152cd)

Once clicked, it will either open a screen designed by the developer of the mod showing information about the mod, or it will kick you out telling you that this mod doesn't have a description file.

The arrow buttons are a little special. They move the selected mod up and down the list, changing its priority. Priority matters a lot for technical reasons. A general rule is whichever mod makes the biggest changes should be higher up.

Now, you might have skipped everything past the **Add** button and gotten to this without knowing what anytihng means:
![{E0D2036F-0B53-4C51-B307-98700F8347D4}](https://github.com/user-attachments/assets/9ae22c64-300f-40d7-9302-54ca859cdd5d)

The mod URL, most likely supplied by whoever's mod you are trying to install, points to the root directory of a mod.

The mod version is the version of the mod you are trying to install, by default *latest*.
Latest will get the latest version of that mod for the version of PolyTrack you are playing, as PolyModLoader supports multiple versions at once.

The **Auto update** dictates if PolyModLoader should always get the latest version, or only get the current latest and stay with that version. This setting is ignored if "latest" is not selected for the version.

Back into our mod list screen, **Apply** just reloads the page as that is necessary for new / modified mods to initialize properly.