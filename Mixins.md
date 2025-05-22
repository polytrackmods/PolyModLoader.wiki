## The types of mixins
There are multiple types of mixins, each with their own use cases and limitations:
- `HEAD`: Add code to run at the top of a function (not really recommended / deprecated)
- `TAIL`: Add code to run at the end of a function (not really recommended / deprecated)
- `OVERRIDE`: Override an entire function (not really recommended / deprecated)
- `INSERT`: Inserts a piece of code (string) after a given token.
- `REPLACEBETWEEN`: Replaces code with some other code between two given tokens.
- `REMOVEBETWEEN`: Removes code between twp given tokens. (effectively the same thing as using `REPLACEBETWEEN` with nothing as the code)

`HEAD` and `TAIL` are kind of old, and are really not recommended to use since using `INSERT` can acheive both in a much better way.

There are also some class wide specific mixins used only in `regsiterClassWideMixin(...)`:
- `CLASSINSERT`: Insert but class
- `CLASSREPLACE`: Replace Between but class
- ``

## The different functions for mixins
*In case you skipped [Init Functions](https://github.com/polytrackmods/PolyModLoader/wiki/Init-Functions), `pml.function()` is just calling `function()` of a PolyModLoader instance.*

There are quite a few functions for registering mixins:
- `registerFuncMixin(...)`: Register a mixin on a standalone (out of a class) function in `main.bundle.js`.
- `registerClassMixin(...)`: Register a mixin on a function inside of a class in `main.bundle.js`.
- `registerClassWideMixin(...)`: Regsiter a mixin on an entire class in `main.bundle.js (includes constructor!!).
- `registerSimWorkerFuncMixin(...)`: Register a mixin on a standalone function in `simworker.bundle.js`.
- `registerSimWorkerClassMixin(...)`: Register a imxin on a function inside of a class in `simworker.bundle.js`.

**IMPORTANT: Class wide mixins and standalone function mixins DO NOT WORK on functions/classes declared with `const`.**

## `HEAD` / `TAIL` / `OVERRIDE`

These are primitive-ish mixin types
