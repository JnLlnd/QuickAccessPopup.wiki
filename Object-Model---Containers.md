# Object Model - Containers

(updated for QAP v12.4.9.4 — see `class Containers` and `class Container` in `QuickAccessPopup.ahk`; this page replaces the former "Menus and groups" page)

A container is a menu, a group, a task, a shared (external) menu or a search result. Since v10, each container is an instance of the class `Container`, and the favorites it contains are instances of `Container.Item` (see [Favorites](Object-Model---Favorites)).

## Containers index (o_Containers)
* `o_Containers := new Containers()` (replaces the former `g_objMenusIndex`)
* `o_Containers.AA`: index of all containers by menu path
  * key: menu path (like "Main > Sub1 > Sub1.1") or, for dynamic menus, the localized menu name (like `o_L["MenuClipboard"]`, `o_L["MenuCurrentFolders"]`, `o_L["MenuSwitchFolderOrApp"]`, `o_L["MenuLastActions"]`, `o_L["TCMenuName"]`, `o_L["DOpusMenuName"]`)
  * value: `Container` object
  * used for the menus dropdown list in the Customize window and to get the container object for a given menu path
* A container is added to the index when created with the action "init" (default); backups and temporary containers are not indexed (see `RestoreContainersIndex()`)

## Main containers
* `o_MainMenu`: entry point of the menu structure (replaces `g_objMainMenu`), created with `new Container("Menu", o_L["MainMenuName"], , , , , true, true)`; its menu path is the localized name of the main menu ("Main")
* `o_MenuInGui`: container currently displayed in the Customize window (replaces `g_objMenuInGui`); can be a search result container
* `g_saSubmenuStackPrev` / `g_saSubmenuStackNext`: stacks of containers for the previous/next arrows in the Customize window

## Container Object Model (Container)

A container is created with:
```
new Container(strType, strContainerName, intAutoSort := 0, oParentMenu := "", strAction := "init", blnDoubleAmpersands := false
	, blnCheckDuplicates := false, blnMenuEditable := false, blnIsDynamicMenu := false, blnIsAdaptiveMenu := false)
```

* `.SA`: simple array of the container's items (`Container.Item` objects), in menu order
  * the first item is the first favorite of the menu (the virtual "B" back item used before v10 is not used anymore)
* `.AA`: associative array of the container's properties
* `Container.s_intMenuShortcutNumber`, `Container.s_intOriginalPositionInResult`: static counters (numeric menu shortcuts, search result order)

### Container types (.AA.strMenuType)
* "Menu": can include any type of favorite and submenus (also used for dynamic menus and Live Folder menus)
* "Group": can contain only some favorite types and no submenu; launches all its items
* "Task": like a menu, with task properties; the task properties (`strTask*`) are stored only in the `Container.Item` of the task (use `GetContainerItem()` to access them from the container); see [Tasks](Object-Model---Tasks)
* "External": shared menu loaded from an external settings file; can include any type of favorite and submenus
* "Search": search result for the Customize window or Quick Launch (not saved, no parent menu)

### Properties of all containers
* `.strMenuType`: see container types above
* `.strMenuPath`: path from the main menu to this container, delimited with " > " (see `g_strMenuPathSeparator` and `g_strMenuPathSeparatorWithSpaces`), example: "Main > Sub1 > Sub1.1"
  * for groups, the path ends with the group indicator " «»" (`g_strGroupIndicatorPrefix` « and `g_strGroupIndicatorSuffix` »; the prefix is not allowed in item names)
  * for dynamic menus and the main menu: the menu name as-is
  * empty for search result containers
  * the Windows limit of 259 characters for menu names applies to menu paths
