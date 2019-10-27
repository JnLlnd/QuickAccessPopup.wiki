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
* Snippet
* Text (Text Menu Separator)
* WindowsApp (Universal Applications / UWP)

(v10 note: for items in dynamic menus, the FavoriteType can be the command to use when opening an item from this dynamic menu.)

* Menu
* Group
* External

* X (Menu Separator)
* K (Menu Column Break)

Also:
* B (Back to parent menu, virtual favorite)
* Z (End of menu in ini file)

### Favorite Types Localized Labels
* g_objFavoriteTypesLabels
* Key: Favorite Type
* Value: Localized name

### Favorite Object Model (objFavorite)
* .FavoriteType ; see Favorite Types (1)
* .FavoriteName ; display name of this menu item (2)
* .FavoriteLocation ; path, URL, snippet content, DOpus Layout pathname or menu path (without main menu, "> Sub1 > Sub2") for this menu item (3)
* .FavoriteIconResource ; icon resource in format "iconfile,iconindex" (4)
* .FavoriteArguments ; command-line arguments (5)
* .FavoriteAppWorkingDir ; application working directory or external menu settings file location (6)
* .FavoriteWindowPosition ; Boolean,MinMax,Left,Top,Width,Height,Delay,RestoreSide/Monitor (comma delimited) (7)
   ; 0 for use default / 1 for remember, -1 Minimized / 0 Normal / 1 Maximized, Left (X), Top (Y), Width, Height, Delay (default 200 ms),
   ; For DOpus or TC: L Left / R Right / For Explorer: 1 Primary / 2 Secondary...; for example: "1,0,100,50,640,480,200" or "0,,,,,,,L"
* (REMOVED - replaced by .FavoriteShortcut) .FavoriteHotkey ; hotkey to launch this favorite
* .FavoriteLaunchWith (8)
   ; This field became a "multi-purpose" parameter...
   ; for type Application: activate existing instance if running when equals 1
   ; for type Snippet: semi-colon separated values
   ; 1 boolean (true: send snippet to current application using macro mode / else paste as raw text)
   ; 2 prompt (pause prompt before pasting/launching the snippet)
   ; 3 boolean (true: display snippet with EOL and Tab processed / else display snippet raw)
   ; 4 boolean (true: display snippet with fixed-font / else display with default proportional font)
   ; 5 integer (snippet display font size)
   ; for all other types: executable to use to launch the document, URL or FTP site instead of the default executable
* .FavoriteLoginName ; login name for FTP favorite (pipe replace with special code in ini file) (9)
* .FavoritePassword ; password for FTP favorite (10)
* .FavoriteGroupSettings ; coma separated values for group restore settings (11)
   ; For type Group:
   ; 1 boolean value (replace existing Explorer windows if true, add to existing Explorer Windows if false)
   ; 2 restore folders with "Windows Explorer" or "Other" (Directory Opus, Total Commander or FPconnect)
   ; 3 delay in milliseconds to insert between each favorite to restore
   ; For type External:
   ; integer starting number of favorites in external settings file (DEPRECATED since v8.1.9.1 - supported but removed from add/edit favorite dialog box)
   ; (note: boolean value read-only of external menu is stored only in its settings ini file itself under [Global] MenuReadOnly=0/1)
* .FavoriteFtpEncoding ; encoding of FTP username and password, 0 do not encode, 1 encode (12)
* .FavoriteElevate ; elevate application, 0 do not elevate, 1 elevate (13)
* .FavoriteDisabled ; favorite enabled and visible (0), disabled+hidden (1), enabled but hidden in menu and shortcut/hotstring active (-1), can be a submenu then all subitems are disabled or hidden (14)
* .FavoriteFolderLiveLevels ; integer value, number of subfolders to include in submenu(s), 0 if not a live folder (15)
* .FavoriteFolderLiveDocuments ; boolean value, if true include documents in live folder (16)
* .FavoriteFolderLiveColumns ; number of items per column in live folder menus, empty for no columns (17)
* .FavoriteFolderLiveIncludeExclude ; boolean value, if true include extensions in FavoriteFolderLiveExtensions, if false exclude them (18)
* .FavoriteFolderLiveExtensions ; extensions of files to include or exclude in live folder (19)
* .FavoriteShortcut ; (new in v8.7.1.93) shortcut (mouse or keyboard hotkey) to launch this favorite (20)
* .FavoriteHotstring ; (new in v8.7.1.94) hotstring to launch this favorite and options, format: "trigger:options" (21)
   ; options: "c" case sensitive (default off), "*" ending character not required (default off), "k" keep hotstring (default off)
