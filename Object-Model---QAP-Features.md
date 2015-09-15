# Object Model - QAP Features

## QAP Features (TO REVISIT AFTER DEV)

### QAP Feature Objects (g_objQAPFeatures) definition:
  * Key: strQAPFeatureCode (including {})
  * Value: objOneQAPFeature
  * Codes: {Current Folders}, {Recent Folders}, {Clipboard}, {About}, {Support}, {Help}, {Options}, {Add This Folder}, {Copy Favorite Location} and {Settings}

### QAP Feature Object (objOneQAPFeature) definition:
  * objOneQAPFeature.LocalizedName: QAP Feature localized label (SHOULD NOT BE CHANGED ON A FAVORITE PET FAVORITE BASIS)
  * objOneQAPFeature.QAPFeatureMenuName: menu to be added to the menu (excluding the starting ":"), empty if no submenu associated to this QAP feature
  * objOneQAPFeature.QAPFeatureCommand: command to be executed when this favorite is selected (excluding the ending ":")
  * objOneQAPFeature.DefaultIcon: default icon (in the "file,index" format)
  * objOneQAPFeature.DefaultHotkey: default hotkey (string like "+^s")
  
### Constants for "use" flags:
  * NAV: Navigate
  * NEW: New Explorer
  * NOT: Not supported

### Usage flags:
  * strUse4NavigateExplorer
  * strUse4NewExplorer
  * strUse4Dialog
  * strUse4Console
  * strUse4DOpus
  * strUse4TC
  * strUse4FPc

### QAP Features list by names: g_objQAPFeaturesCodeByDefaultName
  * Key: default localized name (like "Add This Folder")
  * Value: QAP Feature code (strQAPFeatureCode) ("{default English name}", like "{Add This Folder}"), saved to ini file
  * Allow to retrieve the QAP feature code from a list of feature names in gui

### QAP Features list by codes: g_objQAPFeaturesDefaultNameByCode
  * Key: QAP Feature code (strQAPFeatureCode) ("{default English name}", like "{Add This Folder}"), saved to ini file
  * Value: default localized name (like "Add This Folder")
  * QAP features names are not saved to ini file; instead, when loading thew ini file, QAP feature's name are retrieved in the current language from this object

