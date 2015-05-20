# Object Model - Favorites and Menus

## Favorites

### Favorite Types
* "A" Application
* "D" Document
* "F" Folder
* "M" menu
* "Q" Quick Access Popup Feature
* "S" Special
* "T" FTP
* "U" URL

Also:
* "B" Back to parent menu (virtual favorite)
* "X" End of menu (in ini file)

### Favorite Object Model (objFavorite)
* .FavoriteType ; see Favorite Types
* .FavoriteName ; display name of this menu item
* .FavoriteLocation ; path, URL for this menu item
* .FavoriteIconResource ; icon resource in format "iconfile,iconindex"
* .FavoriteAppArguments ; application arguments
* .FavoriteAppWorkingDir ; application working directory
* .FavoritePositionSize ; Left,Top,Width,Height (comma delimited)
* .FavoriteHotkey ; hotkey to launch this favorite

### Favorites in QuickAccessPopup.ini
* Section: [Favorites]
* Name: FavoriteN= where N is a number starting at 1 and necessarily consecutive (reading stops at first missing N)
* One favorite line: 7 infos delimited by | (pipe)
* Favorite line infos:
  * 1 FavoriteType
  * 2 FavoriteName
  * 3 FavoriteLocation
  * 4 FavoriteIconResource
  * 5 FavoriteAppArguments
  * 6 FavoriteAppWorkingDir
  * 7 FavoritePositionSize
  * 8 FavoriteHotkey

Example:
```
[Favorites]
Favorite1=FavoriteType|FavoriteName|FavoriteLocation|FavoriteIconResource|FavoriteAppArguments|FavoriteAppWorkingDir|FavoritePositionSize|FavoriteHotkey
Favorite2=F|Windows|C:\Windows|C:\Windows\System32\shell32.dll,298||||
Favorite3=...
```

## Menus

### Menus in QuickAccessPopup.ini
* Inserted in Favorites (FavoriteN) with the FavoriteType "M"
* Start: a favorite of type "M" starts a new menu under the current menu
* End: an empty favorite of type "X" ends a submenu and returns to the parent menu

### Separators
* Line separator: an empty favorite of type "" and of text "----------------" (see language constant lMenuSeparator) insert a line sperator in the current menu
* Column break: an empty favorite of type "" and of text "=== column ===" (see language constant lMenuColumnBreak) insert a column break in the current menu

### Menu Objects Model
* Menu object
  * .MenuPath: path from main menu to the current submenus, delimited with " > " (see language constant lGuiSubmenuSeparator), example: "Main > Sub1 > Sub1.1"
  * [1]: first favorite or submenu object in menu (see Favorite Object Model)
  * [2]: second favorite or submenu object in menu (Favorite Object Model)
  * etc.
* g_objMainMenu: object of menu structure entry point
  * g_objMainMenu.MenuPath: localized name of the main menu ("Main") (see language constant lMainMenuName)
* g_objMenuInGui: object of menu currently in Gui
* g_objMenuIndex: index of menu path used in Gui menu dropdown list
