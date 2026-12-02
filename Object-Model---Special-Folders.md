# Object Model - Special Folders

(updated for QAP v12.4.9 — see `class SpecialFolders` and `GetSpecialFolderLocation()` in `QuickAccessPopup.ahk`)

Special Folders are Windows system folders, virtual folders (like Computer or Recycle Bin) and some system tools that can be added as favorites of type "Special" (see [Favorites](Object-Model---Favorites)). Depending on the target (Explorer, dialog box, console, Directory Opus, Total Commander or QAPconnect), QAP opens them using a Class ID, a Known Folder ID, a shell constant, an AutoHotkey variable, a Directory Opus alias or a Total Commander command.

## Special Folders object (o_SpecialFolders)
* `o_SpecialFolders := new SpecialFolders` (replaces the former `g_objSpecialFolders` and `g_objClassIdOrPathByDefaultName`)
* `o_SpecialFolders.AA`: Special Folder objects (see below)
  * key: `strClassIdOrPath`, the Class ID, Known Folder ID or path of the Special Folder, saved as location (field 3) of favorites of type "Special"
  * value: `aaOneSpecialFolder`
* `o_SpecialFolders.aaClassIdOrPathByDefaultName`: index of Special Folders by default name
  * key: default localized name (like "Recycle Bin" or "Corbeille")
  * value: `strClassIdOrPath`
* `o_SpecialFolders.aaReplaceSpecialFolderLocation`: locations to convert when loading favorites (see Location conversion below)
  * key: old location (path)
  * value: `strClassIdOrPath`
* `o_SpecialFolders.aaSpecialFoldersCategories`: categories displayed in the Add Special Folder tree view
  * key: category system name ("1-Basic", "2-Power User", "3-Sysadmin", "4-Contents" or "5-Hardware")
  * value: localized category name (from `o_L["DialogSpecialFoldersCategoriesNames"]`)
* `o_SpecialFolders.strDownloadPath` and `o_SpecialFolders.strMyPicturesPath`: keys of the Downloads and Pictures Special Folders, used to create the default menu at first run

## Special Folder keys (strClassIdOrPath)
* `{...}`: Class ID (CLSID); opened with `shell:::{...}` (or `::{...}` with Total Commander); name and icon are retrieved from the registry (or desktop.ini) in the user's language
* `?{...}`: Known Folder ID prefixed with "?" (since v11.4); the folder path is retrieved with `GetKnownFolderPath()` because these folders cannot be opened with `shell:::`
* Path, possibly with environment variables (like `%APPDATA%` or `%windir%\system32\taskmgr.exe`); expanded with `EnvVars()`
* Command (like `rundll32 sysdm.cpl,EditEnvironmentVariables`)

## Special Folder object (aaOneSpecialFolder)
Created by `AddSpecialFolderObject(strClassIdOrPath, strShellConstantText, intShellConstantNumeric, strAHKConstant, strDOpusAlias, strTCCommand, strDefaultName, strDefaultIcon, strUse4NavigateExplorer, strUse4NewExplorer, strUse4Dialog, strUse4Console, strUse4DOpus, strUse4TC, strUse4FPc, strCategories, strReplaceSpecialFolderLocation := "", blnIsCommon := false)`

* `.strDefaultName`: name in the user's language retrieved from the registry or desktop.ini for Class IDs and Known Folder IDs, else the default name passed as parameter (from the language file or in English)
  * `blnIsCommon`: if true, the name is not taken from desktop.ini, to avoid the same name for common (all users) and user folders
* `.strDefaultIcon`: icon resource in the format "file,index"; retrieved from the registry or desktop.ini for Class IDs, else from the JLicons.dll icon name passed as parameter, else the folder icon `%SystemRoot%\System32\shell32.dll,4`
* `.strShellConstantText`: shell constant used with `shell:` (like "MyComputerFolder" for `shell:MyComputerFolder`)
* `.strShellConstantNumeric`: numeric ShellSpecialFolderConstants value (not used, -1 if none)
* `.strAHKConstant`: name of the AutoHotkey built-in variable (like "A_Desktop")
* `.strDOpusAlias`: Directory Opus alias (like "mycomputer", used as `/mycomputer`)
* `.strTCCommand`: Total Commander command number (like 2122 for `cm_OpenDrives`)
* `.strUse4NavigateExplorer`, `.strUse4NewExplorer`, `.strUse4Dialog`, `.strUse4Console`, `.strUse4DOpus`, `.strUse4TC`, `.strUse4FPc`: usage flags, how to open this Special Folder for each target (see below)
* `.strCategories`: one or many categories, tilde delimited (like "1-Basic~5-Hardware")
* `.strReplaceSpecialFolderLocation`: old location to convert to this Special Folder (see below)

