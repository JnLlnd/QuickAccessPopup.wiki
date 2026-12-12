# Object Model - Favorites

(updated for QAP v12.4.9.4 — see `class Favorites` and `class Container.Item` in `QuickAccessPopup.ahk`)

## Favorite Types

### FavoriteType system names
Favorite types are stored in the settings file (field 1) using these system names. They are listed here in the internal order used by `class Favorites`. The localized strings `DialogFavoriteTypesLabels`, `DialogFavoriteTypesShortNames`, `DialogFavoriteTypesLocationLabels` and `DialogFavoriteTypesHelpN` must follow the same order.

| # | System name | Description |
|---|---|---|
| 1 | Folder | Folder (can be a Live Folder, see fields 15-19, 22, 27-29, 31, 33-34) |
| 2 | Document | Document file |
| 3 | Application | Executable application |
| 4 | Special | Special Folder (location is the key of `o_SpecialFolders.AA`: Class ID or path) |
| 5 | URL | Web page or other URL |
| 6 | FTP | FTP site |
| 7 | QAP | QAP feature (location is the QAP feature code, like `{Settings}`) |
| 8 | Menu | Submenu (container) |
| 9 | Group | Group of favorites launched together (container) |
| 10 | Task | Task menu (container with task properties, see field 39 and [Tasks](Object-Model---Tasks)) |
| 11 | X | Menu separator (line) |
| 12 | K | Menu column break |
| 13 | B | Back to parent menu (virtual favorite, deprecated since v10) |
| 14 | Snippet | Text or macro snippet (location is the snippet content) |
| 15 | External | Shared menu stored in an external settings file (container) |
| 16 | Text | Text menu separator (label) |
| 17 | WindowsApp | Universal Windows Application (UWP) |
| 18 | QCE | Quick Clipboard Editor command (see [QCE Commands](Object-Model---QCE-Commands)) |

Also, in the settings file only:
* Z (end of a container: menu, group, task or external menu)

Containers are the types `Menu`, `Group`, `Task` and `External` (see `InStrFavoriteType("Menu|Group|External|Task", ...)` and `Container.Item.IsContainer()`).

Note: for items in dynamic menus, the FavoriteType can be the command to use when opening an item from this dynamic menu (for example `OpenDOpusLayout`).

### Favorite Types objects (o_Favorites)
* `o_Favorites := new Favorites` (replaces the former `g_arrFavoriteTypes`, `g_objFavoriteTypesLabels`, `g_objFavoriteTypesLocationLabels`, `g_objFavoriteTypesHelp`, `g_objFavoriteTypesShortNames`, etc.)
* `o_Favorites.s_SA`: simple array of `Favorites.Type` objects, in the order above
* `o_Favorites.s_saFavoriteTypesByName`: `Favorites.Type` objects by system name
* `o_Favorites.GetFavoriteTypeObject(strTypeSystemName)`: returns the `Favorites.Type` object for this system name
* `Favorites.Type` properties:
  * `.strFavoriteTypeSystemName`
  * `.strFavoriteTypeLabel` (with ampersand) / `.strFavoriteTypeLabelNoAmpersand`
  * `.strFavoriteTypeShortName`
  * `.strFavoriteTypeLocationLabel` / `.strFavoriteTypeLocationLabelNoAmpersand`
  * `.strFavoriteTypeHelp`

## Favorite Object Model (Container.Item)

Since v10, a favorite is an instance of the class `Container.Item`, created with `new Container.Item(saFavorite, oParentMenu)` where `saFavorite` is the array of values read from one ini line (see below).

All the favorite's properties are stored in the associative array `.AA` (for example `oItem.AA.strFavoriteName`). Empty values are not created in `.AA` (see `InsertItemValue()`). Property name prefixes indicate the value type: `str` string, `int` integer, `bln` boolean, `o` object, `sa` simple array, `aa` associative array.

### Properties saved in the settings file
The number at the end of each line is the field position in the ini line.

