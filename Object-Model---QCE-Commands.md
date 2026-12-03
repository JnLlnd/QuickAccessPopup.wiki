# Object Model - QCE Commands (Clipboard Commands)

(updated for QAP v12.4.9 — see `class QCEcommands` and the "QCE COMMANDS" section of `Container.Item.OpenFavorite()` in `QuickAccessPopup.ahk`)

QCE commands (also called "Clipboard Commands" in the user interface) are favorites of type `QCE` (see [Favorites](Object-Model---Favorites)) running a command of Quick Clipboard Editor (QCE), a free companion app transforming the text in the Clipboard (change case, find and replace, sort, filter, encode, etc.). QAP does not transform the Clipboard itself: it receives the list of available commands from a QCE receiver and sends the selected command to this receiver.

User documentation: https://www.quickaccesspopup.com/qce/ and https://clipboard.quickaccesspopup.com/

## QCE receivers
QAP communicates with one of two QCE background apps:

| Receiver | `aaQCEReceiverExe` key | Executable (setup mode) | Executable (portable mode) |
|---|---|---|---|
| QCE Receiver (full QCE installed and running) | `Receiver` | `QuickClipboardEditor-Receiver.exe` | `QuickClipboardEditor-64-bit-Receiver.exe` or `QuickClipboardEditor-32-bit-Receiver.exe` (the one running, else the same build as QAP) |
| QCE Receiver Lite (distributed with QAP) | `ReceiverLite` | `QuickClipboardEditor-ReceiverLite.exe` | `QuickClipboardEditor-ReceiverLite.exe` |

