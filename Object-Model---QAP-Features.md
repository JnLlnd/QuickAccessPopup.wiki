# Object Model - QAP Features

(updated for QAP v12.4.9.2 — see `class QAPfeatures` in `QuickAccessPopup.ahk`)

QAP Features are the commands and dynamic menus of Quick Access Popup that can be added as favorites of type "QAP" (see [Favorites](Object-Model---Favorites)), plus the Alternative menu features applied to a favorite selected in the menu.

## QAP Features object (o_QAPfeatures)
* `o_QAPfeatures := new QAPfeatures` (replaces the former `g_objQAPFeatures`, `g_objQAPFeaturesCodeByDefaultName`, `g_objQAPFeaturesDefaultNameByCode`, `g_objQAPFeaturesAlternativeCodeByOrder` and `g_objQAPfeaturesInMenus`)
* `o_QAPfeatures.AA`: QAP Feature objects
  * key: QAP Feature code, the internal English name between braces (like `{Settings}`), saved as location (field 3) of favorites of type "QAP"
  * value: `aaOneQAPFeature` (see below)
* `o_QAPfeatures.aaQAPFeaturesCodeByDefaultName`: QAP Feature code by localized name (to retrieve the code from a list of names in the GUI)
* `o_QAPfeatures.aaQAPFeaturesDefaultNameByCode`: localized name by QAP Feature code; QAP Features names are not saved in the ini file when they are the default name, they are retrieved in the current language from this index when loading
* `o_QAPfeatures.aaQAPFeaturesCategories`: categories displayed in the Add QAP Feature tree view
  * key: category system name (like "1-Featured", see Categories below)
  * value: localized category name (from `o_L["DialogQAPFeatureCategoriesNames"]`)
* `o_QAPfeatures.aaQAPFeaturesDynamicMenus`: QAP Features having a dynamic menu
  * key: QAP Feature code
  * value: label of the command refreshing the dynamic menu (like `RefreshClipboardMenu`)
* `o_QAPfeatures.aaQAPfeaturesInMenus`: QAP Features present in at least one menu (populated when loading favorites), used to refresh only the dynamic menus actually used
  * key: QAP Feature code
  * value: true
* Alternative menu indexes (see Alternative menu features below):
  * `o_QAPfeatures.saQAPFeaturesAlternativeCodeByOrder`: Alternative menu QAP Feature codes by their order in the Alternative menu
  * `o_QAPfeatures.strAlternativeFeatureNames`: names of the Alternative menu features (for the modifiers dropdown lists)
  * `o_QAPfeatures.saQAPFeaturesAlternativeMenuModifiersCodes`: keyboard modifiers codes, in order
  * `o_QAPfeatures.aaQAPFeaturesAlternativeMenuModifiersNamesByCodes`: localized modifier names by modifier code
  * `o_QAPfeatures.aaQAPfeaturesModifierCodesDefaultAlternativeCode`: default Alternative feature code by modifier code
  * `o_QAPfeatures.aaQAPfeaturesAlternativeCodeByModifierCodes`: current Alternative feature code by modifier code (from the settings file)
  * `o_QAPfeatures.aaQAPFeaturesNewShortcuts`: Alternative features hotkeys being edited in the Options window
* Methods:
  * `AddQAPFeatureObject()`: create one QAP Feature object and update the indexes
  * `AddAttachedOrDetachedQAPFeatureObject()`: create (or update after options are saved) the Recent Folders, Recent Files, Frequent Folders, Frequent Files and Drives features, attached to the menu as submenus or detached (opened as a separate menu, name ending with "...") according to the option `RefreshedMenusAttached`
  * `InitDynamicMenus()`: create the dynamic menus containers (see [Containers](Object-Model---Containers)), and the Directory Opus Layouts and Aliases submenus if enabled
  * `GetAlternativeMenuModifiersDropdownList()`: list for the Alternative menu modifiers dropdown lists in Options

