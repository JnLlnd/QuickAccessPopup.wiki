# Settings File (QuickAccessPopup.ini)

(updated for QAP v12.4.9.4 — see `class Settings` and the `ReadIniOption()` calls in `QuickAccessPopup.ahk`)

QAP settings are normally changed in the Customize and Options windows, so editing the settings file is not needed for normal use. This page is for advanced users. QAP does not always validate the values entered directly in the settings file: wrong values can give unpredictable results. Use the QAP feature "Edit QuickAccessPopup.ini" (or exit QAP before editing the file) and make a backup first.

## The settings file
* Name: `QuickAccessPopup.ini`, in the QAP working folder (portable mode: the QAP folder; setup mode: the working folder selected at installation, saved in the registry under `HKEY_CURRENT_USER\Software\Jean Lalonde\Quick Access Popup\WorkingFolder`, by default `%APPDATA%\Quick Access Popup`); another settings file can be loaded with the QAP feature "Switch Settings file"
* At first launch, the language is read from `QuickAccessPopup-setup.ini` created by the setup program (if it exists)
* Encoding: UTF-16 LE (Unicode); older ANSI files are converted, unless `DoNotConvertSettingsToUnicode=1`
* Backups are saved in the folder `BackupFolder`

### Sections
| Section | Content |
|---|---|
| `[Global]` | options (see below) and internal values |
| `[Favorites]` | favorites and menus (see [Favorites](Object-Model---Favorites) and [Containers](Object-Model---Containers)) |
| `[Favorites-Backup]` | previous content of `[Favorites]`, kept when favorites are saved (internal backup) |
| `[TasksPinned]` | tasks pinned by this user in collaborative or centralized Shared menus, in values `Pinned1`, `Pinned2`, etc., each with the key `Shared menu settings file path\|task path in the Shared menu` (since v12.4.9.3, see [Tasks](Object-Model---Tasks#pinned-tasks-in-shared-menus)) |
| `[AlternativeMenuHotkeys]` | hotkeys of the Alternative menu features (see [QAP Features](Object-Model---QAP-Features)) |
| `[AlternativeMenuModifiers]` | Alternative menu feature for each keyboard modifier (see [QAP Features](Object-Model---QAP-Features)) |
| `[Gui-[theme name]]` | colors of each theme listed in `AvailableThemes`: `WindowColor`, `TextColor`, `ListviewBackground`, `ListviewText` and `MenuBackgroundColor` (hexadecimal RGB, like `E0E0E0`) |

Shared menus settings files have their own `[Global]` values (`MenuName`, `MenuType`, `WriteAccessUsers`, `WriteAccessMessage`, `MenuReservedBy`, `MenuReadOnly`, `LastModified`, `LastModifiedFromSystem`): see [Containers](Object-Model---Containers#external-shared-menus-settings-file). They are written from the "Shared menu" tab of the Add/Edit Favorite dialog box when a Shared menu is created and, since v12.4.9.4, when an existing Shared menu is edited (only if a value changed).

## Options object model (o_Settings)
* `o_Settings := new Settings`
* `o_Settings.strIniFile`: path of the settings file in use; `.strIniFileDefault`: default settings file; `.strIniFileNameExtOnly`: file name
* `o_Settings.ReadIniOption(strOptionGroup, strSettingName, strIniValueName, strDefault, strGuiGroup, strGuiControls, strSection := "Global", strIniFile := "")`: read one option and create its `Settings.IniValue` object
* `o_Settings[strOptionGroup][strSettingName]`: `Settings.IniValue` object of an option (like `o_Settings.MenuIcons.intIconSize`), with:
  * `.IniValue`: current value
  * `.strIniValueName`, `.strSection`, `.strIniFile`: where the value is saved
  * `.strGuiGroup`, `.strGuiControls`: Options window group and controls of this option
  * `WriteIni(varNewValue)`: update and save the value
* `o_Settings.saOptionsGroups`: Options window groups, in order; `o_Settings.aaGroupItems`: `IniValue` objects of each group
* `o_Settings.ReadIniValue(strIniValueName, strDefault, strSection := "Global", strIniFile := "")`: read a value not managed as an option

## Options in [Global]
The options are listed by Options window group, in the order of the Options window. Booleans are 0 (false) or 1 (true).

### General
| Value name | Default | Description |
|---|---|---|
| `LanguageCode` | `EN` | language code (like `FR` or `PT-BR`) |
| `QAPTempFolder` | (empty) | parent folder of the QAP temporary folder |
| `StartupTips` | `1,1,20000101000000,` | startup tips: show tips (boolean), frequency (0 each launch, n days), last time shown, next tip to show for each priority group (pipe-separated) |
| `DisplayTrayTip` | 1 | show a notification when the menu is ready after startup |
| `Check4Update` | 0 portable, 1 setup | check for updates on quickaccesspopup.com |
| `DarkMode` | 1 | follow the Windows dark mode (the "Windows" theme is used when Windows is in dark mode) |
| `Theme` | `Windows` | theme of the QAP windows (one of `AvailableThemes`) |
| `ChangeFolderInDialog` | 0 | allow QAP to change folder in file dialog boxes |
| `BackupFolder` | working folder | folder of the settings file backups (also for shared menus) |

The option "Run at startup" is not saved in the settings file (shortcut in the Windows Startup folder).

### Customize Window
| Value name | Default | Description |
|---|---|---|
| `LabelsFontSize` | 8 | font size of labels |
| `ListFontSize` | 8 | font size of the favorites list |
| `ListFontName` | `Verdana` | font of the favorites list |
| `EditControlsFontName` | `Segoe UI` | font of edit controls |
| `DisplaySettingsStartup` | 0 | open the Customize window at startup |
| `RememberSettingsPosition` | 1 | remember the Customize window position (saved in `SettingsPosition`) |
| `OpenSettingsOnActiveMonitor` | 1 | open the Customize window on the active monitor |
| `CheckIfExistingFavoriteForSameLocation` | 1 | warn when adding a favorite for a location already in favorites |
| `AddAutoAtTop` | 0 | add favorites at the top (1) or bottom (0) of the menu with "Add This Folder" and the Explorer context menus |
| `SearchFromMain` | 1 | search from the Main menu (1) or from the menu in the Customize window (0) |
| `SearchWithStats` | 0 | show statistics columns (dates, usage) in the favorites and search lists |
| `SearchWithLocale` | 1 | use locale rules when searching (like accented letters matching plain letters) |
| `QuickLaunchFontSize` | 8 | font size of the Quick Launch window |
| `QuickLaunchFontName` | `Segoe UI` | font of the Quick Launch window |
| `QuickLaunchNavigate` | 1 | Quick Launch can navigate in the target window |
| `QuickLaunchRecentsFrequents` | 0 | include recent and frequent items in Quick Launch |
| `QuickLaunchExtended` | 0 | extended search in Quick Launch |
| `QuickLaunchRows` | 10 | number of rows in the Quick Launch list |
| `QuickLaunchSort` | 2 | Quick Launch sort order: 0 menu order, 1 favorite name, 2 usage |
| `QuickLaunchDropdownRows` | 10 | number of previous queries in the Quick Launch dropdown |

### Popup Hotkeys
| Value name | Default | Description |
|---|---|---|
| `NavigateOrLaunchHotkeyMouse` | `MButton` | mouse trigger of the QAP menu (see [Hotkeys](Object-Model---Hotkeys)) |
| `NavigateOrLaunchHotkeyKeyboard` | `#W` | keyboard trigger of the QAP menu |
| `AlternativeHotkeyMouse` | `+MButton` | mouse trigger of the Alternative menu |
| `AlternativeHotkeyKeyboard` | `+#W` | keyboard trigger of the Alternative menu |
| `LeftControlDoublePressed` | 0 | open the QAP menu by double-pressing the left Ctrl key |
| `RightControlDoublePressed` | 0 | open the QAP menu by double-pressing the right Ctrl key |
| `RightButtonDoublePressed` | 0 | open the QAP menu by double-clicking the right mouse button |

### Popup Menu
| Value name | Default | Description |
|---|---|---|
| `PopupMenuPosition` | 1 | menu position: 1 near the mouse, 2 active window, 3 fixed position |
| `PopupFixPosition` | `20,20` | x,y position when `PopupMenuPosition` is 3 |
| `ExplorerContextMenus` | 1 | Explorer context menus enabled (set by the setup or Options; do not edit) |
| `ExclusionMouseListWhitelist` | 0 | `ExclusionMouseList` is a blocked list (0) or an approved list (1) |
| `ExclusionMouseList` | (empty) | pipe-separated applications (title, class or process conditions) where the mouse trigger is blocked or approved; prefix "\*" to include their dialog boxes |
| `RefreshedMenusAttached` | 1 | Recent Folders, Recent Files, Frequent Folders, Frequent Files and Drives menus are attached to the menu (1) or opened as separate menus (0) |

### Menus Appearance
| Value name | Default | Description |
|---|---|---|
| `HotkeyReminders` | 3 | shortcut reminders in menus: 1 do not display, 2 abbreviated, 3 full text |
| `HotkeyRemindersRightAlign` | 1 | right-align shortcut reminders |
| `HotkeyRemindersHotstrings` | 3 | hotstring reminders in menus: 1 do not display, 2 abbreviated, 3 full text |
| `HotkeyRemindersRightAlignHotstrings` | 1 | right-align hotstring reminders |
| `DisplayMenuShortcuts` | 0 | display numeric shortcuts (0-9, A-Z) before menu items |
| `DisplayMenuShortcutsFromOne` | 0 | numeric shortcuts start at 1 instead of 0 |
| `RecentFoldersMax` | 10 | number of items in Recent and Frequent menus |
| `RecentPopularLevelsMax` | 0 | maximum number of folder levels displayed in Recent and Frequent menus item names, truncated from the beginning (0 for full path) |
| `NbLastActions` | 10 | number of items in the Repeat Last Actions menu |
| `AddCustomizeThisMenu` | 1 | add "Customize this menu" at the bottom of menus |
| `AddCloseToDynamicMenus` | 1 | add "Close this menu" at the bottom of menus |
| `TasksHideCompleted` | 1 | hide completed tasks (Done or Abandoned) in menus (see [Tasks](Object-Model---Tasks)) |
| `TasksAddDate` | 1 | add dates to task names in menus |
| `TasksDateFormat` | `ShortDate` | tasks date format: `ShortDate`, `LongDate` or a custom format |
| `TasksAddTime` | 0 | add time to task dates |
| `TasksTimeFormat` | `Time` | tasks time format: `Time` or a custom format |
| `TasksAddBothDates` | 0 | display both start and due dates |

### Menu Icons
| Value name | Default | Description |
|---|---|---|
| `DisplayIcons` | 1 | display icons in menus |
| `IconSize` | 24 | default icon size in menus (pixels) |
| `IconDocumentList` | (empty) | list of document types with their own icon |
| `IconReplacementList` | (empty) | list of icons to replace |
| `IconsCustomFolder` | working folder | folder of custom icon files |
| `CustomLinksIcon` | (empty) | custom icon for links (URL favorites) |

### Menu Exclusions/Inclusions
| Value name | Default | Description |
|---|---|---|
| `FoldersExclusionList` | (empty) | folders excluded from (or included in) Recent and Frequent Folders menus |
| `FoldersExclusionListInclude` | 0 | `FoldersExclusionList` is an exclusion (0) or inclusion (1) list |
| `FilesExclusionList` | (empty) | files excluded from (or included in) Recent and Frequent Files menus |
| `FilesExclusionListInclude` | 0 | `FilesExclusionList` is an exclusion (0) or inclusion (1) list |
| `SwitchExclusionList` | (empty) | windows excluded from (or included in) the Switch menus |
| `SwitchExclusionListInclude` | 0 | `SwitchExclusionList` is an exclusion (0) or inclusion (1) list |

### Alternative Menu Hotkeys
| Value name | Default | Description |
|---|---|---|
| `AlternativeMenuShowNotification` | 1 | show a notification when an Alternative feature is selected |

The hotkeys of the Alternative menu features are saved in `[AlternativeMenuHotkeys]`.

### Alternative Menu Modifiers
Saved in `[AlternativeMenuModifiers]`: one value per keyboard modifier (`ShiftLeft`, `ShiftLeftCtrlLeft`, `CtrlLeft`, `ShiftRight`, `ShiftRightCtrlRight`, `CtrlRight`) with the Alternative feature code (see [QAP Features](Object-Model---QAP-Features#alternative-menu-features)).

### File Managers
| Value name | Default | Description |
|---|---|---|
| `ActiveFileManager` | detected | file manager: 1 Windows Explorer, 2 Directory Opus, 3 Total Commander, 4 QAPconnect (if absent, Directory Opus or Total Commander is detected, else Windows Explorer) |
| `FileManagerAlwaysNavigate` | 0 | always navigate in the current window instead of opening a new window |
| `FileManagerNewTabSide` | (empty) | side of the new tab (Directory Opus and Total Commander) |
| `OpenFavoritesOnActiveMonitor` | 0 | open Explorer windows on the active monitor |
| `WindowsExplorerUseTabs` | 0 | open folders in a new tab of Windows Explorer (Windows 11) |
| `DirectoryOpusPath` | (empty) | path of the Directory Opus executable |
| `DirectoryOpusUseTabs` | 1 | open folders in a new Directory Opus tab (1) or window (0) |
| `DirectoryOpusNewTabOrWindow` | (empty) | custom Directory Opus parameter for new tab or window (like `NEWTAB` or `NEW`) |
| `FileManagerDOpusShowLayouts` | 1 | show the Directory Opus Layouts submenu |
| `FileManagerDOpusShowAlias` | 1 | show the Directory Opus Folder Aliases submenu |
| `TotalCommanderPath` | (empty) | path of the Total Commander executable |
| `TotalCommanderWinCmd` | (empty) | path of `wincmd.ini` (Total Commander Directory Hotlist) |
| `TotalCommanderUseTabs` | 1 | open folders in a new Total Commander tab (1) or window (0) |
| `TotalCommanderNewTabOrWindow` | (empty) | custom Total Commander parameter for new tab or window (like `/O /T` or `/N`) |
| `QAPconnectFileManager` | (empty) | file manager selected in `QAPconnect.ini` (section name) |

### Snippets and Hotstrings
| Value name | Default | Description |
|---|---|---|
| `SnippetDefaultProcessEOLTab` | 1 | new snippets: process end-of-lines and tabs |
| `SnippetDefaultFixedFont` | 0 | new snippets: display with fixed font |
| `SnippetDefaultFontSize` | 10 | new snippets: font size |
| `SnippetDefaultMacro` | 0 | new snippets: macro mode |
| `HotstringsDefaultOptions` | (empty) | default options for new hotstrings (see [Hotkeys](Object-Model---Hotkeys#hotstring-options)) |
| `HotstringsDefaultKeyboardDelay` | 10 | keyboard delay of hotstrings (ms) |

### User Variables
| Value name | Default | Description |
|---|---|---|
| `UserVariablesList` | (empty) | user variables (placeholders) definitions |

### Database
| Value name | Default | Description |
|---|---|---|
| `UsageDbIntervalSeconds` | 60 | interval between usage database updates (seconds) |
| `UsageDbDaysInPopular` | 30 | number of days considered in Frequent menus |
| `UsageDbMaximumSize` | 3 | maximum size of the usage database (MB) |
| `UsageDbShowPopularityIndex` | 0 | show the popularity index in lists |
| `UsageDbDebug` | 0 | usage database debug level (not in the Options window) |

### Menus Advanced Options
| Value name | Default | Description |
|---|---|---|
| `ShowQAPmenu` | 3 | show the QAP menu (File, Favorite, etc.): 1 at the top of the Customize window, 2 in the System menu (notification zone), 3 in both locations |
| `NetworkDrivesSometimesOffline` | 1 | some network drives are sometimes offline (check before accessing them) |
| `NetworkDrivesLetters` | (empty) | letters of these network drives |
| `NbLiveFolderItemsMax` | 500 | maximum number of items in all Live Folders |
| `OpenMenuOnTaskbar` | 1 | the mouse trigger opens the menu over the taskbar |
| `ClipboardMaxSize` | 10000 | maximum size of the clipboard content for the Clipboard menu (characters) |
| `ShowAdvancedSettingsMenusItems` | 0 | show advanced items in the Customize window menus |
| `RefreshQAPMenuIntervalSec` | 0 | interval of the scheduled QAP menu refresh (seconds, 0 disabled) |
| `RefreshQAPMenuDebugBeep` | 0 | beep when the scheduled refresh occurs |
| `MovePointerAfterHotkeyKeyboard` | 1 | with the keyboard trigger, move the mouse pointer over the menu if > 0; value is also the pause before showing the menu (ms) (not in the Options window) |

### Launch Advanced Options
| Value name | Default | Description |
|---|---|---|
| `RunAsAdmin` | 0 | run QAP as administrator |
| `RefreshWindowsAppsListAtStartup` | 0 | refresh the Windows Apps list at startup |
| `HotkeyTriggerExclusionListWhitelist` | 0 | `HotkeyTriggerExclusionList` is a blocked list (0) or an approved list (1) |
| `HotkeyTriggerExclusionList` | (empty) | applications where keyboard triggers and shortcuts are blocked or approved |
| `AlternativeTrayIcon` | (empty) | file of an alternative tray icon |

### Various Advanced Options
| Value name | Default | Description |
|---|---|---|
| `WaitDelayInDialogBox` | 100 | delay when changing folder in a dialog box (ms) |
| `AlwaysLaunchURLs` | 1 | always launch URLs (instead of navigating in the target window) |
| `EnableFavoriteDebugOption` | 0 | show the "Debug" checkbox in the favorites Basic Settings tab |
| `KeepExtensionInShortName` | 0 | keep the file extension when getting the short name from a document or application location |
| `SendToConsoleWithAlt` | 1 | send ANSI characters to console windows with Alt+0nnn codes |
| `DoNotLaunchQCEReceiver` | 0 | do not launch the Quick Clipboard Editor Receiver Lite (see [QCE Commands](Object-Model---QCE-Commands)) |
| `blnCustomizeCheckboxes` | 0 | show checkboxes in the Customize window list |
| `ExternalMenusCataloguePath` | (empty) | root folder of the shared menus catalogue |
| `WaitDelayInSnippet` | `40\|80\|180\|150` | four delays when pasting a snippet (ms) |
| `IconsManageRows` | 0 | number of rows in the Manage Icons window (0 automatic) |
| `WaitClipboardFreeMaxSeconds` | 5 | maximum time to wait for the clipboard to be free (seconds) |

## Options not in the Options window ([Global])
| Value name | Default | Description |
|---|---|---|
| `AvailableThemes` | themes list | themes available (pipe-separated, see `[Gui-...]` sections) |
| `UnderstandChangeFoldersInDialogRisk` | 0 | the user accepted the risk of changing folders in dialog boxes |
| `DoNotConvertSettingsToUnicode` | 0 | do not convert an ANSI settings file to Unicode |
| `ExternalMenusCataloguePathReadOnly` | 0 | the shared menus catalogue options cannot be changed in Options |
| `TryWindowPosition` | 0 | try to set the window position of favorites with window options |
| `DiagMode` | 0 | diagnostic mode, writes `QuickAccessPopup-DIAG.txt` |
| `ExpandEnvVarsInParameters` | 1 | expand environment variables in favorites parameters |
| `QCECommandShowPasteAfter` | 1 | show the "Paste after" option of QCE commands |

## Internal values ([Global])
Values managed by QAP, not to be edited.

| Value name | Description |
|---|---|
| `Startups` | number of QAP startups |
| `LastVersionUsedProd`, `LastVersionUsedBeta`, `LastVersionUsedAlpha` | last version used in each branch |
| `LatestVersionSkipped`, `LatestVersionSkippedBeta`, `LatestVersionSkippedAlpha` | last version skipped in Check for update |
| `SettingsPosition` | Customize window position x,y,width,height (-1 centered) |
| `QuickLaunchPosition` | Quick Launch window position (-1 centered) |
| `QuickLaunchQueries` | previous Quick Launch queries |
| `LastScreenConfiguration` | screen configuration, to reset windows positions when it changes |
| `SwitchSettingsFolder` | last folder used with "Switch Settings file" |
| `LastExportFolder`, `LastExportFile`, `LastImportFolder`, `LastImportFile` | last folder and file used to export or import settings |
| `ChangeFolderInDialogAlertRead` | the change folder in dialog box alert was read |
| `ExternalErrorMessageExclusions` | shared menus files whose "unavailable" error message is disabled (pipe-separated) |
| `DefaultMenuBuilt`, `DefaultDynamicMenusBuilt`, `SnippetsDefaultMenuBuilt`, `TasksDefaultMenuBuilt`, `DefaultWindowsAppsMenuBuilt`, `DefaultQCEMenuBuilt` | the default menus were created |
| `HotkeysUpgradedToNameLocation`, `NameLocationHotkeysUpgraded` | hotkeys were converted from previous models (see [Hotkeys](Object-Model---Hotkeys#history)) |

## Removed values
These values may remain in older settings files but are not used anymore:
* `DynamicMenusRefreshRate` (removed)
* `UseClassicButtons` (option removed)
* `QAPconnectPath`, `QAPconnectNewTabOrWindow` (read from `QAPconnect.ini`)
* `UserBanner`