* `.strFavoriteType`: see Favorite Types (1)
* `.strFavoriteName`: display name of this menu item (2)
  * for types QAP and Special, saved empty if the name is the default name (the name is retrieved in the current language when loading)
  * names must be unique in a menu (duplicates found when loading are renamed with an error message)
* `.strFavoriteLocation`: path, URL, snippet content, QAP feature code, Special Folder key, DOpus Layout pathname or menu path (without main menu, "> Sub1 > Sub2") for this menu item (3)
  * for type Folder, the ending backslash is removed (for items saved before v10.5.3)
  * can include placeholders like `{LOC}`, `{CUR_LOC}`, `{SEL_LOC}`, `{Clipboard}`, `{Input:prompt}` or `{Now:format}` (expanded when opening the favorite)
* `.strFavoriteIconResource`: icon resource in format "iconfile,iconindex" or JLicons.dll icon name like "iconFolder" (4)
* `.strFavoriteArguments`: command-line arguments (5)
  * for containers (Menu, External, Task): menu icons size (0 default size, -1 inherited size, -2 no icon, else size in pixels)
* `.strFavoriteAppWorkingDir`: application working directory or external menu settings file location (6)
  * exception: Total Commander Hotlist target path
* `.strFavoriteWindowPosition`: Boolean,MinMax,Left,Top,Width,Height,Delay,RestoreSide/Monitor (comma delimited) (7)
  * 0 for use default / 1 for remember, -1 Minimized / 0 Normal / 1 Maximized, Left (X), Top (Y), Width, Height, Delay (default 200 ms)
  * For DOpus or TC: L Left / R Right / For Explorer: 1 Primary / 2 Secondary...; for example: "1,0,100,50,640,480,200" or "0,,,,,,,L"
* `.strFavoriteLaunchWith`: multi-purpose field depending on the favorite type (8)
  * for type Application: activate existing instance if running when equals 1 (turned off if the application has arguments)
  * for type Snippet: semi-colon separated values
    * 1 boolean (true: send snippet to current application using macro mode / else paste as raw text)
    * 2 string (prompt to display before pasting/launching the snippet)
    * 3 boolean (true: snippet is encoded, EOL and Tab processed / else raw)
    * 4 boolean (true: display snippet with fixed-font / else proportional font)
    * 5 integer (snippet display font size)
    * 6 boolean (never prompt)
    * 7 boolean (expand user and environment variables, default false)
  * for type QCE: semi-colon separated values
    * 1 boolean (copy before)
    * 2 boolean (paste after)
    * 3 integer (copy before delay in seconds)
  * for types Menu, External and Task: Adaptive menu (boolean)
  * for type Text: grey out the text separator (1 or empty)
  * for type Group: not used
  * for all other types: executable to use to launch the document, URL or FTP site instead of the default executable
* `.strFavoriteLoginName`: login name for FTP favorite (9)
* `.strFavoritePassword`: password for FTP favorite (10)
* `.strFavoriteGroupSettings`: comma separated values (11)
  * for type Group:
    * 1 boolean (replace existing Explorer windows if true, add to existing Explorer windows if false)
    * 2 string (restore folders with "Windows Explorer" or "Other": Directory Opus, Total Commander or QAPconnect)
    * 3 integer (delay in milliseconds to insert between each favorite to restore)
    * 4 boolean (display group in a submenu)
    * 5 boolean (open folders in tabs of a new window)
  * for types Menu, External and Task (since v10.4.0.9.1): menu auto sort order (0 manual, 1 name, 2 last created, 3 last edit, 4 last used, 5 usage, reverse order if negative)
  * for type External: the starting number of favorites in the external settings file (deprecated since v8.1.9.1) is not supported since v10.4 and is erased when loading
  * note: the read-only status of an external menu is stored only in its own settings file under `[Global] MenuReadOnly=0/1`
  * note: the other properties of an external menu (`MenuType`, `MenuName`, `WriteAccessUsers`, `WriteAccessMessage`, `LastModifiedFromSystem`) are also stored only in the `[Global]` section of its own settings file, not in the favorite's fields; they are written from the "Shared menu" tab of the Add/Edit Favorite dialog box when the external menu is created and, since v12.4.9.4, when it is edited if a value changed (see [Containers](Object-Model---Containers#external-shared-menus-settings-file))