## QAP Feature object (aaOneQAPFeature)
Created by `AddQAPFeatureObject(strQAPFeatureCode, strThisLocalizedName, strQAPFeatureMenuName, strQAPFeatureCommand, strQAPFeatureCategories, strQAPFeatureDescription, intQAPFeatureAlternativeOrder, strThisDefaultIcon, strDefaultShortcut, strHelpUrl, strRefreshCommand := "", blnDoubleAmpersands := false, blnIncludeInQuickLaunch := false)`

* `.strLocalizedName`: QAP Feature localized name, used as default name when adding a QAP feature favorite
* `.strDefaultIcon`: default icon (JLicons.dll icon name like "iconClipboard", or "file,index")
* `.strQAPFeatureMenuName`: name of the submenu attached to this menu item, empty if no submenu (the item opens this submenu instead of running a command)
* `.strQAPFeatureCommand`: label of the command executed when this item is selected (with `Gosub`)
* `.strQAPFeatureCategories`: one or many categories, tilde delimited (like "2-DynamicMenus~4-WindowManagement")
* `.strQAPFeatureDescription`: description displayed in the Add/Edit favorite dialog box
* `.strQAPFeatureURL`: help page name on quickaccesspopup.com for the Add/Edit favorite dialog box
* `.intQAPFeatureAlternativeOrder`: order of the feature in the Alternative menu (0 if not an Alternative menu feature)
* `.strDefaultShortcut`: default shortcut (like "+^v"), proposed when adding the QAP feature favorite if not already used; for Alternative menu features, the default keyboard modifier code (like "ShiftLeft")
* `.blnDoubleAmpersands`: replace "&" with "&&" in the dynamic menu
* `.blnIncludeInQuickLaunch`: Alternative menu feature available in the Quick Launch window
* Values added at run time:
  * `.strCurrentHotkey`: for Alternative menu features, current hotkey (from the settings file)
  * `.strCurrentModifier`: for Alternative menu features, current keyboard modifier code (from the settings file)

## QAP Features in the settings file
* Favorite of type "QAP" with the QAP Feature code as location (field 3), like `Favorite5=QAP||{Settings}|iconSettings|...`
* The name (field 2) is saved empty if it is the default name; the default name in the current language is used when loading
* If the code is unknown in this version, the favorite is named "\* Unknown QAP feature \* [random number] \*"
* The shortcut of a QAP feature favorite is saved in field 20, like other favorites (see [Hotkeys](Object-Model---Hotkeys))
* Alternative menu settings are saved in the main settings file:
  * `[AlternativeMenuHotkeys]`: one hotkey per Alternative menu feature, key is the QAP Feature code (like `{Edit Favorite}=...`); the option `AlternativeMenuShowNotification` is saved in `[Global]`
  * `[AlternativeMenuModifiers]`: Alternative menu feature code for each keyboard modifier (like `ShiftLeft={Open in New Window}`)

## Alternative menu features
The Alternative menu is displayed with the Alternative menu hotkey (or a QAP feature favorite `{AttachAlternativeMenu}`); the selected Alternative feature is then applied to the favorite chosen in the menu. An Alternative feature can also be applied directly when selecting a favorite in the menu while pressing a keyboard modifier.

* Order: consecutive numbers are displayed without separator; a skipped number inserts a separator
* Keyboard modifiers codes and their default Alternative feature:

| Modifier code | Hotkey symbols | Default feature |
|---|---|---|
| ShiftLeft | `<+` | `{Open in New Window}` |
| ShiftLeftCtrlLeft | `<+<^` | `{Edit Favorite}` |
| CtrlLeft | `<^` | `{Copy Favorite Location}` |
| ShiftRight | `>+` | `{Open Containing Current}` |
| ShiftRightCtrlRight | `>+>^` | `{Run As Administrator}` |
| CtrlRight | `>^` | `{Open Containing New}` |