* `.oParentMenu`: parent `Container` object (empty for the main menu, dynamic menus and search results)
* `.intMenuAutoSort`: menu auto sort order (0 manual, 1 name, 2 last created, 3 last edit, 4 last used, 5 usage, reverse order if negative); saved in field 11 of the container's item (see [Favorites](Object-Model---Favorites))
* `.intCurrentSortCriteria`: sort criteria currently applied
* `.intMenuIconsSize`: icons size in this menu (default from Options, updated from the container item's `strFavoriteArguments` when building the menu)
* `.blnDoubleAmpersands`: when building the menu, replace "&" with "&&" (used in some dynamic menus and Live Folders)
* `.blnCheckDuplicates`: check duplicate favorite names when loading the menu from the ini file
* `.blnMenuEditable`: add the "Customize this menu" item and the items counter
* `.blnIsDynamicMenu`: true for menus built dynamically (not from the favorites)
* `.blnIsAdaptiveMenu`: items of this menu are shown only if their conditions are met (see `strAdaptiveMenuConditions` in [Favorites](Object-Model---Favorites)); saved in field 8 of the container's item
* `.blnReopenAfterLaunchingItem`: reopen this menu after launching an item (Menu, Group, External and Task); saved in field 37 of the container's item

### Properties of groups
* `.strFavoriteGroupSettings`: copy of field 11 of the group's item (see [Favorites](Object-Model---Favorites)), split into:
  * `.blnGroupReplaceWindows`: replace existing Explorer windows if true, add to existing Explorer windows if false
  * `.strGroupRestoreWithExplorerOrOther`: restore folders with "Windows Explorer" or "Other" (Directory Opus, Total Commander or QAPconnect)
  * `.intGroupRestoringDelay`: delay in milliseconds between each favorite to restore
  * `.blnGroupInMenu`: display the group in a submenu (see Groups displayed in a submenu below)
  * `.blnGroupAddNewWindow`: open folders in tabs of a new window

### Properties of external (shared) menus
* `.strMenuExternalSettingsPath`: path of the external settings file
* `.blnMenuExternalLoaded`: true if the external menu was loaded, false if not loaded (file unavailable, reading error or external menu under another external menu)
* `.strMenuExternalLastModifiedWhenLoaded`: value of `[Global] LastModified` when the external menu was loaded
* `.strMenuExternalLastModifiedNow`: current value of `[Global] LastModified`
* `.strMenuExternalLastModifiedFromNetworkOrCoud`: value of `[Global] LastModifiedFromSystem`; if true (v9.1+), the modification timestamp is taken from the system and adjusted to UTC (needed for Dropbox, etc.), else the file timestamp is used (OK for file servers)
* `.blnNeedSave`: the external menu was changed and must be saved
* `.intMenuExternalType`: value of `[Global] MenuType` (1 Personal, 2 Collaborative, 3 Centralized; 1 if empty), read when the external menu is loaded and updated when the type is changed in the Edit Favorite dialog box (used by `TaskPinnedLocalKey()`, see [Tasks](Object-Model---Tasks))

### Properties of Live Folder menus
* Live Folder menus are containers of type "Menu" built when the menu is built (see `BuildLiveFolderMenu()`), from the Live Folder options of the folder favorite (fields 15-19, 22, 27-29, 31, 33-34 in [Favorites](Object-Model---Favorites))
* `.blnIsLiveMenu`: true if this is a Live Folder menu
* `.strLiveFolderParentPath`: path of the menu containing the top Live Folder favorite
* `.intLiveFolderParentPosition`: position of the top Live Folder favorite in its parent menu
* The first item is a "self" item pointing to the Live Folder itself, followed by a separator, the subfolders (as Live Folders with one level less), a separator and the files
* The number of items in all Live Folders is limited by `g_intNbLiveFolderItemsMax`

### Properties of search result containers
* Created with `new Container("Search", o_L["GuiSearchResultTitle"], , "nomenu")`; items are references to the original items (not copies)
* `.oStartingMenu`: container where the search starts (root of the search)
* `.blnFavoritesListFilterExtended`: extended search (also search in type, hotkey, hotstring, location, arguments, working directory, launch with, login, password, sound, notes and menu path)
* `.intLastSearchPosition`: position in the search result, remembered when using the previous/next arrows
* `.intSearchPositionBeforeEdit`: position restored after the edited favorite is saved or canceled
* Item properties added in search results: `.intSearchItemPositionInOriginalMenu` (position in the original container) and `.intSearchItemOriginalPositionInResult` (original order in the search result)
* Special search strings: `{All}`, `{NotInDatabase}`, `{BrokenLocations}`, `{BrokenLinks}` and `{AutoExec}`

### Properties used in the Customize window
* `.intMenuLastPosition`: position of the focused item, to restore it when coming back to this menu
* `.intCurrentSortColumn`: column used to sort the list

## Containers in QuickAccessPopup.ini
* Containers are saved in the `[Favorites]` section, inserted in the favorites (`FavoriteN=`):
  * Start: a favorite of type "Menu", "Group", "Task" or "External" starts a new container under the current container
  * End: a favorite of type "Z" ends the container and returns to the parent container
* The properties of a container are saved in its item (the favorite starting the container): name (2), menu path in location (3, without main menu, like "> Sub1 > Sub2"), icon (4), menu icons size (5), external settings file path (6), adaptive menu (8), group settings or auto sort order (11), reopen after launching item (37), task properties (39) and notes (40) (see [Favorites](Object-Model---Favorites))
* External menus: only the item of type "External" is saved in the main settings file; the content of the menu is saved in the external settings file, starting at `Favorite1` (since v8.1.9.1) and ending with a "Z" item

Example:
```
[Favorites]
Favorite1=Folder|Windows|C:\Windows|iconFolder|...
Favorite2=Menu|Sub1|> Sub1|iconSubmenu|...
Favorite3=Folder|Temp|C:\Temp|iconFolder|...
Favorite4=Z
Favorite5=Group|My group|> My group «»|iconGroup|...
Favorite6=Folder|Documents|%UserProfile%\Documents|iconFolder|...
Favorite7=Z
Favorite8=X
Favorite9=Z
```

### Separators
* Line separator: a favorite of type "X" inserts a line separator in the current menu (a separator after a column break is not saved)
* Column break: a favorite of type "K" inserts a column break in the current menu
* Text separator: a favorite of type "Text" inserts a text label in the current menu (can be greyed out, see field 8 in [Favorites](Object-Model---Favorites))

## External (shared) menus settings file
* The external settings file has its own `[Favorites]` section and a `[Global]` section with these values (see https://www.quickaccesspopup.com/shared-menus-advanced-users/):
```
[Global]
MenuName=HR Resources Menu
MenuType=3 ; 1 Personal (default), 2 Collaborative, 3 Centralized
WriteAccessUsers=Mary,Jean
WriteAccessMessage=Please contact Mary at HR for suggestions about the HR shared menu.
MenuReservedBy=
MenuReadOnly=0
LastModified=20170316093906
LastModifiedFromSystem=1
```
* `MenuReservedBy`: user locking the menu while it is edited, in the format "ComputerName (UserName)" in Personal menus and "UserName (ComputerName)" in Collaborative or Centralized menus; the lock is released when loading if it belongs to the current user (see `ExternalMenuAvailableForLock()`)
* Writing the `[Global]` values (`MenuType`, `MenuName`, `WriteAccessUsers`, `WriteAccessMessage`, `LastModifiedFromSystem`, then `LastModified`) from the "Shared menu" tab of the Add/Edit Favorite dialog box (in `GuiAddFavoriteSave`), when the dialog box is saved (not when the Customize window is saved):
  * never if the external settings file is read-only (`ExternalMenuIsReadOnly()`), or if the location was changed without opening the "Shared menu" tab (`g_blnExternalLocationChanged`, the tab would still contain the values of the previous file)
  * when a shared menu is created (`GuiAddFavoriteSave`, the menu type is required by `GuiAddFavoriteSaveValidate`)
  * when an existing shared menu is edited (`GuiEditFavoriteSave`, since v12.4.9.4): only if a menu type is selected and at least one value differs from the file (`ExternalMenuGlobalValuesChanged()`), so that `LastModified` is not updated (forcing other users to reload the menu) when nothing changed; refused if the menu is reserved by another user (`ExternalMenuAvailableForLock()`, the dialog box stays open); if the type changes between Personal and Collaborative/Centralized and the menu is reserved by the current user, `MenuReservedBy` is rewritten in the format of the new type
  * never from the other save commands (copy, move, express add, multiple add): they have no "Shared menu" tab and their empty values would set the type to Centralized (3) with no user having write access
  * after writing, the external menu object is updated (`.strMenuExternalLastModifiedWhenLoaded`, `.strMenuExternalLastModifiedNow`, `.strMenuExternalLastModifiedFromNetworkOrCoud`, `.intMenuExternalType`) so that the current user does not have to reload the menu after its own change
  * changing the type between Personal and Collaborative/Centralized changes where pinned tasks are saved (shared settings file or each user's `[TasksPinned]` section, see [Tasks](Object-Model---Tasks)); tasks may have to be pinned again
* An external menu cannot be inserted under another external menu
* If the external settings file is unavailable, the menu is empty and an error message is displayed (this message can be disabled for a file, saved in `[Global] ExternalErrorMessageExclusions` of the main settings file)

## Groups displayed in a submenu
* When `.blnGroupInMenu` is true, `PrepareGroupInMenu()` creates in the group's item `.oGroupSubMenu`, a copy of the group container:
  * type "Menu", menu path ending with `g_strGroupInMenuSuffix` ("-GroupInMenu")
  * the first items (`g_intGroupInMenuHeaderItems`, 2) are a copy of the group item named "Launch all items" (with `.blnIsGroupInMenu` true) and a separator
* When a command of this copy opens the Customize window, `GuiShow` opens the original group (`GroupInMenuOriginalPath()`)

## "Container In Gui" menu
* The container `o_L["MenuContainerInGui"]` holds a copy of another container, shown as a popup menu by the "Container In Gui" button of the Customize window or QAP feature (`ContainerInGuiShortcut`, `RefreshContainerInGui`, copy of `o_MenuInGui`) and by the "Show menu" button of the Manage tasks dialog box (copy of the task menu, see [Tasks](Object-Model---Tasks))
* `LoadContainerInGuiCopy(oSourceContainer, blnResetLiveFolderItems)` resets the container, copies the items of the source container (`BackupItem()`, names made unique), copies its menu icons size, stores the source menu path in `.strSourceMenuPath` (since v12.4.9.4) and builds the menu
* When a QAP feature of this menu opens the Customize window (like "Add Favorite - ..." or "Customize this menu"), `A_ThisMenu` is the "Container In Gui" menu: since v12.4.9.4, `GuiShow` opens the source menu (`.strSourceMenuPath`) instead of the copy, or the Main menu if the source menu does not exist anymore (for example, a copy of a search result)

## Displaying items in menus
`GetMenuItemDisplay()` is the single source of the display rules used by `BuildMenu()`:
* "Skip": item not displayed and not active: disabled item (`intFavoriteDisabled` 1), completed task (Done or Abandoned) when the option to hide completed tasks is on, item of an adaptive menu whose conditions are not met, or separator following only hidden completed tasks
* "ColumnBreak": column break, does not take a slot in the menu
* "Hidden": item not displayed but with shortcut and hotstring active (`intFavoriteDisabled` -1)
* "Show": item displayed in the menu

Task items are displayed with their dates (see `TaskNameWithDates()` and `FormatTaskDateTime()` in [Tasks](Object-Model---Tasks)).

## Main methods
* Loading: `LoadFavoritesFromIniFile()` (recursive, returns "EOM" end of menu or "EOF" unexpected end of file), `LoadFavoritesFromTable()`, `LoadTCFavoritesFromIniFile()`, `LoadDirectoryOpusFavoritesFromXML()`, `LoadDirectoryOpusLayoutsFromXML()`, `LoadSearchResult()`
* Saving: `SaveFavoritesToIniFile()` (recursive; the previous content is kept in `[Favorites-Backup]`)
* Building menus: `BuildMenu()` (recursive), `BuildLiveFolderMenu()`, `PrepareGroupInMenu()`, `GetMenuItemDisplay()`, `AddMenuIcon()`, `AddCustomizeThisMenu()`, `AddCloseMenu()`, `MenuNameWithNumericShortcut()`, `RefreshDynamicMenus()`
* Backup and index: `BackupContainer()`, `RestoreContainersIndex()`
* Sorting: `SortContainer()`, `GetCriteriaSortContainer()`, `GetSortOrder()`, `OopsMenuIsSorted()`, `GetCriteriaSortLiveFolder()`
* External menus: `ExternalMenuModifiedSinceLoaded()`, `FavoriteIsUnderExternalMenu()`, `ExternalMenuAvailableForLock()`; functions `ExternalMenuIsReadOnly()`, `ExternalMenuGetModifiedDateTime()`, `ExternalMenuGlobalValuesChanged()`
* Customize window: `LoadInGui()`, `MoveFavorite()`, `BuildMenuListDropDown()`, `LoadMenuHotkeysToManageList()`, `LoadMenuIconsManage()`, `LoadInTreeViewMenus()`, `LoadInListViewItems()`
* Other: `FavoriteNameIsUnique()`, `FoundIdenticalFavorite()`, `GetContainerItem()`, `GetPositionOfContainerFavoriteInParentContainer()`, `SearchAndReplace()`, `LaunchAutoExec()`, `UpdateUsageDbFrequency()`, `ResetQAPSpecialDefaultNames()`, `ContainerCount()`