* `.blnFavoriteFtpEncoding`: encoding of FTP username and password, 0 do not encode, 1 encode (12)
* `.blnFavoriteElevate`: elevate application, 0 do not elevate, 1 elevate (13)
* `.intFavoriteDisabled`: enabled and visible (0), disabled and hidden (1), enabled but hidden in menu with shortcut/hotstring still active (-1); if this is a container, all its items are disabled or hidden (14)
* `.intFavoriteFolderLiveLevels`: number of subfolders to include in submenu(s), 0 if not a Live Folder (15)
* `.blnFavoriteFolderLiveDocuments`: if true, include documents in Live Folder (16)
* `.intFavoriteFolderLiveColumns`: number of items per column in Live Folder menus, empty for no columns (17)
* `.blnFavoriteFolderLiveIncludeExclude`: if true include extensions in `strFavoriteFolderLiveExtensions`, if false exclude them (18)
* `.strFavoriteFolderLiveExtensions`: extensions of files to include or exclude in Live Folder (can be wildcards or a regex) (19)
* `.strFavoriteShortcut`: shortcut (mouse or keyboard hotkey, AHK syntax) to launch this favorite (new in v8.7.1.93) (20)
* `.strFavoriteHotstring`: hotstring to launch this favorite, in AHK format ":options:trigger" (changed in v8.7.1.96) (21)
  * see [Hotkeys](Object-Model---Hotkeys) for options
* `.strFavoriteFolderLiveSort`: two chars, sort order A or D and sort criteria 1 file name, 2 extension, 3 size or 4 modified date (22)
* `.strFavoriteSoundLocation`: path and file of sound to play when launching the favorite (23)
* `.strFavoriteDateCreated`: UTC date of creation of the favorite in QAP, in YYYYMMDDHH24MISS format, current UTC date if empty (added in v9.1.x) (24)
* `.strFavoriteDateModified`: UTC date of last modification of the favorite in QAP, in YYYYMMDDHH24MISS format, current UTC date if empty (added in v9.1.x) (25)
* `.intFavoriteUsageDb`: usage (popularity) index of this favorite from the usage database (added in v9.2; loaded only if the usage database is enabled since v11.6) (26)
  * values updated in the object model when loading the app, saved to the ini file when favorites are saved
* `.blnFavoriteFolderLiveHideIcons`: hide icons in Live Folders, default false (27)
* `.blnFavoriteFolderLiveShowHidden` and `.blnFavoriteFolderLiveShowSystem`: show hidden or system files in Live Folders, default false; saved as one integer: hidden (+1) + system (+2) (28)
* `.blnFavoriteFolderLiveHideExtensions`: hide file extensions in Live Folders, default false (29)
* `.intFavoriteOpenSubFolder`: folder to open, 0 the folder itself, else the most recently (+) or least recently (-) 1 created, 2 modified or 3 accessed subfolder (30)
* `.blnFavoriteFolderLiveRefreshManual`: refresh this Live Folder only when using the "Refresh Live Folders" command (31)
* `.strFavoriteGroupRestoreOptions`: semi-colon separated values for group members options, empty if not in a group (32)
  * 1 integer (additional delay after launching this member, in ms)
  * 2 boolean (wait for program to finish, for applications only)
  * 3 boolean (stop if the app returns an error)
  * 4 boolean (launch minimized)
* `.intFavoriteFolderLiveIconsSize`: icons size in Live Folders (same values as the menu icons size in field 5) (33)
* `.blnFavoriteFolderLiveExcludeFolders`: exclude folders in Live Folders (34)
* `.blnFavoriteDebug`: display the favorite's command instead of launching it (35)
* `.blnFavoriteAutoExec`: launch favorite or group at QAP startup (36)
* `.blnReopenAfterLaunchingItem`: for containers (Menu, Group, External, Task), reopen this menu after launching items (37)
* `.strAdaptiveMenuConditions`: for items in an adaptive menu, pipe-separated list of conditions (38)
  * the item is shown only if one condition matches the target window (or the parent window of a dialog box)
  * each condition is a substring matched against the window title, class and process name, or only one of them with the prefixes "title:", "class:" or "process:" (see `MeetConditions()`)
