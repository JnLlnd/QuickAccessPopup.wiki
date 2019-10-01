## Special Folders

(this page has not been updated for QAP v10 yet)

### Special Folder Objects (g_objSpecialFolders) definition:
  * Key: strClassIdOrPath
  * Value: objOneSpecialFolder

### Special Folder Object (objOneSpecialFolder) definition:
  * strClassIdOrPath: key to access one Special Folder object (example: g_objSpecialFolders[strClassIdOrPath]
  * objSpecialFolder.ShellConstantText: text constant used to navigate using Explorer or Dialog box? What with DOpus and TC?
  * objSpecialFolder.ShellConstantNumeric: numeric ShellSpecialFolderConstants constant 
  * objSpecialFolder.AHKConstant: AutoHotkey constant
  * objSpecialFolder.DOpusAlias: Directory Opus constant
  * objSpecialFolder.TCCommand: Total Commander constant
  * objSpecialFolder.DefaultName:
  * objSpecialFolder.DefaultIcon: icon resource name in the format "file,index"
  * objSpecialFolder.Use4NavigateExplorer:
  * objSpecialFolder.Use4NewExplorer:
  * objSpecialFolder.Use4Dialog:
  * objSpecialFolder.Use4Console:
  * objSpecialFolder.Use4DOpus:
  * objSpecialFolder.Use4TC:
  * objSpecialFolder.Use4FPc:

### Constants for "use" flags:
  * CLS: Class ID
  * SCT: Shell Constant Text
  * SCN: Shell Constant Numeric
  * DOA: Directory Opus Alias
  * TCC: Total Commander Commands

### Usage flags:
  * strUse4NavigateExplorer
  * strUse4NewExplorer
  * strUse4Dialog
  * strUse4Console
  * strUse4DOpus
  * strUse4TC
  * strUse4FPc

### Special Folders list: g_objClassIdOrPathByDefaultName
  * Key: default localized name (like "Recycle Bin" or "Corbeille")
  * Value: ClassId or path (strClassIdOrPath), saved to ini file