| Order | Code | Default name | Default modifier |
|---|---|---|---|
| 1 | `{Open in New Window}` | Open in new window | `ShiftLeft` |
| 3 | `{Edit Favorite}` | Edit a Favorite | `ShiftLeftCtrlLeft` |
| 4 | `{Delete Favorite}` | Delete a Favorite | None |
| 6 | `{Copy Favorite Location}` | Copy a Favorite's Path or URL | `CtrlLeft` |
| 8 | `{Run As Administrator}` | Run as administrator | `ShiftRightCtrlRight` |
| 10 | `{Open Containing Current}` | Open the Containing Folder in the Current Window | `ShiftRight` |
| 11 | `{Open Containing New}` | Open the Containing Folder in a New Window | `CtrlRight` |
| 13 | `{Move Selected File}` | Move selected file/folder(s) to a favorite folder | None |
| 14 | `{Copy Selected File}` | Copy selected file/folder(s) to a favorite folder | None |

## Categories
Categories are used in the Add QAP Feature tree view. System names (and default English names): 1-Featured (Featured), 2-DynamicMenus (Dynamic Menus), 3-QAPMenuEditing (QAP Menu Editing), 3.1-AddFavoriteOfType (Add Favorite of Type), 4-WindowManagement (Window Management), 5-WindowsFeature (Windows Features), 5.1-CloseComputer (Close Computer Commands), 6-Utility (Various Utilities), 7-QAPManagement (QAP Management).

## QAP Features list
List of the 76 QAP Features (excluding the Alternative menu features) defined in v12.4.9.2, grouped by category, in the order of `QAPfeatures.__New()` (default names in English). QAP Features in more than one category are repeated in each of their categories (the Categories column lists all of them).

Notes:
* Submenu: the item opens a submenu (the dynamic menu); for Recent Folders, Recent Files, Frequent Folders, Frequent Files and Drives, only when these menus are attached (option `RefreshedMenusAttached`, default); when detached, their name ends with "..." and the command opens the menu
* Dynamic menu refresh: label of the command refreshing the dynamic menu when the QAP menu is shown
* The 15 "Add Favorite of Type" features are created for each favorite type, except separators and the virtual back item