* Task properties: for type Task only, semi-colon separated sub-values in a fixed order (future values added at the end) (39)
  * 1 `.strTaskStartDate`: start date and time (local time, YYYYMMDDHH24MISS)
  * 2 `.strTaskDueDate`: due date and time (local time, YYYYMMDDHH24MISS; a time of 000000 means the end of the due day)
  * 3 `.strTaskStatus`: "Upcoming", "InProgress", "Overdue", "Done" or "Abandoned"; Done and Abandoned are set by the user, the other statuses are updated automatically according to the dates (see `UpdateTaskStatus()`)
  * 4 `.strTaskCategory`: category (free text, "|" and ";" not allowed)
  * 5 `.strTaskEndDate`: date and time when the task was set as Done or Abandoned
  * 6 `.blnTaskLaunchAll`: add the "Launch all items" command to the task menu (1 or empty, added in v12.4.9.2)
  * 7 `.blnTaskPinned`: show the task at the top of the Main menu, with the prefix `g_strPinnedTaskPrefix` (1 or empty, added in v12.4.9.2); in collaborative or centralized Shared menus, saved empty: the pinned state is specific to each user and saved in the `[TasksPinned]` section of the user's settings file (v12.4.9.3, see [Tasks](Object-Model---Tasks#pinned-tasks-in-shared-menus))
  * 8 `.blnTaskNoMarkDone`: remove the "✓ Mark as done" command from the task menu (1, or empty or 0 to keep it, added in v12.4.9.3)
* `.strFavoriteNotes`: multi-line notes for all favorite types, included in search; end-of-lines, tabs and backticks are encoded as in snippets (40)

### Container links (not saved)
* `.oParentMenu`: `Container` object of the menu containing this item
* `.oSubMenu`: for containers (Menu, Group, External, Task), the `Container` object of the submenu (see [Containers](Object-Model---Containers))
* `.oGroupSubMenu`: for groups displayed in a submenu, a copy of the group as a regular menu

### Other properties not saved
* `.blnFavoritePseudo`: for favorites in dynamic menus that are not "real" favorites and could not be edited if not found
* `.strFavoriteDateLastUsed`: date (local, not UTC) of last launch of this favorite from the QAP menu, from the usage database
* Snippet options extracted from `.strFavoriteLaunchWith`: `.blnSnippetMacroMode`, `.strSnippetPrompt`, `.blnSnippetNeverPrompt`, `.blnSnippetExpandEnvVars`
* QCE options extracted from `.strFavoriteLaunchWith`: `.blnQCECommandCopyBefore`, `.blnQCECommandPasteAfter`, `.intQCECommandCopyBeforeSeconds`
* `.aaTemp` (outside `.AA`): temporary values used while opening a favorite (for example `.aaTemp.saFavoriteWindowPosition`, `.aaTemp.strLocationWithPlaceholders`)

### Main methods
* `BackupItem()`, `IsContainer()`, `IsSeparator()`
* `OpenFavorite()` and the opening methods it calls: `OpenFolder()`, `OpenGroup()`, `PasteSnippet()`, `LaunchApplication()`, `LaunchWindowsApp()`, `ActivateRunningApplication()`, `NavigateFullLocation()`, `LaunchFullLocation()`, `SetWindowPosition()`, `OpenFavoritePlaySound()`, etc.
* `GetDefaultIcon4Type()`, `GetItemTypeLabelForList()`, `GetUniqueName()`
* `UpdateMenusPathAndLocation()`: update the paths of a container and its items when moved or copied
* Usage database: `CollectUsageDb()`, `GetUsageDbFavoriteUsage()`, `GetUsageDbFavoriteDateLastUsed()`
* Gui: `LoadLineInGui()`, `GetGuiLineValues()`, `GetHotkeyColumnContent()`
* Search and replace: `SearchAndReplaceFound()`, `SearchAndReplaceExecute()`
* Checks: `LocationBroken()`, `LinkBroken()`, `FavoriteIsNotEditable()`, `FileExistIfMust()`