* .FavoriteFolderLiveSort ; two chars: sort order A or D and sort criteria 1 file name, 2 extension, 3 size or 4 modified date (22)
* .FavoriteSoundLocation ; path and file of sound to play when launching the favorite (23)
* .FavoriteDateCreated ; UTC date of creation of the favorite in QAP, in YYYYMMDDHH24MISS format (added in v9.1.x) (24)
* .FavoriteDateModified ; UTC date of last modification of the favorite in QAP, in YYYYMMDDHH24MISS format (added in v9.1.x) (25)
* .FavoriteUsageDb ; level of usage of this favorite (TBD - combo of occurrences in Recent Items and launches from QAP menu) (added in v9.2) (26)
   ; (note: values updated in object model when loading the app, saved to ini file when saves favorites, or when exit if user never saved favorites)
* .FavoriteFolderLiveHideIcons ; hide icons in live folders, default false (27)
* .FavoriteFolderLiveShowHiddenSystem ; show hidden (+1) or system (+2) files in live folders, default 0+0 (28)
* .blnFavoriteFolderLiveHideExtensions ; hide file extrension in live folders, default false (29)

* .SubMenu ; when FavoriteType is "Menu" or "Group", menu object, not saved in ini file
  * .SubMenu.MenuPath ; when FavoriteType is "Menu" or "Group", full path to the submenu (including localized main menu name, "Main > Sub1 > Sub2"), not saved in ini file
  * .SubMenu.MenuType ; "Menu" or "Group" ("Menu" can include any type of favorite and submenus, "Group" can contain only some favorite types and no submenu)
  * .SubMenu.MenuExternalPath ; path to external settings ini file
(removed in v6.0.6 because should always be encoded : * .FavoriteFtpEncoding ; encoding of FTP username and password, 0 do not encode, 1 encode)

### Favorite properties not saved
* .FavoritePseudo ; for favorites in dynamic menus that are not "real" favorites and could not be edited if not found

### Favorites in QuickAccessPopup.ini
* Section: [Favorites]
* Name: FavoriteN= where N is a number starting at 1 (or more in an external menu) and necessarily consecutive (reading stops at first missing N)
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
  * 12 FavoriteFtpEncoding
  * 13 FavoriteElevate
  * 14 FavoriteDisabled
  * 15 FavoriteFolderLive
  * 16 FavoriteFolderLiveDocuments
  * 17 FavoriteFolderLiveColumns
  * 18 FavoriteFolderLiveIncludeExclude
  * 19 FavoriteFolderLiveExtensions
  * 20 FavoriteShortcut
  * 21 FavoriteHotstring
  * 22 FavoriteFolderLiveSort
  * 23 FavoriteSoundLocation
  * 24 FavoriteDateCreated
  * 25 FavoriteDateModified
  * 26 FavoriteUsageDb
  * 27 FavoriteFolderLiveShowIcons
  * 28 FavoriteFolderLiveShowHiddenSystem
  * 29 blnFavoriteFolderLiveShowExtensions

Example:
```
[Favorites]
Favorite1=FavoriteType|FavoriteName|FavoriteLocation|FavoriteIconResource|FavoriteArguments|FavoriteAppWorkingDir|FavoriteWindowPosition|FavoriteLaunchWith|FavoriteLoginName|FavoritePassword|FavoriteGroupSettings
Favorite2=Folder|Windows|C:\Windows|C:\Windows\System32\shell32.dll,298|||||||
Favorite3=...
```
