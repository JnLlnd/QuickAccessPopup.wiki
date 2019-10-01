## Shortcuts (Hotkeys) and Hotstrings

(this page has not been updated for QAP v10 yet)

Hotkeys (or shortcuts) are keyboard, mouse or joystick shortcuts supported by AutoHotkey. The hotkey syntax is described here http://ahkscript.org/docs/Hotkeys.htm#Symbols). In QAP, the absence of hotkey is represented by an empty string or the string "None".

Hotstrings are strings that can trigger a favorite. It is similar to the Hotstrings in AHK (described here https://autohotkey.com/docs/Hotstrings.htm). However, QAP is managing hostrings it own way (see below).

## Shortcuts (Hotkeys) for versions from v8.7.1.93

In QAP, each favorite in the [Favorites] section can be associated to a shortcut (hotkey). All types of favorites can be associated to a shortcut (except when inside a group). Shortcuts can be associated to favorites in Shared menus but if the same shortcut is used in more than one favorite, only the last favorite shortcut will remain active.

When a shortcut is activated, QAP will retrieve its associated favorite and will use the options (arguments, working directory, window options, etc.) as stated in this favorite object.

### Favorites by Shortcut Objects (g_objFavoritesObjectsByShortcut) definition:
  * Key: shortcut (hotkey) in AHK syntax
  * Value:  favorite object

## Hotstrings for versions from v8.7.1.94

In the settings file, hotstrings are saved in the [Favorites] section at position #21 with the format "trigger:options". The absence of hotkey is represented by an empty string.

Valid chars in hotstrings are: letters (a-z), numbers (0-9) and these symbols: # $ % & * + < = > @ ^ _ ` | ~

Options for hotstrings (after the ":" in the favorotes settings) are "k" (Keep hotstring - do not delete the typed trigger), "c" (Case sensitive) and "*" (Wait ending key - the triggered favorite is launched only after one of these ending kleys is pressed: - ( ) ' : ; " / , . ? ! [ ] { } \ Enter and Space. All options are false by default.

### Favorites by Hotstrings Objects (g_objFavoritesObjectsByHotstring) definition:
  * This object is created using the "Scripting.Dictionary" COM object in order to support case sensitive keys
  * Key: hotstring in the format "trigger:options"
  * Value: favorite object

## Hotkeys for versions from v8.1 to v8.7.1.1

In QAP, each location pointed by a favorite can be associated to a hotkey. All types of favorites can be associated to a hotkey (except when inside a group). Hotkeys can be linked to favorites in Shared menus but these shortcuts are local to the user (not part of the Shared menu external file).

Hotkeys are associated to the combination of favorite name and favorite location in the format "name|location" (note: in the case of favorites of type QAP features, the favorite name is empty as in the in file, not as in the favorites objects). There is a one-to-one relation between hotkeys and name|locations. While this should not be common, if more than one favorite have the same name and point to the same location they will share the same hotkey, based on this name|location combination. When a hotkey is changed, it is changed for all favorites associated to this name|location combination.

When a favorite name or location is changed, the hotkey for this name|favorite combination will be linked to the new name|location. If there are other favorites with the same name|location combination, their hotkey will be changed to "None".

When a hotkey is activated, QAP will look for the first favorite with the name|location combination linked to this hotkey (starting from Main menu) and will use the options (arguments, working directory, window options, etc.) as stated in this favorite object. This means that hotkeys for "two favorites with the same name|location but with different favorite options" will not be supported (in fact, the second favorite options will not be callable from a hotkey until its name is made unique).

### Hotkeys by Name|Location Objects (g_objHotkeysByNameLocation) definition:
  * Key: favorite name|favorite location (concatenated, with "|" pipe separator; name is empty for QAP features)
  * Value: hotkey

## Hotkeys for versions prior to v8.1

In QAP, each location pointed by a favorite can be associated to a hotkey. All types of favorites can be associated to a hotkey (except when inside a group).

There is a one-to-one relation between hotkeys and locations. While this should not be common, if more than one favorite point to the same location they will share the same hotkey, based on this location. When a location hotkey is changed, it is changed for all favorites pointing to this location.

When a favorite location is changed, the hotkey for this favorite will be linked to the new location. If other favorites point to the old location, their hotkey will be changed to "None".

When a hotkey is activated, QAP will look for the first favorite pointing to the location linked to this hotkey (starting from Main menu) and will use the options (arguments, working directory, window options, etc.) as stated in this favorite object. This means that hotkeys for "two favorites for the same location with different favorite options" will not be supported (in fact, the second favorite options will be ignored when activated fro a hotkey).

### Hotkeys by Location Objects (g_objHotkeysByLocation) definition:
  * Key: favorite location
  * Value: hotkey
