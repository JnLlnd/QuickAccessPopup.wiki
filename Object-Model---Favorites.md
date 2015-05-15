# Object Model - Favorites

## objFavorite
* .FavoriteName     ; display name of this menu item
* .FavoriteLocation ; path for this menu item
* .MenuName ; parent menu of this menu item - do not use strMenu because lack of lMainMenuName
* .SubmenuFullName ; if menu, full name of the submenu
* .FavoriteType ; "F" folder, "D" document, "U" url, "P" sPecial, "A" application or "S" submenu
* .IconResource ; icon resource in format "iconfile,iconindex"
* .AppArguments ; application arguments
* .AppWorkingDir ; application working directory