### Usage flags
Each Special Folder has one usage flag for each target:

| Flag | Target |
|---|---|
| strUse4NavigateExplorer | navigate in the current Explorer window |
| strUse4NewExplorer | open in a new Explorer window |
| strUse4Dialog | navigate in a file dialog box |
| strUse4Console | navigate in a console (command prompt) window |
| strUse4DOpus | Directory Opus |
| strUse4TC | Total Commander |
| strUse4FPc | QAPconnect (former FPconnect) |

Values of the usage flags (see `GetSpecialFolderLocation()`):

| Value | Location used |
|---|---|
| CLS | Class ID: `shell:::{...}` (`::{...}` for Total Commander); for Known Folder IDs (`?{...}`) the folder path; for paths, the expanded path |
| SCT | Shell constant text: `shell:` + `strShellConstantText` |
| AHK | value of the AutoHotkey variable in `strAHKConstant` |
| DOA | Directory Opus alias: `/` + `strDOpusAlias` |
| TCC | Total Commander command: `strTCCommand` |
| NEW | cannot be used with this target: open in a new Explorer window using `strUse4NewExplorer` |

(SCN, Shell Constant Numeric, is not used.)

## Location conversion
Before v11.4, some Special Folders were saved with a hardcoded path. When loading favorites of type "Special", a location found in `aaReplaceSpecialFolderLocation` is replaced with the Special Folder key, and `g_blnReplaceSpecialFolderLocationBackup` is set. Before saving the converted favorites, QAP creates a backup of the settings file named `[settings file name]-backup-special_folders-[date and time].ini`.

## Special Folders in the settings file
* Favorite of type "Special" with the Special Folder key as location (field 3)
* The name (field 2) is saved empty if it is the default name; the default name in the current language is used when loading
* If the key is unknown in this version, the favorite is named "\* Unknown Special Folder \* [random number] \*"

## Special Folders list
List of the 61 Special Folders defined in v12.4.9, grouped by category (as in the Add Special Folder tree view), in the order of `SpecialFolders.__New()` (default names in English). Special Folders in more than one category are repeated in each of their categories (the Categories column lists all of them). Usage flags columns: Explorer (navigate/new), Dialog, Console, DOpus/TC/QAPconnect.

