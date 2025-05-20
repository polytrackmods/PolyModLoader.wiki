#### Why `init()` functions?

Ideally, none of your code actually runs on its own, it's either ran by the mod loader when your mod loads or by the game itself through [mixins](https://github.com/polytrackmods/PolyModLoader/wiki/Mixins). 

### The different functions
Currently, there are three init functions:
- `init(pml)`: The regular init, gets called with an instance of PolyModLoader (`pml`)
- `postInit()`: Gets called right after the game finishes loading, right before the main menu gets shown.
- `simInit()`: **DOES NOT GET CALLED IN SIM WORKER.** This gets called right after the worker gets crated and right before simulation mixins are sent over. This is the 'last call' for you to register simulation mixins.

Please keep in mind that any function call that stats with `pml.` in any other page assumes that your init is declared with the argument called `pml` like in the example above. In simple terms, `pml` is the instance of PolyModLoader.