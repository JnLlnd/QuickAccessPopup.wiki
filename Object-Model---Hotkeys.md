# Object Model - Hotkeys (Shortcuts and Hotstrings)

(updated for QAP v12.4.9 — see `class Triggers` and `Container.BuildMenu()` in `QuickAccessPopup.ahk`)

QAP uses three kinds of triggers:
* **Popup menu hotkeys**: mouse or keyboard hotkeys opening the QAP menu or the Alternative menu
* **Shortcuts**: mouse or keyboard hotkeys launching a favorite
* **Hotstrings**: typed strings launching a favorite

Hotkeys (or shortcuts) are keyboard, mouse or joystick shortcuts supported by AutoHotkey, using the AutoHotkey hotkey syntax (see https://www.autohotkey.com/docs/v1/Hotkeys.htm#Symbols). In QAP, the absence of hotkey is represented by an empty string or the internal code "None" (not localized; see `HasShortcut()`). Hotstrings use the AutoHotkey hotstring syntax (see https://www.autohotkey.com/docs/v1/Hotstrings.htm), but QAP creates them dynamically with the `Hotstring()` function.

## Popup menu hotkeys (o_PopupHotkeys)
* `o_PopupHotkeys := new Triggers.PopupHotkeys` (replaces `g_arrPopupHotkeys` and related arrays)
* `o_PopupHotkeys.SA`: array of 4 `Triggers.PopupHotkeys.PopupHotkey` objects
* `o_PopupHotkeys.aaPopupHotkeysByNames`: index of these objects by internal name
* Methods: `EnablePopupHotkeys()`, `BackupPopupHotkeys()` (when opening Options), `RestorePopupHotkeys()` (when cancelling Options changes)

| # | Internal name (ini value name) | Default | Action |
|---|---|---|---|
| 1 | NavigateOrLaunchHotkeyMouse | `MButton` (middle mouse button) | open the QAP menu |
| 2 | NavigateOrLaunchHotkeyKeyboard | `#W` (Win+W) | open the QAP menu |
| 3 | AlternativeHotkeyMouse | `+MButton` (Shift+middle mouse button) | open the Alternative menu |
| 4 | AlternativeHotkeyKeyboard | `+#W` (Shift+Win+W) | open the Alternative menu |

* Saved in the `[Global]` section of the settings file (like `NavigateOrLaunchHotkeyKeyboard=#W`)
* The QAP menu hotkeys (1 and 2) are created with two variants: first under `Hotkey, If, CanNavigate(A_ThisHotkey)` (the menu navigates in the target window: Explorer, dialog box or console), then under `Hotkey, If, CanLaunch(A_ThisHotkey)` (the menu launches favorites); "if more than one variant of a hotkey is eligible to fire, only the one created earliest will fire"
* `Triggers.PopupHotkeys.PopupHotkey` object:
  * `.P_strAhkHotkey`: property, the hotkey in AHK syntax; setting it updates `.AA.strPopupHotkeyText` and `.AA.strPopupHotkeyTextShort`
  * `.AA.strPopupHotkeyInternalName`, `.AA.strPopupHotkeyDefault`, `.AA.strPopupHotkeyPrevious` (backup), `.AA.strPopupHotkeyLocalizedName`, `.AA.strPopupHotkeyLocalizedDescription`
  * `EnableHotkey(strActionType, strTriggerType)`: disable the previous hotkey and enable the new one with the label `[Navigate|Launch|Alternative]Hotkey[Mouse|Keyboard]`

### Exclusion lists
* Mouse trigger exclusion list (Options, Popup menu): `[Global] ExclusionMouseList` (pipe-separated conditions, see `MeetConditions()` in [Containers](Object-Model---Containers)) and `ExclusionMouseListWhitelist` (0 blocked list, 1 approved list)
  * conditions prefixed with "\*" also apply to the dialog boxes of these applications (see `Settings.IniValueExclusionMouseList.SplitExclusionList()`, which splits the list in `.strExclusionMouseListApp` and `.strExclusionMouseListDialog`)
* Keyboard triggers and shortcuts exclusion list (Options, Advanced launch): `[Global] HotkeyTriggerExclusionList` and `HotkeyTriggerExclusionListWhitelist`, checked by `CanHotkeyTrigger()`

## Shortcuts (since v8.7.1.93)
* Each favorite can have a shortcut, saved in field 20 of the favorite line (`strFavoriteShortcut`, see [Favorites](Object-Model---Favorites)), in AHK syntax (like `+^s`)
* Shortcuts are enabled when the menu is built (`Container.BuildMenu()`), under `Hotkey, If, CanHotkeyTrigger()`, with the label `OpenFavoriteFromShortcut`
* Shortcuts and hotstrings of hidden favorites (`intFavoriteDisabled` -1) stay active; they are not enabled for items skipped by `Container.GetMenuItemDisplay()` when the menu is built: disabled favorites (1), completed tasks when they are hidden and items of an adaptive menu whose conditions are not met (see [Containers](Object-Model---Containers))
* Shortcuts can be used in Shared menus, but if the same shortcut is used in more than one favorite, only the last favorite shortcut remains active
* When a shortcut is activated, QAP retrieves its favorite object and uses its options (arguments, working directory, window options, etc.)
* QAP features have a default shortcut (see `strDefaultShortcut` in [QAP Features](Object-Model---QAP-Features)), proposed when adding the QAP feature favorite if this shortcut is not already used
* Shortcuts and hotstrings are displayed in the menu after the favorite name (see `MenuNameReminder()`)

### Favorites by shortcut (g_aaItemsByShortcut)
* Replaces `g_objFavoritesObjectsByShortcut`
* Key: shortcut in AHK syntax (concatenated with "" to keep the text format of keys like "+1")
* Value: favorite object (`Container.Item`)

## Hotstrings (since v8.7.1.94)
* Each favorite can have a hotstring, saved in field 21 of the favorite line (`strFavoriteHotstring`) in the AHK format `:options:trigger` (since v8.7.1.96; was `trigger:options` in v8.7.1.94 and v8.7.1.95)
* `SplitHotstring()`, `GetHotstringTrigger()` and `GetHotstringOptions()` split the hotstring; `GetHotstringOptionsLong()` returns the options as localized text
* Hotstrings are enabled when the menu is built, with `Hotstring(PrepareHotstringForFunction(...), "OpenFavoriteFromHotstring", "On")`
  * `PrepareHotstringForFunction()` inserts before the favorite's options the options `X` (execute, `g_strHotstringOptionsExecute`) and `SEK` (`g_strHotstringOptionsKeyboardDelay`) followed by the keyboard delay from Options (`[Global] HotstringsDefaultKeyboardDelay`, default 10), like `:XSEK10C:trigger`
* Default options for new hotstrings: `[Global] HotstringsDefaultOptions`

### Hotstring options

| Option | Meaning |
|---|---|
| `C` | case sensitive (`C1` from v8.9 beta to v9.0.2 is still supported) |
| `?` | expand inside words |
| `B0` | keep the hotstring (do not delete the typed trigger) |
| `*` | do not wait for an ending key (the favorite is launched as soon as the trigger is typed) |
| `O` | omit the ending character |

### Favorites by hotstring (g_dicItemsByHotstring)
* Replaces `g_objFavoritesObjectsByHotstring`
* Created with the `Scripting.Dictionary` COM object to support case sensitive keys
* Key: hotstring in the format `:options:trigger`
* Value: favorite object (`Container.Item`)

## Alternative menu hotkeys
* Each Alternative menu feature can have its own hotkey, saved in the section `[AlternativeMenuHotkeys]` with the QAP Feature code as key, and a keyboard modifier, saved in the section `[AlternativeMenuModifiers]` (see [QAP Features](Object-Model---QAP-Features))

## Hotkey utilities
### Triggers.HotkeyParts
Splits a hotkey in its parts and returns its text (replaces `SplitHotkey()`):
* `new Triggers.HotkeyParts(strHotkey)`
* `.strModifiers`: modifier part (like "!" for Alt+Q or Alt+MButton, can include "<" or ">" for left or right modifiers)
* `.strKey`: keyboard key (like "Q" for Alt+Q), empty if the hotkey is a mouse button
* `.strMouseButton`: mouse button (like "MButton" for Alt+MButton), empty if the hotkey is a keyboard key; "None" if there is no hotkey
* `Hotkey2Text(blnShort := false)`: localized text of the hotkey, in long or short format (like "Shift+Ctrl+S")

### Triggers.MouseButtons (o_MouseButtons)
* `o_MouseButtons := new Triggers.MouseButtons`
* Mouse buttons internal names: None, LButton, MButton, RButton, XButton1, XButton2, WheelUp, WheelDown, WheelLeft, WheelRight
* `.SA`: array of `Triggers.MouseButtons.MouseButton` objects (`.strInternalName`, `.strLocalizedName`, `.strLocalizedNameShort`)
* `.aaMouseButtonInternalNames` and `.aaMouseButtonLocalizedNames`: indexes of buttons by name
* Methods: `GetMouseButtonInternal4LocalizedName()`, `GetMouseButtonLocalized4InternalName()`, `IsMouseButton()`, `GetDropDownList()`

## History
* Before v8.1: hotkeys were associated to favorite locations (`g_objHotkeysByLocation`); favorites with the same location shared the same hotkey
* From v8.1 to v8.7.1.1: hotkeys were associated to the combination "name|location" (`g_objHotkeysByNameLocation`), saved apart from the favorites
* Since v8.7.1.93: shortcuts are saved in each favorite (field 20); hotstrings added in v8.7.1.94 (field 21)
