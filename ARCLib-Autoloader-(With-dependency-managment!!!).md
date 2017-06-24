
## The auto-loader (With dependency managment!!!)
I've created the auto loader for 2 reasons.

1. I wanted to make my addons load as soon as ARCLib was done loading without having to wait for the next game tick
2. I wanted to make sure my DLC was loading AFTER the main addon

Here's how to use it!
* Create a file called lua/arclib_addons/theawesomeaddon.lua
* Make it look at this
```
YourAddon = YourAddon or {}
-- Return Name of the table, Name of addon, and the list of dependencies
return "YourAddon","The Awesome Addon",{"arclib"} -- Dependencies aren't defined by their table, but by file name (without .lua) so if I made an addon that depended on this one, I would add "theawesomeaddon" to the list.
```
* Next it will load all the files in lua/theawesomeaddon/shared/
* Then it will load all the files in lua/theawesomeaddon/server/
* Then it will load all the files in lua/theawesomeaddon/client/
* Then after all ARCLib dependent addons are loaded, it will do the same as above for all addons, except it will use a "_plugins" suffix to the name of the folder.
* Afer that, if YourAddon.Load is a function, it will call that.
