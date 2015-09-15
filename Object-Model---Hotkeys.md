## Hotkeys (TO REVISIT AFTER DEV)

Hotkeys are keyboard, mouse or joystick shortcuts supported by AutoHotkey. The hotkey syntax is described here http://ahkscript.org/docs/Hotkeys.htm#Symbols). In QAP, the absence of hotkey is represented by an empty string or the string "None".

In QAP, each location pointed by a favorite can be associated to a hotkey. Supported favorite types are: Folder, Document, Application, Special, URL, FTP, QAP, Menu (to be confirmed) and Group.

There is a one-to-one relation between hotkeys and locations. While this should not be common, if more than one favorite point to the same location they will share the same hotkey, based on this location.

When a location hotkey is changed, it is changed for all favorites pointing to this location. When a favorite location is changed, the hotkey for this favorite will be linked to the new location. If other favorites point to the old location, their hotkey will be changed to "None".

When a hotkey is activated, QAP will look for the first favorite pointing to the location linked to this hotkey and will use the options (arguments, working directory, window options, etc.) as stated in this favorite object. This means that the scenario "two favorites for the same location with different favorite options" will not be supported (unless we work on a solution if there is demand for this scenario).

### Hotkeys by Location Objects (g_objHotkeysByLocation) definition:
  * Key: favorite location
  * Value: hotkey

### Location by Hotkeys Objects (g_objLocationByHotkeys) definition:
  * Key: hotkey (see syntax http://ahkscript.org/docs/Hotkeys.htm#Symbols)
  * Value: favorite location
