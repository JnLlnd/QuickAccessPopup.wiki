## Menus and Groups

(this page has not been updated for QAP v10 yet.)

### Notes for a future update
* use Container object for search result with additional fields:
  * .strMenuPath resued for search filter
  * .blnFavoritesListFilterExtended for extended search
  * .oStartingMenu for root of search
  * .intLastSearchPosition to remember position in search result when using prev/next arrows
  * .intSearchPositionBeforeEdit to restore position after edited favorite is saved or canceled

### Menus and Groups in QuickAccessPopup.ini
* Inserted in Favorites (FavoriteN) with the FavoriteType "Menu", "Group" or "External"
* Start: a favorite of type "Menu", "Group" or "External" starts a new menu under the current menu
* End: an empty favorite of type "Z" ends a submenu (menu, group or external) and returns to the parent menu

### Separators
* Line separator: a favorite of type "X", insert a line sperator in the current menu
* Column break: favorite of type "K", insert a column break in the current menu

### Menu Objects Model
* g_objMainMenu: object of menu structure entry point
  * g_objMainMenu.MenuPath: localized name of the main menu ("Main") (see language constant lMainMenuName)
  * g_objMainMenu.MenuType: "Menu" (to distinguish from "Group" or "External" type)
* Menu object
  * .MenuPath: path from main menu to the current submenus, delimited with " > " (see constant g_strMenuPathSeparator), example: "Main > Sub1 > Sub1.1"
  * .MenuType: "Menu", "Group" or "External" ("Menu" can include any type of favorite and submenus, "Group" can contain only some favorite types and no submenu)
  * .MenuLoaded (in Containers class .MenuExternalLoaded: true if the external menu was loaded, false if not loaded or not an external menu
  * .MenuExternalPath: path to external settings ini file
  * .MenuExternalLastModifiedFromSystem: if true (v9.1+) modification timestamp taken from system and adjusted to UTC (needed for users of Dropbox, etc.) if false use file timestamp from file (OK for file servers)
  * .MenuExternalLastModifiedWhenLoaded: timestamp of last modification of menu when external menu loaded, if MenuExternalLastModifiedFromSystem time is adjusted to UTC
  * .MenuExternalLastModifiedNow: current timestamp of last modification of menu, if MenuExternalLastModifiedFromSystem time is adjusted to UTC
  * [1]: back link, pointer to the parent menu ".." in all menu (where it is the first item) except in main menu 
	* objNewMenuBack.FavoriteType: "B" for Back link to parent menu
	* objNewMenuBack.FavoriteName: deepest menu path between parenthesis
	* objNewMenuBack.SubMenu: object linking to the parent menu
  * [2]: first favorite or submenu object in menu (see Favorite Object Model)
  * [3]: second favorite or submenu object in menu (see Favorite Object Model)
  * etc.
* g_objMenuInGui: object of the menu currently in Gui
* g_objMenusIndex: index of menu paths used in Gui menu dropdown list and to access the menu object for a given menu path
* g_objQAPfeaturesInMenus: index of QAP features in menus, allowing to enbable/disable these menu items depending on various conditions
  * key: QAP feature ID (including { })
  * value: menu path(s) of menu containing this QAP feature, separated by pipe | (one QAP feature can appear in more than one menu)

### Group Settings
* See ".FavoriteGroupSettings" in Object Model - Favorites

### Live Folders Menus
* Excerpt from Favorite Folder when option "Live Folder" is checked
  * .FavoriteFolderLiveLevels ; integer value, number of subfolders to include in submenu(s), 0 if not a live folder (15)
  * .FavoriteFolderLiveDocuments ; boolean value, if true include documents in live folder (16)
  * .FavoriteFolderLiveColumns ; number of items per column in live folder menus, empty for no columns (17)
  * .FavoriteFolderLiveIncludeExclude ; boolean value, if true include extensions in FavoriteFolderLiveExtensions, if false exclude them (18)
  * .FavoriteFolderLiveExtensions ; extensions of files to include or exclude in live folder (19)
* Menu Object for Live Folder
  * objNewMenu.IsLiveMenu ; true if this is a Live Folder Menu
  * objNewMenu.LiveMenuParentPath ; path to Live Folder Menu parent menu "Main > Etc..."
  * objNewMenu.LiveMenuParentPosition ; position of Live Folder in parent menu
  * objNewMenu.MenuPath ; Live Folder Menu path (example: "Main > Etc. > Live Folder")
  * objNewMenu.MenuType ; "Menu", will be handled like regular menus when building menu
  * Note 1: objNewMenu includes a "fake" back menu (not shown in menu and never accessed in Settings)
  * Note 2: objNewMenu include a "self" Live Folder item pointing to the live folder itself

### External Menus
* Ini file values
  * (see: https://www.quickaccesspopup.com/shared-menus-advanced-users/)
  * [Global]
  * MenuName=HR Resources Menu
  * WriteAccessUsers=Mary,Jean
  * WriteAccessMessage=Please contact Mary at HR for suggestions about the HR shared menu.
  * MenuReservedBy=
  * MenuType=3 ; 1 Personal (default), 2 Collaborative, 3 Centralized
  * LastModified=20170316093906
  