* At startup (`QCEcommands.__New()`), if QCE Receiver is not running, QAP launches `QuickClipboardEditor-ReceiverLite.exe /FromQAP` from the QAP folder (and waits up to 2 seconds), unless the option `[Global] DoNotLaunchQCEReceiver` is on (Options, Advanced: "Never launch Quick Clipboard Editor Receiver Lite with QAP")
* QCE Receiver Lite offers only the built-in QCE commands that do not require parameters (like the Change case commands); the categories of Saved commands are empty and selecting one opens the "Install Quick Clipboard Editor" window (`GuiInstallQCE`, once per Add Favorite dialog box) with buttons to download QCE (https://clipboard.quickaccesspopup.com/download-quick-clipboard-editor/) or get help (https://www.quickaccesspopup.com/qce/)
* When QAP exits, it sends the message `Shutdown` to QCE Receiver Lite (not when running QAP from the `.ahk` script, to avoid closing the production receiver during development)

### Messages
* `QCEcommands.QCERisRunning(strReceiverType)`: sends the message `0x2225` to the receiver (hidden window, `ahk_exe` title); the receiver replies 1 if it runs
* QAP sends text messages to the receivers with `Send_WM_COPYDATA(strString, strTargetTitle)` (`WM_COPYDATA`, returns 1 if success) and receives their replies in `RECEIVE_MESSENGER()` (`OnMessage(0x4a, ...)`)
* QAP tries QCE Receiver first, then QCE Receiver Lite; if none replies, the error `OopsQCEReceiverError` (loading commands) or `OopsQCECommandErrorSending` (launching a command) is displayed with the help message `OopsQCEReceiverHelp`

| Message sent | Purpose |
|---|---|
| `List\|ahk_exe <QAP script name> ahk_class JeanLalonde.ca` | request the list of commands, with the QAP return address |
| `Copy\|<seconds>` | copy the selected text in the active application to the Clipboard |
| `<category>\|<command name>` | execute a command of the categories Case, Encode, Decode, Paste or PastePinned |
| `Exec\|<command name>` | execute a Saved command (other categories) |
| `Paste` | paste the Clipboard to the active application |
| `Shutdown` | quit QCE Receiver Lite |

## List of commands (o_QCEcommands)
* `o_QCEcommands := new QCEcommands`
* `RequestQCEcommands()`: sends the `List` message; QAP requests the list each time the Add or Edit Favorite dialog box of a QCE command loads its TreeView (`LoadTreeviewQCE`, also with the link "Refresh the list" in the Add Favorite dialog box), so commands created in QCE are available without restarting QAP
* `ReceiveQCEcommands(strQCEData)`: called by `RECEIVE_MESSENGER()` when the received data starts with `QCEcommands`; resets and fills:
  * `.strDataSource`: `Receiver` or `ReceiverLite`
  * `.saQCECommandsCategories`: ordered array of categories (`.strCategoryCode`, `.strCategoryLabel`, `.strCategoryHelp`)
  * `.aaQCECommandsCategoriesLabelsByCodes`: category labels by codes
  * `.AA`: commands by location code `{category~name}`, each with `.strCommandCategory`, `.strCommandCategoryLabel`, `.strCommandName`, `.strCommandLabel` and `.strDefaultIcon` (`iconClipboardCheck`)
* `.aaQCEReceiverExe`: receivers executable names (see [QCE receivers](#qce-receivers))
* For development, if QAP runs from the `.ahk` script and the file `QCE SendMessage-Fake.txt` exists in the script folder, QAP reads the list from this file instead of launching QCE Receiver Lite

### Data format
The list sent by the receiver uses ASCII control characters as separators:
* group separator `Chr(29)` (`g_strGroupSeparator`) between the 3 groups: header, categories, commands
* record separator `Chr(30)` (`g_strRecordSeparator`) between records
* unit separator `Chr(31)` (`g_strUnitSeparator`) between values

| Group | Values |
|---|---|
| 1 header | `QCEcommands`, data source (`Receiver` or `ReceiverLite`) |
| 2 categories | order, code, label, help text (displayed in the Add Favorite dialog box, can include links) |
| 3 commands | category code, command name, command label |

* Commands of the category `Find` are ignored
* For `PastePinned` (Pinned clips), the name is the Pinned clip number (1 to 10) and the label is prefixed with this number (like "1) Beginning of the clip text"); the number 10 is saved as `A` (to keep the order of `.AA` keys) and sent back to QCE as 10

### Categories
Categories received from QCE (v12.4.9), in their order:

| Code | Label | Commands |
|---|---|---|
| `Case` | Change case | built-in: `Lower`, `Upper`, `Title`, `Sentence`, `Toggle`, `SaRcAsM`, `Random` |
| `InsertString` | Insert string | Saved commands |
| `SubString` | Substring | Saved commands |
| `FilterLines` | Filter lines | Saved commands |
| `FilterCharacters` | Filter characters | Saved commands |
| `ReformatPara` | Reformat paragraph | Saved commands |
| `SortOptions` | Sort | Saved commands |
| `FindReplace` | Find and replace | Saved commands |
| `Script` | Script | Saved commands (groups of commands) |
| `ConvertNumber` | Convert number base | Saved commands |
| `ConvertColors` | Convert colors | Saved commands |
| `Encode` | Encode | built-in: `URI`, `XML`, `Hex`, `HTML`, `PHPDouble`, `PHPSingle`, `AHK`, `AHKVarExpression`, `ClipboardAllBase64`, `ClipboardImageBase64` |
| `Decode` | Decode | built-in: same names as Encode |
| `PastePinned` | Paste Pinned clips | Pinned clips 1 to 10 defined in QCE |
| `ExternalTools` | External tools | built-in: `ImageEditor`, `Proofread` |

* The names of Saved commands are the names given by the user in QCE (like "Sort: Reverse order")
* QCE can also send file commands (`FileOpen`, `FileSave`, `FileClipboardBackup`, `FileClipboardRestore`) and Saved commands of other categories; they are listed only if their category is in the categories group

## QCE command favorite
* Type `QCE`, location (field 3) `{category~name}`, like `{Case~Upper}` or `{SortOptions~Sort: Reverse order}`
* Default name in the Add Favorite dialog box: "category label > command label" (like "Change case > UPPER CASE")
* Default icon: `iconClipboardCheck`
* Options saved in field 8 (`strFavoriteLaunchWith`), semicolon separated: `copy before;paste after;seconds`

| # | Item property | Content |
|---|---|---|
| 1 | `blnQCECommandCopyBefore` | 1 copy the selected text before executing the command |
| 2 | `blnQCECommandPasteAfter` | 1 paste the result to the active application after executing the command |
| 3 | `intQCECommandCopyBeforeSeconds` | seconds to wait for the Copy command (default 1); with n > 0, QAP waits up to n seconds and skips the command if the copy fails; with 0, QAP waits 0.5 second (AHK default) and does not skip the command |

* Example: `QCE|Change case > UPPER CASE|{Case~Upper}|iconClipboardCheck||||1;1;1|...`
* QCE command favorites can be launched from the menus, shortcuts, hotstrings, groups, Repeat Last Actions, Quick Launch and the Customize window

### Add Favorite dialog box
* Opened with the QAP feature `{Add Favorite - QCE}` ("Add Favorite - Clipboard Command...", see [QAP Features](Object-Model---QAP-Features)) or by selecting the type in the Add Favorite dialog box
* Basic Settings tab: a TreeView of commands grouped by categories (first category expanded), with the help text of the selected category on the right; double-clicking a command saves the favorite
* Links above the TreeView:
  * with QCE Receiver: "Refresh the list" (Add dialog box only) and "Help on QCE" (https://www.quickaccesspopup.com/qce)
  * with QCE Receiver Lite: "Install Quick Clipboard Editor"
* Advanced Settings tab: the options "Copy the selected text before executing the command" (with the number of seconds) and "Paste to active application after executing the command" (with a link to the QCE help page); these options are disabled for Pinned clips
* The option "Paste after" is displayed only if `[Global] QCECommandShowPasteAfter` is 1 (default, hidden option)

### Launching a QCE command
In `Container.Item.OpenFavorite()`:
1. Build the command message from the location: `<category>|<name>` for the categories Case, Encode, Decode, Paste and PastePinned (Pinned clip `A` sent as 10), else `Exec|<name>`
2. Find a running receiver (QCE Receiver, then QCE Receiver Lite)
3. If "Copy before" is on, send `Copy|<seconds>` and wait 200 ms
4. If the copy succeeded, send the command
5. If the command succeeded and "Paste after" is on, wait 200 ms and send `Paste`
6. On error, display `OopsQCECommandErrorSending`, `OopsQCECommandErrorCopying`, `OopsQCECommandErrorExecuting` (with the command) or `OopsQCECommandErrorPasting`

## Default "My Clipboard Commands" menu
At first launch, or at startup if `[Global] DefaultQCEMenuBuilt` is not 1 (upgrade from a version without QCE commands), QAP adds at the end of the main menu (`AddToIniQCEDefaultMenu` and `AddToIniQCEDefaultMenuFirstLaunch`) the menu "My Clipboard Commands" (`MenuMyQCEMenu`, with an instance number if the name exists) containing:
* the QAP feature `{Add Favorite - QCE}` and a separator
* four Change case commands: `{Case~Upper}` "Convert Clipboard to UPPER CASE", `{Case~Lower}` "Convert Clipboard to lowercase", `{Case~Title}` "Convert Clipboard to Title Case" and `{Case~Toggle}` "Convert Clipboard to tOGGLE cASE"

Then it writes `DefaultQCEMenuBuilt=1`.

## Options
In the `[Global]` section of the settings file (see [Settings File](Settings-File)):

| Value name | Default | Content |
|---|---|---|
| DoNotLaunchQCEReceiver | 0 | 1 never launch QCE Receiver Lite with QAP (Options, Advanced) |
| QCECommandShowPasteAfter | 1 | hidden option: 0 hides the "Paste after" option in the Add and Edit Favorite dialog boxes |
| DefaultQCEMenuBuilt | 0 | internal: 1 when the default "My Clipboard Commands" menu was added |
