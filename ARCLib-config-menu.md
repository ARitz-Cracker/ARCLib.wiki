## How to use the ARCLib settings menu
There are some prerequisits to using the ARCLib settings menu (as it was intended to work with my addons)
* ```_G.YourAddon.Dir``` Must exist and must be a name of a folder that exists (the settings will be saved in this folder as "_saved_settings.txt") (Server)
* ```_G.YourAddon.Settings``` Must exist and contain your default settings (Shared)
* ```_G.YourAddon.Settings.admins``` Must be an array of all the usergroups that can access the admin GUI.
* ```_G.YourAddon.SettingsDesc``` Must exist and contain descriptions of your settings (Shared)
* ```_G.YourAddon.Loaded``` Must be a boolean that is true (unless your addon is not loaded, of course) (Server)
* [All this stuff must exist](https://gist.github.com/ARitz-Cracker/19a3ff9db727e80c0e8343c4495b7916) (Shared)
* ```_G.YourAddon.MsgCL``` must be a function [that works like this](https://gist.github.com/ARitz-Cracker/a71cb16b00751aec9873448b127447dd) (Server)
* ```_G.YourAddon.Commands``` must be a table.

### The ARCLib command structure (It's really cool!)
Actually using my command structure is optional. It can be an empty table if you'd like.
```
YourAddon.Commands = {
	["about"] = {
		command = function(ply,args) -- This function is called when you would enter "theawesomeaddon about" in console
			if !ARCBank.Loaded then ARCBank.MsgCL(ply,ARCBank.Msgs.CommandOutput.SysReset) return end
			ARCBank.MsgCL(ply,"This is the awesome addon, your addon! :)" )
		end, 
		usage = "", -- What arguments this command accepts use <> for requeired arguments and [] for optional ones.
		description = "About The Awesome addon",
		adminonly = false, -- If it should check your 
		hidden = false
	},
	["test"] = {
		command = function(ply,args) 
			local str = "Arguments:"
			for _,arg in ipairs(args) do
				str = str.." | "..arg
			end
			YourAddon.MsgCL(ply,str)
		end, 
		usage = " [argument(any)] [argument(any)] [argument(any)]",
		description = "[Debug] Tests arguments",
		adminonly = false,
		hidden = true
	},
  -- More command here
}

ARCLib.AddSettingConsoleCommands("YourAddon") -- Adds the commands the admin GUI uses to change the settings
ARCLib.AddAddonConcommand("YourAddon","theawesomeaddon") -- Actually makes the command usable
```
Now that all the commands are defined, you can FINALLY define your settings!
```
YourAddon.Settings["is_awesome"] = true
YourAddon.Settings["irony_level"] = 5
```
Then add your descriptions...
```
YourAddon.SettingsDesc["is_awesome"] = "Is this addon awesome?"
YourAddon.SettingsDesc["irony_level"] = "How many levels or irony are you on, bro?"
```
And call this function on the server to start the networking magic! This function will also read the config file if it exists.
```
ARCLib.AddonLoadSettings("YourAddon",{old_setting_name = "new_setting_name"}) -- As you can see, this also supports the renaming of settings!
```
Now at any moment, call ```ARCLib.AddonConfigMenu("YourAddon","theawesomeaddon")``` on the client.