Categories: [Basic](#basic-11), [Power User](#power-user-26), [Sysadmin](#sysadmin-20), [Contents](#contents-12), [Hardware](#hardware-10)

Notes:
* Flip 3D is added only before Windows 10, Performance Information and Tools only on Windows 7
* The first Cookies location is used on Windows 10 and later, the second one before Windows 10
* Special Folders added in v11.4: Send To, System32; in v11.6: Environment Variables

### Basic (11)

| Key | Default name | Shell constant | AHK | DOpus | TC | Explorer | Dialog | Console | DOpus/TC/QAPc | Categories |
|---|---|---|---|---|---|---|---|---|---|---|
| `{20D04FE0-3AEA-1069-A2D8-08002B30309D}` | Computer | MyComputerFolder |  | mycomputer | 2122 | SCT/SCT | SCT | NEW | DOA/TCC/NEW | Basic, Hardware |
| `{21EC2020-3AEA-1069-A2DD-08002B30309D}` | Control Panel (Icons view) | ControlPanelFolder |  | controls | 2123 | SCT/SCT | NEW | NEW | NEW/CLS/NEW | Basic, Hardware |
| `{450D8FBA-AD25-11D0-98A8-0800361B1103}` | Documents | Personal | A_MyDocuments | mydocuments |  | SCT/SCT | AHK | AHK | DOA/AHK/AHK | Basic, Contents |
| `{2227A280-3AEA-1069-A2DE-08002B30309D}` | Printers and Faxes | PrintersFolder |  | printers | 2126 | SCT/SCT | NEW | NEW | CLS/TCC/NEW | Basic, Hardware |
| `{645FF040-5081-101B-9F08-00AA002F954E}` | Recycle Bin | RecycleBinFolder |  | trash | 2127 | SCT/SCT | NEW | NEW | DOA/TCC/NEW | Basic |
| `{2559a1f8-21d7-11d4-bdaf-00c04f60b9f0}` | Windows Search |  |  |  |  | CLS/CLS | NEW | NEW | NEW/NEW/NEW | Basic |
| `{374DE290-123F-4565-9164-39C4925E467B}` | Downloads | Downloads |  | downloads |  | CLS/CLS | SCT | CLS | CLS/CLS/CLS | Basic, Contents |
| `{B4BFCC3A-DB2C-424C-B029-7FE99A87C641}` | Desktop | Desktop | A_Desktop | desktop | 2121 | CLS/CLS | SCT | CLS | DOA/TCC/CLS | Basic |
| `?{4BD8D571-6D19-48D3-BE97-422220080E43}` | My Music | MusicLibrary |  | mymusic |  | CLS/CLS | SCT | CLS | DOA/CLS/CLS | Basic, Contents |
| `?{18989B1D-99B5-455B-841C-AB7C74E4DDFC}` | My Video | My Video |  | myvideos |  | CLS/CLS | SCT | CLS | DOA/CLS/CLS | Basic, Contents |
| `?{33E28130-4E1E-4676-835A-98395C3BC3BB}` | Pictures | My Pictures |  | mypictures |  | CLS/CLS | SCT | CLS | DOA/CLS/CLS | Basic, Contents |

### Power User (26)

| Key | Default name | Shell constant | AHK | DOpus | TC | Explorer | Dialog | Console | DOpus/TC/QAPc | Categories |
|---|---|---|---|---|---|---|---|---|---|---|
| `{4234d49b-0245-4df3-b780-3893943456e1}` | Applications |  |  |  |  | CLS/CLS | NEW | NEW | NEW/NEW/NEW | Power User |
| `{031E4825-7B94-4dc3-B131-E946B44C8DD5}` | Libraries | Libraries |  | libraries |  | SCT/SCT | SCT | NEW | DOA/CLS/NEW | Power User, Contents |
| `{1f3427c8-5c10-4210-aa03-2ee45287d668}` | User Pinned | User Pinned |  |  |  | SCT/SCT | SCT | NEW | CLS/NEW/NEW | Power User |
| `{ED7BA470-8E54-465E-825C-99712043E01C}` | Control Panel (All Tasks) |  |  |  |  | CLS/CLS | NEW | NEW | CLS/NEW/NEW | Power User, Hardware |
| `{6DFD7C5C-2451-11d3-A299-00C04F8EF6AF}` | Folder Options |  |  |  |  | CLS/CLS | NEW | NEW | NEW/NEW/NEW | Power User |
| `{78F3955E-3B90-4184-BD14-5397C15F1EFC}` | Performance Information and Tools |  |  |  |  | CLS/CLS | NEW | NEW | NEW/NEW/NEW | Power User |
| `{35786D3C-B075-49b9-88DD-029876E11C01}` | Portable Devices |  |  |  |  | CLS/CLS | NEW | NEW | CLS/NEW/NEW | Power User, Hardware |
| `{22877a6d-37a1-461a-91b0-dbda5aaebc99}` | Recent Places |  |  |  |  | CLS/CLS | NEW | NEW | CLS/NEW/NEW | Power User, Contents |
| `{3080F90D-D7AD-11D9-BD98-0000947B0257}` | Show Desktop |  |  |  |  | CLS/CLS | NEW | NEW | NEW/NEW/NEW | Power User |
| `{05d7b0f4-2121-4eff-bf6b-ed3f69b894d9}` | Notification Area Icons |  |  |  |  | CLS/CLS | NEW | NEW | NEW/NEW/NEW | Power User |
| `?{A63293E8-664E-48DB-A079-DF759E0509F7}` | Templates | Templates |  | templates |  | CLS/CLS | SCT | CLS | DOA/CLS/CLS | Power User |
| `?{A77F5D77-2E2B-44C3-A6A2-ABA601054A51}` | Programs Folder (Start Menu) | Start Menu | A_Programs | programs |  | CLS/CLS | SCT | CLS | DOA/AHK/AHK | Power User |
| `?{D9DC8A3B-B784-432E-A781-5A1130A75963}` | History | History |  | history |  | CLS/CLS | NEW | CLS | DOA/CLS/CLS | Power User |
| `?{52a4f021-7b75-48a9-9f6b-4b87a210bc8f}` | Quick Launch | Quick Launch |  |  |  | CLS/CLS | SCT | CLS | CLS/CLS/CLS | Power User, Contents |
| `?{AE50C081-EBD2-438A-8655-8A092E34987A}` | Recent Items | Recent |  | recent |  | CLS/CLS | NEW | CLS | DOA/CLS/CLS | Power User, Contents |
| `?{625B53C3-AB48-4EC1-BA1F-A1EF4146FC19}` | Start Menu | Start Menu | A_StartMenu | start |  | CLS/CLS | SCT | CLS | DOA/CLS/CLS | Power User |
| `?{B97D20BB-F46A-4C97-BA10-5E3608430854}` | Startup | Startup | A_Startup | startup |  | CLS/CLS | SCT | CLS | DOA/CLS/CLS | Power User |
| `%LocalAppData%\Packages\Microsoft.MicrosoftEdge_8wekyb3d8bbwe\AC\MicrosoftEdge\Cookies` | Cookies |  |  | cookies |  | CLS/CLS | CLS | CLS | DOA/CLS/CLS | Power User |
| `%APPDATA%\Microsoft\Windows\Cookies` | Cookies |  |  | cookies |  | CLS/CLS | CLS | CLS | DOA/CLS/CLS | Power User |
| `%LOCALAPPDATA%\Microsoft\Windows\Temporary Internet Files` | Cache | Cache |  |  |  | SCT/SCT | SCT | CLS | CLS/CLS/CLS | Power User |
| `%windir%\system32\taskmgr.exe` | Task Manager |  |  |  |  | CLS/CLS | CLS | CLS | NEW/NEW/CLS | Power User |
| `%windir%\system32\diskmgmt.msc` | Disk Management |  |  |  |  | CLS/CLS | CLS | CLS | NEW/NEW/CLS | Power User |
| `%temp%` | Temporary Files |  | A_Temp | temp |  | CLS/CLS | CLS | CLS | DOA/CLS/CLS | Power User |
| `?{8983036C-27C0-404B-8F08-102D10DCFD74}` | Send To | SendTo |  |  |  | CLS/CLS | SCT | CLS | CLS/CLS/CLS | Power User |
| `?{1AC14E77-02E7-4E5D-B744-2EB1AE5198B7}` | System32 | System |  |  |  | CLS/CLS | SCT | CLS | CLS/CLS/CLS | Power User |
| `rundll32 sysdm.cpl,EditEnvironmentVariables` | Environment Variables |  |  |  |  | CLS/CLS | CLS | CLS | DOA/CLS/CLS | Power User |

### Sysadmin (20)

| Key | Default name | Shell constant | AHK | DOpus | TC | Explorer | Dialog | Console | DOpus/TC/QAPc | Categories |
|---|---|---|---|---|---|---|---|---|---|---|
| `{D20EA4E1-3957-11d2-A40B-0C5020524153}` | Administrative Tools | Common Administrative Tools |  | commonadmintools |  | CLS/CLS | NEW | NEW | DOA/NEW/NEW | Sysadmin |
| `{B4FB3F98-C1EA-428d-A78A-D1F5659CBA93}` | HomeGroup | HomeGroupFolder |  |  |  | SCT/SCT | SCT | NEW | CLS/CLS/NEW | Sysadmin, Hardware |
| `{7007ACC7-3202-11D1-AAD2-00805FC1270E}` | Network Connections | ConnectionsFolder |  |  |  | SCT/SCT | NEW | NEW | CLS/CLS/NEW | Sysadmin, Hardware |
| `{F02C1A0D-BE21-4350-88B0-7367FC96EF3C}` | Network | NetworkPlacesFolder |  | network | 2125 | SCT/SCT | SCT | NEW | DOA/TCC/NEW | Sysadmin, Hardware |
| `{59031a47-3f72-44a7-89c5-5595fe6b30ee}` | User Folder | Profile |  | profile |  | SCT/SCT | SCT | NEW | DOA/CLS/NEW | Sysadmin |
| `{BD84B380-8CA2-1069-AB1D-08000948534}` | Fonts | Fonts |  | fonts | 2124 | SCT/SCT | NEW | NEW | DOA/TCC/NEW | Sysadmin |
| `{B98A2BEA-7D42-4558-8BD1-832F41BAC6FD}` | Backup and Restore |  |  |  |  | CLS/CLS | NEW | NEW | NEW/NEW/NEW | Sysadmin |
| `{BB06C0E4-D293-4f75-8A90-CB05B6477EEE}` | System |  |  |  |  | CLS/CLS | NEW | NEW | NEW/NEW/NEW | Sysadmin, Hardware |
| `?{DFDF76A2-C82A-4D63-906A-5644AC457385}` | Public Folder | Public |  | common |  | CLS/CLS | SCT | CLS | DOA/CLS/CLS | Sysadmin |
| `?{48DAF80B-E6CF-4F4E-B800-0E69D84EE384}` | Public Libraries | PublicLibraries |  |  |  | CLS/CLS | SCT | CLS | CLS/CLS/CLS | Sysadmin |
| `?{C4AA340D-F20F-4863-AFEF-F87EF2E6BA25}` | Common Desktop | Common Desktop | A_DesktopCommon | commondesktopdir |  | CLS/CLS | SCT | CLS | DOA/CLS/CLS | Sysadmin |
| `?{A4115719-D62E-491D-AA7C-E74B8BE3B067}` | Common Start Menu | Common Start Menu | A_StartMenuCommon | commonstartmenu |  | CLS/CLS | SCT | CLS | DOA/CLS/CLS | Sysadmin |
| `?{82A5EA35-D9CD-47C5-9629-E15D2F714E6E}` | Common Startup | Common Startup | A_StartupCommon | commonstartup |  | CLS/CLS | SCT | CLS | DOA/CLS/CLS | Sysadmin |
| `%APPDATA%` | Application Data | AppData | A_AppData | appdata |  | CLS/CLS | SCT | CLS | DOA/CLS/CLS | Sysadmin |
| `%APPDATA%\Microsoft\SystemCertificates` | System Certificates | SystemCertificates |  |  |  | CLS/CLS | SCT | CLS | CLS/CLS/CLS | Sysadmin |
| `%ALLUSERSPROFILE%` | Common Application Data | Common AppData | A_AppDataCommon | commonappdata |  | CLS/CLS | SCT | CLS | DOA/CLS/CLS | Sysadmin |
| `%ProgramFiles%` | Program Files | ProgramFiles | A_ProgramFiles | programfiles |  | CLS/CLS | SCT | CLS | DOA/CLS/CLS | Sysadmin |
| `%ProgramFiles(x86)%` | Program Files (x86) | ProgramFilesX86 |  | programfilesx86 |  | CLS/CLS | SCT | CLS | DOA/CLS/CLS | Sysadmin |
| `%windir%\system32\eventvwr.exe` | Event Viewer |  |  |  |  | CLS/CLS | CLS | CLS | NEW/NEW/CLS | Sysadmin |
| `%windir%` | Windows | Windows | A_WinDir | windows |  | CLS/CLS | CLS | CLS | DOA/CLS/CLS | Sysadmin |

### Contents (12)

| Key | Default name | Shell constant | AHK | DOpus | TC | Explorer | Dialog | Console | DOpus/TC/QAPc | Categories |
|---|---|---|---|---|---|---|---|---|---|---|
| `{450D8FBA-AD25-11D0-98A8-0800361B1103}` | Documents | Personal | A_MyDocuments | mydocuments |  | SCT/SCT | AHK | AHK | DOA/AHK/AHK | Basic, Contents |
| `{ED228FDF-9EA8-4870-83b1-96b02CFE0D52}` | Games Explorer | Games |  |  |  | SCT/SCT | NEW | NEW | NEW/CLS/NEW | Contents |
| `{031E4825-7B94-4dc3-B131-E946B44C8DD5}` | Libraries | Libraries |  | libraries |  | SCT/SCT | SCT | NEW | DOA/CLS/NEW | Power User, Contents |
| `{323CA680-C24D-4099-B94D-446DD2D7249E}` | Favorites |  |  | favorites |  | CLS/CLS | CLS | NEW | DOA/NEW/NEW | Contents |
| `{3080F90E-D7AD-11D9-BD98-0000947B0257}` | Flip 3D |  |  |  |  | CLS/CLS | NEW | NEW | NEW/NEW/NEW | Contents |
| `{22877a6d-37a1-461a-91b0-dbda5aaebc99}` | Recent Places |  |  |  |  | CLS/CLS | NEW | NEW | CLS/NEW/NEW | Power User, Contents |
| `{374DE290-123F-4565-9164-39C4925E467B}` | Downloads | Downloads |  | downloads |  | CLS/CLS | SCT | CLS | CLS/CLS/CLS | Basic, Contents |
| `?{4BD8D571-6D19-48D3-BE97-422220080E43}` | My Music | MusicLibrary |  | mymusic |  | CLS/CLS | SCT | CLS | DOA/CLS/CLS | Basic, Contents |
| `?{18989B1D-99B5-455B-841C-AB7C74E4DDFC}` | My Video | My Video |  | myvideos |  | CLS/CLS | SCT | CLS | DOA/CLS/CLS | Basic, Contents |
| `?{33E28130-4E1E-4676-835A-98395C3BC3BB}` | Pictures | My Pictures |  | mypictures |  | CLS/CLS | SCT | CLS | DOA/CLS/CLS | Basic, Contents |
| `?{52a4f021-7b75-48a9-9f6b-4b87a210bc8f}` | Quick Launch | Quick Launch |  |  |  | CLS/CLS | SCT | CLS | CLS/CLS/CLS | Power User, Contents |
| `?{AE50C081-EBD2-438A-8655-8A092E34987A}` | Recent Items | Recent |  | recent |  | CLS/CLS | NEW | CLS | DOA/CLS/CLS | Power User, Contents |

### Hardware (10)

| Key | Default name | Shell constant | AHK | DOpus | TC | Explorer | Dialog | Console | DOpus/TC/QAPc | Categories |
|---|---|---|---|---|---|---|---|---|---|---|
| `{20D04FE0-3AEA-1069-A2D8-08002B30309D}` | Computer | MyComputerFolder |  | mycomputer | 2122 | SCT/SCT | SCT | NEW | DOA/TCC/NEW | Basic, Hardware |
| `{21EC2020-3AEA-1069-A2DD-08002B30309D}` | Control Panel (Icons view) | ControlPanelFolder |  | controls | 2123 | SCT/SCT | NEW | NEW | NEW/CLS/NEW | Basic, Hardware |
| `{B4FB3F98-C1EA-428d-A78A-D1F5659CBA93}` | HomeGroup | HomeGroupFolder |  |  |  | SCT/SCT | SCT | NEW | CLS/CLS/NEW | Sysadmin, Hardware |
| `{7007ACC7-3202-11D1-AAD2-00805FC1270E}` | Network Connections | ConnectionsFolder |  |  |  | SCT/SCT | NEW | NEW | CLS/CLS/NEW | Sysadmin, Hardware |
| `{F02C1A0D-BE21-4350-88B0-7367FC96EF3C}` | Network | NetworkPlacesFolder |  | network | 2125 | SCT/SCT | SCT | NEW | DOA/TCC/NEW | Sysadmin, Hardware |
| `{2227A280-3AEA-1069-A2DE-08002B30309D}` | Printers and Faxes | PrintersFolder |  | printers | 2126 | SCT/SCT | NEW | NEW | CLS/TCC/NEW | Basic, Hardware |
| `{ED7BA470-8E54-465E-825C-99712043E01C}` | Control Panel (All Tasks) |  |  |  |  | CLS/CLS | NEW | NEW | CLS/NEW/NEW | Power User, Hardware |
| `{35786D3C-B075-49b9-88DD-029876E11C01}` | Portable Devices |  |  |  |  | CLS/CLS | NEW | NEW | CLS/NEW/NEW | Power User, Hardware |
| `{BB06C0E4-D293-4f75-8A90-CB05B6477EEE}` | System |  |  |  |  | CLS/CLS | NEW | NEW | NEW/NEW/NEW | Sysadmin, Hardware |
| `%windir%\system32\compmgmt.msc` | Computer Management |  |  |  |  | CLS/CLS | CLS | CLS | NEW/NEW/CLS | Hardware |
