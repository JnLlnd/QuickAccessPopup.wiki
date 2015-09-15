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
* .FavoriteWindowPosition ; Boolean,MinMax,Left,Top,Width,Height (comma delimited) (7)
   ; 0 for use default / 1 for remember, -1 Minimized / 0 Normal / 1 Maximized, Left (X), Top (Y), Width, Height; for example: "1,0,100,50,640,480"
* (REMOVED - will be replaced with hotkeys object linked with location .FavoriteHotkey ; hotkey to launch this favorite)
* .FavoriteLaunchWith ; executable to use to launch the document, URL or FTP site instead of the default executable (8)
* .FavoriteFTPLoginName ; login name for FTP favorite (pipe replace with special code in ini file) (9)
* .FavoriteFTPPassword ; password for FTP favorite (10)
* .FavoriteGroupSettings ; coma separated values for group restore settings (11)
   ; 1 boolean value (replace existing Explorer windows if true, add to existing Explorer Windows if false)
   ; 2 delay in milliseconds to insert between each favorite to restore
   ; 3 delay in milliseconds to insert between each retries of Explorer launch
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
  * 7 FavoritePositionSize
  * X (REMOVED FavoriteHotkey)
  * 8 FavoriteLaunchWith
  * 9 FavoriteFTPLoginName
  * 10 FavoriteFTPPassword
  * 11 FavoriteGroupSettings

Example:
```
[Favorites]
Favorite1=FavoriteType|FavoriteName|FavoriteLocation|FavoriteIconResource|FavoriteArguments|FavoriteAppWorkingDir|FavoritePositionSize|FavoriteLaunchWith|FavoriteFTPLoginName|FavoriteFTPPassword
Favorite2=Folder|Windows|C:\Windows|C:\Windows\System32\shell32.dll,298||||
Favorite3=...
```
