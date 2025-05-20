## The types of mixins
There are multiple types of mixins, each with their own use cases and limitations:
- `HEAD`: Add code to run at the top of a function (not really recommended / deprecated)
- `TAIL`: Add code to run at the end of a function (not really recommended / deprecated)
- `OVERRIDE`: Override an entire function (not really recommended / deprecated)
- `INSERT`: Inserts a piece of code (string) after a given token.
- `REPLACEBETWEEN`: Replaces code with some other code between two given tokens.
- `REMOVEBETWEEN`: Removes code between twp given tokens. (effectively the same thing as using `REPLACEBETWEEN` with nothing as the code)

`HEAD` and `TAIL` are kind of old, and are really not recommended to use since using `INSERT` can acheive both in a much better way.

There are also some class wide specific mixins

## 