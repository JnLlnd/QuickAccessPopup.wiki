## QAP Features (TO REVISIT AFTER DEV)

(this page has not been updated for QAP v10 yet)

### QAP Feature Objects (g_objQAPFeatures) definition:
  * Key: strQAPFeatureCode (including {})
  * Value: objOneQAPFeature
  * Codes: {Current Folders}, {Recent Folders}, {Clipboard}, {About}, {Support}, {Help}, {Options}, {Add This Folder}, {Copy Favorite Location} and {Settings}

### QAP Feature Object (objOneQAPFeature) definition:
  * objOneQAPFeature.LocalizedName: QAP Feature localized label (SHOULD BE SAME NAME IF FAVORITE APPEARS IN MORE THAN ONE MENU)
  * objOneQAPFeature.QAPFeatureMenuName: menu to be added to the menu (excluding the starting ":"), empty if no submenu associated to this QAP feature
  * objOneQAPFeature.QAPFeatureCommand: command to be executed when this favorite is selected (excluding the ending ":")
  * objOneQAPFeature.QAPFeatureAlternativeOrder: order of feature in the Alternative Menu displayed before user choose the target favorite (0 if not Alternative menu feature)
  * objOneQAPFeature.DefaultIcon: default icon (in the "file,index" format)
  * objOneQAPFeature.DefaultHotkey: default hotkey (string like "+^s")
  * objOneQAPFeature.CurrentHotkey: current hotkey (string like "+^s") for Alternative menu, set by LoadIniPopupHotkeys
  
### QAP Features list by names: g_objQAPFeaturesCodeByDefaultName
  * Key: default localized name (like "Add This Folder")
  * Value: QAP Feature code (strQAPFeatureCode) ("{default English name}", like "{Add This Folder}"), saved to ini file
  * Allow to retrieve the QAP feature code from a list of feature names in gui

### QAP Features list by codes: g_objQAPFeaturesDefaultNameByCode
  * Key: QAP Feature code (strQAPFeatureCode) ("{default English name}", like "{Add This Folder}"), saved to ini file
  * Value: default localized name (like "Add This Folder")
  * QAP features names are not saved to ini file; instead, when loading thew ini file, QAP feature's name are retrieved in the current language from this object

### QAP Alternative Menu Features codes list by order: g_objQAPFeaturesAlternativeCodeByOrder
  * Key: QAP Feature code (strQAPFeatureCode) ("{default English name}", like "{Add This Folder}"), saved to ini file
  * Value: QAP Feature Object (objOneQAPFeature)
  * Order used to build the Alternative menu and display Alternative menu features in Options
  * The .Hotkey value is saved to ini file