### Removed properties
* `FavoriteHotkey`: replaced by `strFavoriteShortcut` in v8.7.1.93 (its field was removed from the ini line)
* `FavoriteFtpEncoding` as a user option: removed in v6.0.6 because always encoded (field 12 is kept)

## Favorites in QuickAccessPopup.ini
* The settings file is encoded in UTF-16 LE
* Section: `[Favorites]` (the previous content is kept in section `[Favorites-Backup]` when favorites are saved)
* Name: `FavoriteN=` where N is a number starting at 1 (or more in an external menu) and necessarily consecutive (reading stops at the first missing N)
* Containers: a favorite of type Menu, Group, Task or External starts a container; an item of type Z ends it (the content of External menus is saved in their own settings file)
* One favorite line: 40 values, each followed by a `|` (pipe); lines saved by older versions can have fewer values
* Real pipes are replaced with the escape code `Ð¡þ€` (`g_strEscapePipe`) in fields 2, 3, 5, 6, 9, 10, 21, 23, 38 and 40 (not in field 39, where "|" is not allowed)
* Favorite line fields:
  * 1 strFavoriteType
  * 2 strFavoriteName
  * 3 strFavoriteLocation
  * 4 strFavoriteIconResource
  * 5 strFavoriteArguments
  * 6 strFavoriteAppWorkingDir
  * 7 strFavoriteWindowPosition
  * 8 strFavoriteLaunchWith
  * 9 strFavoriteLoginName
  * 10 strFavoritePassword
  * 11 strFavoriteGroupSettings
  * 12 blnFavoriteFtpEncoding
  * 13 blnFavoriteElevate
  * 14 intFavoriteDisabled
  * 15 intFavoriteFolderLiveLevels
  * 16 blnFavoriteFolderLiveDocuments
  * 17 intFavoriteFolderLiveColumns
  * 18 blnFavoriteFolderLiveIncludeExclude
  * 19 strFavoriteFolderLiveExtensions
  * 20 strFavoriteShortcut
  * 21 strFavoriteHotstring
  * 22 strFavoriteFolderLiveSort
  * 23 strFavoriteSoundLocation
  * 24 strFavoriteDateCreated
  * 25 strFavoriteDateModified
  * 26 intFavoriteUsageDb
  * 27 blnFavoriteFolderLiveHideIcons
  * 28 blnFavoriteFolderLiveShowHidden (+1) + blnFavoriteFolderLiveShowSystem (+2)
  * 29 blnFavoriteFolderLiveHideExtensions
  * 30 intFavoriteOpenSubFolder
  * 31 blnFavoriteFolderLiveRefreshManual
  * 32 strFavoriteGroupRestoreOptions
  * 33 intFavoriteFolderLiveIconsSize
  * 34 blnFavoriteFolderLiveExcludeFolders
  * 35 blnFavoriteDebug
  * 36 blnFavoriteAutoExec
  * 37 blnReopenAfterLaunchingItem
  * 38 strAdaptiveMenuConditions
  * 39 Task properties (strTaskStartDate;strTaskDueDate;strTaskStatus;strTaskCategory;strTaskEndDate;blnTaskLaunchAll;blnTaskPinned;blnTaskNoMarkDone)
  * 40 strFavoriteNotes

Example:
```
[Favorites]
Favorite1=Menu|My menu|> My menu|iconSubmenu||||||||||||||||||||20261201143000|20261201143000||||||||||||||||
Favorite2=Folder|Windows|C:\Windows|iconFolder|||0,,,,,,|||||||||||||||||20261201143000|20261201143000||||||||||||||||
Favorite3=Z
Favorite4=...
```