Categories: [Featured](#featured-6), [Dynamic Menus](#dynamic-menus-15), [QAP Menu Editing](#qap-menu-editing-16), [Add Favorite of Type](#add-favorite-of-type-15), [Window Management](#window-management-9), [Windows Features](#windows-features-3), [Close Computer Commands](#close-computer-commands-10), [Various Utilities](#various-utilities-5), [QAP Management](#qap-management-20)

### Featured (6)

| Code | Default name | Submenu | Command | Default shortcut | Dynamic menu refresh | Categories |
|---|---|---|---|---|---|---|
| `{ReopenCurrentFolder}` | Reopen Current Folder in Dialog Box |  | `OpenReopenCurrentFolder` | `+^u` (Shift+Ctrl+U) |  | Featured, Window Management |
| `{Window Always on Top}` | Window Always on Top |  | `WindowsAlwaysOnTop` |  |  | Featured, Window Management |
| `{Add Snippet and Hotstring}` | Snippet Quick Add... |  | `GuiQuickAddSnippet` |  |  | Featured, QAP Menu Editing |
| `{Quick Launch}` | Quick Launch |  | `GuiQuickLaunch` | `+^q` (Shift+Ctrl+Q) |  | Featured, Various Utilities, QAP Management |
| `{Popular Folders}` | Frequent Folders | yes | `PopularFoldersMenuShortcut` |  | `RefreshPopularMenus` | Featured, Dynamic Menus |
| `{Popular Files}` | Frequent Files | yes | `PopularFilesMenuShortcut` |  | `RefreshPopularMenus` | Featured, Dynamic Menus |

### Dynamic Menus (15)

| Code | Default name | Submenu | Command | Default shortcut | Dynamic menu refresh | Categories |
|---|---|---|---|---|---|---|
| `{Clipboard}` | Clipboard | yes | `ClipboardMenuShortcut` | `+^v` (Shift+Ctrl+V) | `RefreshClipboardMenu` | Dynamic Menus |
| `{Switch Folder or App}` | Current Windows | yes | `SwitchFolderOrAppMenuShortcut` | `+^w` (Shift+Ctrl+W) | `RefreshSwitchFolderOrAppMenu` | Dynamic Menus, Window Management |
| `{Switch Folder}` | Current Folders | yes | `SwitchFolderMenuShortcut` |  | `RefreshSwitchFolderOrAppMenu` | Dynamic Menus, Window Management |
| `{Switch App}` | Current Applications | yes | `SwitchAppMenuShortcut` |  | `RefreshSwitchFolderOrAppMenu` | Dynamic Menus, Window Management |
| `{Current Folders}` | Reopen a Folder | yes | `ReopenFolderMenuShortcut` | `+^f` (Shift+Ctrl+F) | `RefreshReopenFolderMenu` | Dynamic Menus, Window Management |
| `{Last Actions}` | Repeat Last Actions | yes | `RepeatLastActionsShortcut` |  | `RefreshLastActionsMenu` | Dynamic Menus, Various Utilities |
| `{Container In Gui}` | Favorites in Customize window | yes | `ContainerInGuiShortcut` |  | `RefreshContainerInGui` | Dynamic Menus |
| `{TC Directory hotlist}` | TC Directory hotlist | yes | `TotalCommanderHotlistMenuShortcut` | `+^t` (Shift+Ctrl+T) | `RefreshTotalCommanderHotlist` | Dynamic Menus |
| `{DOpus Favorites}` | Directory Opus Favorites | yes | `DirectoryOpusFavoritesMenuShortcut` |  | `RefreshDirectoryOpusFavorites` | Dynamic Menus |
| `{AttachAlternativeMenu}` | Alternative Menu | yes |  |  |  | Dynamic Menus, QAP Management |
| `{Recent Folders}` | Recent Folders | yes | `RecentFoldersMenuShortcut` | `+^r` (Shift+Ctrl+R) | `RefreshRecentItemsMenus` | Dynamic Menus, Windows Features |
| `{Recent Files}` | Recent Files | yes | `RecentFilesMenuShortcut` |  | `RefreshRecentItemsMenus` | Dynamic Menus, Windows Features |
| `{Popular Folders}` | Frequent Folders | yes | `PopularFoldersMenuShortcut` |  | `RefreshPopularMenus` | Featured, Dynamic Menus |
| `{Popular Files}` | Frequent Files | yes | `PopularFilesMenuShortcut` |  | `RefreshPopularMenus` | Featured, Dynamic Menus |
| `{Drives}` | Drives | yes | `DrivesMenuShortcut` | `+^d` (Shift+Ctrl+D) | `RefreshDrivesMenu` | Dynamic Menus, Windows Features |

### QAP Menu Editing (16)

| Code | Default name | Submenu | Command | Default shortcut | Dynamic menu refresh | Categories |
|---|---|---|---|---|---|---|
| `{Add Favorite}` | Add Favorite... |  | `GuiAddFavoriteFromQAPFeature` |  |  | QAP Menu Editing |
| `{Add This Folder}` | Add Active Folder or Web page... |  | `AddThisFolder` | `+^a` (Shift+Ctrl+A) |  | QAP Menu Editing |
| `{Add This Folder Express}` | Add Active Folder or Web page Express |  | `AddThisFolderXpress` |  |  | QAP Menu Editing |
| `{Hotkeys}` | Manage hotkeys |  | `GuiHotkeysManageFromQAPFeature` |  |  | QAP Menu Editing |
| `{Hotstrings}` | Manage hotstrings |  | `GuiHotkeysManageHotstringsFromQAPFeature` |  |  | QAP Menu Editing |
| `{Icons}` | Manage icons |  | `GuiIconsManageFromQAPFeature` |  |  | QAP Menu Editing |
| `{Settings}` | Customize |  | `GuiShowFromQAPFeature` | `+^c` (Shift+Ctrl+C) |  | QAP Menu Editing, QAP Management |
| `{Tasks}` | Manage tasks |  | `GuiTasksManageFromQAPFeature` |  |  | QAP Menu Editing |
| `{CustomizeThisMenu}` | Customize this menu |  | `GuiShowFromCustomizeThisMenu` |  |  | QAP Menu Editing, QAP Management |
| `{SwitchSettings}` | Switch Settings file... |  | `SwitchSettings` |  |  | QAP Menu Editing, QAP Management |
| `{SwitchSettingsDefault}` | Switch to default settings file |  | `SwitchSettingsDefault` |  |  | QAP Menu Editing, QAP Management |
| `{RefreshMenu}` | Refresh Live Folders and Shared menus |  | `RefreshQAPMenu` |  |  | QAP Menu Editing, QAP Management |
| `{AddExternalFromCatalogue}` | Add shared favorites menu from catalogue... |  | `AddExternalCatalogueFromQAPFeature` |  |  | QAP Menu Editing |
| `{Add Snippet and Hotstring}` | Snippet Quick Add... |  | `GuiQuickAddSnippet` |  |  | Featured, QAP Menu Editing |
| `{Add Multiple Favorite}` | Add Multiple Favorites... |  | `GuiMultipleAddSelectSourceFromQAPFeature` |  |  | QAP Menu Editing |
| `{Search and Replace}` | Search and replace... |  | `GuiSearchAndReplace` |  |  | QAP Menu Editing |

### Add Favorite of Type (15)

| Code | Default name | Submenu | Command | Default shortcut | Dynamic menu refresh | Categories |
|---|---|---|---|---|---|---|
| `{Add Favorite - Folder}` | Add Favorite - Folder... |  | `GuiAddFavoriteFromQAPFeatureFolder` |  |  | Add Favorite of Type |
| `{Add Favorite - Document}` | Add Favorite - Document... |  | `GuiAddFavoriteFromQAPFeatureDocument` |  |  | Add Favorite of Type |
| `{Add Favorite - Application}` | Add Favorite - Application... |  | `GuiAddFavoriteFromQAPFeatureApplication` |  |  | Add Favorite of Type |
| `{Add Favorite - Special}` | Add Favorite - Special Folder... |  | `GuiAddFavoriteFromQAPFeatureSpecial` |  |  | Add Favorite of Type |
| `{Add Favorite - URL}` | Add Favorite - Link (URL)... |  | `GuiAddFavoriteFromQAPFeatureURL` |  |  | Add Favorite of Type |
| `{Add Favorite - FTP}` | Add Favorite - FTP Site... |  | `GuiAddFavoriteFromQAPFeatureFTP` |  |  | Add Favorite of Type |
| `{Add Favorite - QAP}` | Add Favorite - QAP Feature... |  | `GuiAddFavoriteFromQAPFeatureQAP` |  |  | Add Favorite of Type |
| `{Add Favorite - Menu}` | Add Favorite - Submenu... |  | `GuiAddFavoriteFromQAPFeatureMenu` |  |  | Add Favorite of Type |
| `{Add Favorite - Group}` | Add Favorite - Group... |  | `GuiAddFavoriteFromQAPFeatureGroup` |  |  | Add Favorite of Type |
| `{Add Favorite - Task}` | Add Favorite - Task... |  | `GuiAddFavoriteFromQAPFeatureTask` |  |  | Add Favorite of Type |
| `{Add Favorite - Snippet}` | Add Favorite - Snippet... |  | `GuiAddFavoriteFromQAPFeatureSnippet` |  |  | Add Favorite of Type |
| `{Add Favorite - External}` | Add Favorite - Shared Menu... |  | `GuiAddFavoriteFromQAPFeatureExternal` |  |  | Add Favorite of Type |
| `{Add Favorite - Text}` | Add Favorite - Text Separator... |  | `GuiAddFavoriteFromQAPFeatureText` |  |  | Add Favorite of Type |
| `{Add Favorite - WindowsApp}` | Add Favorite - Windows App... |  | `GuiAddFavoriteFromQAPFeatureWindowsApp` |  |  | Add Favorite of Type |
| `{Add Favorite - QCE}` | Add Favorite - Clipboard Command... |  | `GuiAddFavoriteFromQAPFeatureQCE` |  |  | Add Favorite of Type |

### Window Management (9)

| Code | Default name | Submenu | Command | Default shortcut | Dynamic menu refresh | Categories |
|---|---|---|---|---|---|---|
| `{Switch Folder or App}` | Current Windows | yes | `SwitchFolderOrAppMenuShortcut` | `+^w` (Shift+Ctrl+W) | `RefreshSwitchFolderOrAppMenu` | Dynamic Menus, Window Management |
| `{Switch Folder}` | Current Folders | yes | `SwitchFolderMenuShortcut` |  | `RefreshSwitchFolderOrAppMenu` | Dynamic Menus, Window Management |
| `{Switch App}` | Current Applications | yes | `SwitchAppMenuShortcut` |  | `RefreshSwitchFolderOrAppMenu` | Dynamic Menus, Window Management |
| `{Current Folders}` | Reopen a Folder | yes | `ReopenFolderMenuShortcut` | `+^f` (Shift+Ctrl+F) | `RefreshReopenFolderMenu` | Dynamic Menus, Window Management |
| `{ReopenCurrentFolder}` | Reopen Current Folder in Dialog Box |  | `OpenReopenCurrentFolder` | `+^u` (Shift+Ctrl+U) |  | Featured, Window Management |
| `{Close All Windows}` | Close all windows... |  | `CloseAllWindows` |  |  | Window Management |
| `{Reopen in New Window}` | Reopen Current Folder from Dialog Box |  | `OpenReopenInNewWindow` |  |  | Window Management |
| `{List Applications}` | List Applications Windows |  | `ListApplications` |  |  | Window Management, QAP Management |
| `{Window Always on Top}` | Window Always on Top |  | `WindowsAlwaysOnTop` |  |  | Featured, Window Management |

### Windows Features (3)

| Code | Default name | Submenu | Command | Default shortcut | Dynamic menu refresh | Categories |
|---|---|---|---|---|---|---|
| `{Recent Folders}` | Recent Folders | yes | `RecentFoldersMenuShortcut` | `+^r` (Shift+Ctrl+R) | `RefreshRecentItemsMenus` | Dynamic Menus, Windows Features |
| `{Recent Files}` | Recent Files | yes | `RecentFilesMenuShortcut` |  | `RefreshRecentItemsMenus` | Dynamic Menus, Windows Features |
| `{Drives}` | Drives | yes | `DrivesMenuShortcut` | `+^d` (Shift+Ctrl+D) | `RefreshDrivesMenu` | Dynamic Menus, Windows Features |

### Close Computer Commands (10)

| Code | Default name | Submenu | Command | Default shortcut | Dynamic menu refresh | Categories |
|---|---|---|---|---|---|---|
| `{Close Computer Control}` | Close Computer Control Center... |  | `CloseComputerControl` |  |  | Close Computer Commands |
| `{ShutDown}` | Shutdown computer |  | `ShutdownComputer` |  |  | Close Computer Commands |
| `{Power Down Computer}` | Power down computer |  | `PowerDownComputer` |  |  | Close Computer Commands |
| `{Restart}` | Restart computer |  | `RestartComputer` |  |  | Close Computer Commands |
| `{Logoff}` | Logoff user |  | `LogoffComputer` |  |  | Close Computer Commands |
| `{Suspend Computer}` | Sleep computer |  | `SuspendComputer` |  |  | Close Computer Commands |
| `{Hibernate Computer}` | Hibernate computer |  | `HibernateComputer` |  |  | Close Computer Commands |
| `{Turn Off Monitor}` | Turn monitor off |  | `TurnOffMonitorComputer` |  |  | Close Computer Commands |
| `{Monitor Low Power}` | Put monitor in low-power mode |  | `LowPowerMonitorComputer` |  |  | Close Computer Commands |
| `{Start Screen Saver}` | Start screen saver |  | `StartScreenSaverComputer` |  |  | Close Computer Commands |

### Various Utilities (5)

| Code | Default name | Submenu | Command | Default shortcut | Dynamic menu refresh | Categories |
|---|---|---|---|---|---|---|
| `{Last Actions}` | Repeat Last Actions | yes | `RepeatLastActionsShortcut` |  | `RefreshLastActionsMenu` | Dynamic Menus, Various Utilities |
| `{GetWinInfo}` | Get window info... |  | `GetWinInfo` |  |  | Various Utilities |
| `{Reload}` | Restart Quick Access Popup |  | `ReloadQAP` |  |  | Various Utilities, QAP Management |
| `{Last Action}` | Repeat Last Action |  | `RepeatLastActionShortcut` |  |  | Various Utilities |
| `{Quick Launch}` | Quick Launch |  | `GuiQuickLaunch` | `+^q` (Shift+Ctrl+Q) |  | Featured, Various Utilities, QAP Management |

### QAP Management (20)

| Code | Default name | Submenu | Command | Default shortcut | Dynamic menu refresh | Categories |
|---|---|---|---|---|---|---|
| `{AttachAlternativeMenu}` | Alternative Menu | yes |  |  |  | Dynamic Menus, QAP Management |
| `{About}` | About |  | `GuiAbout` |  |  | QAP Management |
| `{Exit}` | Exit Quick Access Popup |  | `GuiCancelAndExitApp` |  |  | QAP Management |
| `{Help}` | Help |  | `GuiHelp` |  |  | QAP Management |
| `{Options}` | Options |  | `GuiOptionsGroupGeneral` |  |  | QAP Management |
| `{Settings}` | Customize |  | `GuiShowFromQAPFeature` | `+^c` (Shift+Ctrl+C) |  | QAP Menu Editing, QAP Management |
| `{Reload}` | Restart Quick Access Popup |  | `ReloadQAP` |  |  | Various Utilities, QAP Management |
| `{CloseMenu}` | Close this menu |  | `DoNothing` |  |  | QAP Management |
| `{CustomizeThisMenu}` | Customize this menu |  | `GuiShowFromCustomizeThisMenu` |  |  | QAP Menu Editing, QAP Management |
| `{ImportExport}` | Import Options... |  | `ImportOptions` |  |  | QAP Management |
| `{ExportOptionsFavorites}` | Export Options and Favorites... |  | `ExportOptionsFavorites` |  |  | QAP Management |
| `{ImportFavorites}` | Import Favorites... |  | `GuiMultipleAddSettingsFileMenus` |  |  | QAP Management |
| `{SwitchSettings}` | Switch Settings file... |  | `SwitchSettings` |  |  | QAP Menu Editing, QAP Management |
| `{SwitchSettingsDefault}` | Switch to default settings file |  | `SwitchSettingsDefault` |  |  | QAP Menu Editing, QAP Management |
| `{RefreshMenu}` | Refresh Live Folders and Shared menus |  | `RefreshQAPMenu` |  |  | QAP Menu Editing, QAP Management |
| `{Restore Settings Position}` | Restore "Customize" window position |  | `GuiShowRestoreDefaultPosition` |  |  | QAP Management |
| `{Check for update}` | Check for update |  | `Check4UpdateNow` |  |  | QAP Management |
| `{Edit Settings file}` | Edit QuickAccessPopup.ini |  | `ShowSettingsIniFile` |  |  | QAP Management |
| `{List Applications}` | List Applications Windows |  | `ListApplications` |  |  | Window Management, QAP Management |
| `{Quick Launch}` | Quick Launch |  | `GuiQuickLaunch` | `+^q` (Shift+Ctrl+Q) |  | Featured, Various Utilities, QAP Management |
