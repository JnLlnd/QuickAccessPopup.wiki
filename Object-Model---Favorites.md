# Object Model - Favorites

## Favorites

### FavoriteType (in the order of presentation)
* Folder
* Document
* Application
* Special
* URL
* FTP
* QAP

* Menu
* Group

* X (Menu Separator)
* K (Menu Column Break)

Also:
* B (Back to parent menu (virtual favorite)
* Z (End of menu in ini file)

### Favorite Types Localized Labels
* g_objFavoriteTypesLabels
* Key: Favorite Type
* Value: Localized name

### Favorite Object Model (objFavorite)
* .FavoriteType ; see Favorite Types (1)
* .FavoriteName ; display name of this menu item (2)
* .FavoriteLocation ; path, URL or menu path (without main menu, "> Sub1 > Sub2") for this menu item (3)
* .FavoriteIconResource ; icon resource in format "iconfile,iconindex" (4)
* .FavoriteArguments ; command-line arguments (5)
* .FavoriteAppWorkingDir ; application working directory (6)
* .FavoriteWindowPosition ; Boolean,MinMax,Left,Top,Width,Height,Delay (comma delimited) (7)
   ; 0 for use default / 1 for remember, -1 Minimized / 0 Normal / 1 Maximized, Left (X), Top (Y), Width, Height, Delay (default 200 ms); for example: "1,0,100,50,640,480,200"
* (REMOVED - will be replaced with hotkeys object linked with location .FavoriteHotkey ; hotkey to launch this favorite)
* .FavoriteLaunchWith ; executable to use to launch the document, URL or FTP site instead of the default executable (8)
* .FavoriteLoginName ; login name for FTP favorite (pipe replace with special code in ini file) (9)
* .FavoritePassword ; password for FTP favorite (10)
* .FavoriteGroupSettings ; coma separated values for group restore settings (11)
   ; 1 boolean value (replace existing Explorer windows if true, add to existing Explorer Windows if false)
   ; 2 delay in milliseconds to insert between each favorite to restore
   ; 3 delay in milliseconds to insert between each retries of Explorer launch
* .FavoriteFtpEncoding ; encoding of FTP username and password, 0 do not encode, 1 encode
* .SubMenu ; when FavoriteType is "Menu" or "Group", menu object, not saved in ini file
  * .SubMenu.MenuPath ; when FavoriteType is "Menu" or "Group", full path to the submenu (including localized main menu name, "Main > Sub1 > Sub2"), not saved in ini file
  * .SubMenu.MenuType ; "Menu" or "Group" ("Menu" can include any type of favorite and submenus, "Group" can contain only some favorite types and no submenu)

### Favorites in QuickAccessPopup.ini
* Section: [Favorites]
* Name: FavoriteN= where N is a number starting at 1 and necessarily consecutive (reading stops at first missing N)
* One favorite line: infos delimited by | (pipe), real pipes replaced with escape code "Ð¡þ€" in ini file for all except 1, 7 and 8
* Favorite line infos:
  * 1 FavoriteType
  * 2 FavoriteName
  * 3 FavoriteLocation
  * 4 FavoriteIconResource
  * 5 FavoriteArguments
  * 6 FavoriteAppWorkingDir
  * 7 FavoriteWindowPosition
  * X (REMOVED FavoriteHotkey)
  * 8 FavoriteLaunchWith
  * 9 FavoriteLoginName
  * 10 FavoritePassword
  * 11 FavoriteGroupSettings

Example:
```
[Favorites]
Favorite1=FavoriteType|FavoriteName|FavoriteLocation|FavoriteIconResource|FavoriteArguments|FavoriteAppWorkingDir|FavoriteWindowPosition|FavoriteLaunchWith|FavoriteLoginName|FavoritePassword
Favorite2=Folder|Windows|C:\Windows|C:\Windows\System32\shell32.dll,298||||
Favorite3=...
```

## Menus and Groups

### Menus and Groups in QuickAccessPopup.ini
* Inserted in Favorites (FavoriteN) with the FavoriteType "Menu" or "Group"
* Start: a favorite of type "Menu" or "Group" starts a new menu under the current menu
* End: an empty favorite of type "Z" ends a submenu (menu or group) and returns to the parent menu

### Separators
* Line separator: a favorite of type "X", insert a line sperator in the current menu
* Column break: favorite of type "K", insert a column break in the current menu

### Menu Objects Model
* g_objMainMenu: object of menu structure entry point
  * g_objMainMenu.MenuPath: localized name of the main menu ("Main") (see language constant lMainMenuName)
  * g_objMainMenu.MenuType: "Menu" (to distinguish from "Group" type)
* Menu object
  * .MenuPath: path from main menu to the current submenus, delimited with " > " (see constant g_strMenuPathSeparator), example: "Main > Sub1 > Sub1.1"
  * .MenuType: "Menu" or "Group" ("Menu" can include any type of favorite and submenus, "Group" can contain only some favorite types and no submenu)
  * [1]: back link, pointer to the parent menu ".." in all menu except main menu (where it is the first item)
	* objNewMenuBack.FavoriteType: "B" for Back link to parent menu
	* objNewMenuBack.FavoriteName: deepest menu path between parenthesis
	* objNewMenuBack.SubMenu: object linking to the patent menu
  * [2]: first favorite or submenu object in menu (see Favorite Object Model)
  * [3]: second favorite or submenu object in menu (Favorite Object Model)
  * etc.
* g_objMenuInGui: object of the menu currently in Gui
* g_objMenusIndex: index of menu paths used in Gui menu dropdown list and to access the menu object for a given menu path
* g_objQAPfeaturesInMenus: index of QAP features in menus, allowing to enbable/disable these menu items depending on various conditions
  * key: QAP feature ID (including { }
  * value: menu path(s) of menu containing this QAP feature, separated by pipe | (one QAP feature can appear in more than one menu)


## Special Folders

### Special Folder Objects (g_objSpecialFolders) definition:
  * Key: strClassIdOrPath
  * Value: objOneSpecialFolder

### Special Folder Object (objOneSpecialFolder) definition:
  * strClassIdOrPath: key to access one Special Folder object (example: g_objSpecialFolders[strClassIdOrPath]
  * objSpecialFolder.ShellConstantText: text constant used to navigate using Explorer or Dialog box? What with DOpus and TC?
  * objSpecialFolder.ShellConstantNumeric: numeric ShellSpecialFolderConstants constant 
  * objSpecialFolder.AHKConstant: AutoHotkey constant
  * objSpecialFolder.DOpusAlias: Directory Opus constant
  * objSpecialFolder.TCCommand: Total Commander constant
  * objSpecialFolder.DefaultName:
  * objSpecialFolder.DefaultIcon: icon resource name in the format "file,index"
  * objSpecialFolder.Use4NavigateExplorer:
  * objSpecialFolder.Use4NewExplorer:
  * objSpecialFolder.Use4Dialog:
  * objSpecialFolder.Use4Console:
  * objSpecialFolder.Use4DOpus:
  * objSpecialFolder.Use4TC:
  * objSpecialFolder.Use4FPc:

### Constants for "use" flags:
  * CLS: Class ID
  * SCT: Shell Constant Text
  * SCN: Shell Constant Numeric
  * DOA: Directory Opus Alias
  * TCC: Total Commander Commands

### Usage flags:
  * strUse4NavigateExplorer
  * strUse4NewExplorer
  * strUse4Dialog
  * strUse4Console
  * strUse4DOpus
  * strUse4TC
  * strUse4FPc

### Special Folders list: g_objClassIdOrPathByDefaultName
  * Key: default localized name (like "Recycle Bin" or "Corbeille")
  * Value: ClassId or path (strClassIdOrPath), saved to ini file


## QAP Features (TO REVISIT AFTER DEV)

### QAP Feature Objects (g_objQAPFeatures) definition:
  * Key: strQAPFeatureCode (including {})
  * Value: objOneQAPFeature
  * Codes: {Current Folders}, {Recent Folders}, {Clipboard}, {About}, {Support}, {Help}, {Options}, {Add This Folder}, {Copy Favorite Location} and {Settings}

### QAP Feature Object (objOneQAPFeature) definition:
  * objOneQAPFeature.LocalizedName: QAP Feature localized label (SHOULD NOT BE CHANGED ON A FAVORITE PET FAVORITE BASIS)
  * objOneQAPFeature.QAPFeatureMenuName: menu to be added to the menu (excluding the starting ":"), empty if no submenu associated to this QAP feature
  * objOneQAPFeature.QAPFeatureCommand: command to be executed when this favorite is selected (excluding the ending ":")
  * objOneQAPFeature.DefaultIcon: default icon (in the "file,index" format)
  * objOneQAPFeature.DefaultHotkey: default hotkey (string like "+^s")
  
### Constants for "use" flags:
  * NAV: Navigate
  * NEW: New Explorer
  * NOT: Not supported

### Usage flags:
  * strUse4NavigateExplorer
  * strUse4NewExplorer
  * strUse4Dialog
  * strUse4Console
  * strUse4DOpus
  * strUse4TC
  * strUse4FPc

### QAP Features list by names: g_objQAPFeaturesCodeByDefaultName
  * Key: default localized name (like "Add This Folder")
  * Value: QAP Feature code (strQAPFeatureCode) ("{default English name}", like "{Add This Folder}"), saved to ini file
  * Allow to retrieve the QAP feature code from a list of feature names in gui

### QAP Features list by codes: g_objQAPFeaturesDefaultNameByCode
  * Key: QAP Feature code (strQAPFeatureCode) ("{default English name}", like "{Add This Folder}"), saved to ini file
  * Value: default localized name (like "Add This Folder")
  * QAP features names are not saved to ini file; instead, when loading thew ini file, QAP feature's name are retrieved in the current language from this object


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

