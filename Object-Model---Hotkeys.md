## Hotkeys (for v8.1+)

Hotkeys are keyboard, mouse or joystick shortcuts supported by AutoHotkey. The hotkey syntax is described here http://ahkscript.org/docs/Hotkeys.htm#Symbols). In QAP, the absence of hotkey is represented by an empty string or the string "None".

In QAP, each location pointed by a favorite can be associated to a hotkey. All types of favorites can be associated to a hotkey (except when inside a group). Hotkeys can be linked to favorites in Shared menus but these shortcuts are local to the user (not part of the Shared menu external file).

Hotkeys are associated to the combination of favorite name and favorite location in the format "name|location" (note: in the case of favorites of type QAP features, the favorite name is empty as in the in file, not as in the favorites objects). There is a one-to-one relation between hotkeys and name|locations. While this should not be common, if more than one favorite have the same name and point to the same location they will share the same hotkey, based on this name|location combination. When a hotkey is changed, it is changed for all favorites associated to this name|location combination.

When a favorite name or location is changed, the hotkey for this name|favorite combination will be linked to the new name|location. If there are other favorites with the same name|location combination, their hotkey will be changed to "None".

When a hotkey is activated, QAP will look for the first favorite with the name|location combination linked to this hotkey (starting from Main menu) and will use the options (arguments, working directory, window options, etc.) as stated in this favorite object. This means that hotkeys for "two favorites with the same name|location but with different favorite options" will not be supported (in fact, the second favorite options will not be callable from a hotkey until its name is made unique).

### Hotkeys by Name|Location Objects (g_objHotkeysByNameLocation) definition:
  * Key: favorite name|favorite location (concatenated, with "|" pipe separator; name is empty for QAP features)
  * Value: hotkey

### (NOT REQUIRED) Names by Hotkey Objects (g_objNameByHotkeys) definition:
  * Key: hotkey (see syntax http://ahkscript.org/docs/Hotkeys.htm#Symbols)
  * Value: favorite name

### (NOT REQUIRED) Locations by Hotkey Objects (g_objLocationByHotkeys) definition:
  * Key: hotkey (see syntax http://ahkscript.org/docs/Hotkeys.htm#Symbols)
  * Value: favorite location

## Hotkeys (for versions prior to v8.1)

Hotkeys are keyboard, mouse or joystick shortcuts supported by AutoHotkey. The hotkey syntax is described here http://ahkscript.org/docs/Hotkeys.htm#Symbols). In QAP, the absence of hotkey is represented by an empty string or the string "None".

In QAP, each location pointed by a favorite can be associated to a hotkey. All types of favorites can be associated to a hotkey (except when inside a group).

There is a one-to-one relation between hotkeys and locations. While this should not be common, if more than one favorite point to the same location they will share the same hotkey, based on this location. When a location hotkey is changed, it is changed for all favorites pointing to this location.

When a favorite location is changed, the hotkey for this favorite will be linked to the new location. If other favorites point to the old location, their hotkey will be changed to "None".

When a hotkey is activated, QAP will look for the first favorite pointing to the location linked to this hotkey (starting from Main menu) and will use the options (arguments, working directory, window options, etc.) as stated in this favorite object. This means that hotkeys for "two favorites for the same location with different favorite options" will not be supported (in fact, the second favorite options will be ignored when activated fro a hotkey).

### Hotkeys by Location Objects (g_objHotkeysByLocation) definition:
  * Key: favorite location
  * Value: hotkey

### (NOT USED) Location by Hotkeys Objects (g_objLocationByHotkeys) definition:
  * Key: hotkey (see syntax http://ahkscript.org/docs/Hotkeys.htm#Symbols)
  * Value: favorite location

