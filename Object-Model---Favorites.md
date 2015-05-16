# Object Model - Favorites and Menus

## Favorites

### Favorite Types
* "A" Application
* "D" Document
* "F" Folder
* "M" menu
* "S" Special
* "T" FTP
* "U" URL

### objFavorite
* .FavoriteType ; see Favorite Types
* .FavoriteName ; display name of this menu item
* .FavoriteLocation ; path, URL for this menu item
* .FavoriteIconResource ; icon resource in format "iconfile,iconindex"
* .FavoriteAppArguments ; application arguments
* .FavoriteAppWorkingDir ; application working directory
* .FavoritePositionSize ; Left,Top,Width,Height (comma delimited)

### Favorites in QuickAccessPopup.ini
* Section: [Favorites]
* Name: FavoriteN= where N is a number starting at 1 and necessarily consecutive (reading stops at first missing N)
* One favorite line: 7 infos delimited by | (pipe)
* Favorite line infos:
  * 1 FavoriteName
  * 2 FavoriteLocation
  * 3 FavoriteType
  * 4 FavoriteIconResource
  * 5 FavoriteAppArguments
  * 6 FavoriteAppWorkingDir
  * 7 FavoritePositionSize

* Menus:
  * Start: a favorite of type "M" starts a new menu under the current menu
  * End: an empty favorite of type "X" ends a submenu and returns to the parent menu
