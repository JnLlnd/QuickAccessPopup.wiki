# Object Model - Tasks

(updated for QAP v12.4.9.4 — see `UpdateTaskStatus()`, `Container.TaskNameWithDates()`, `GuiFavoriteTabTaskOptions` and `GuiTasksManage` in `QuickAccessPopup.ahk`)

A task is a container (like a menu) grouping the favorites (folders, documents, applications, URLs, etc.) needed to do a piece of work, with task properties: start date, due date, status, category, end date and the "Mark as done", "Launch all items" and "Pin to Main menu" options. The task menu item shows a status icon and the task dates, and its submenu ends with commands to launch all its items, mark the task as done, edit it or pin it to the Main menu. The "Manage tasks" dialog box gives a global view of the tasks in all menus. User documentation: https://www.quickaccesspopup.com/what-are-tasks/

## Task container
* Favorite type `Task` (see [Favorites](Object-Model---Favorites)), container type `Task` (`Container.AA.strMenuType`, see [Containers](Object-Model---Containers))
* Like a menu, a task can contain any type of favorite and submenus (including other tasks); it cannot be added to a group
* Like menus, tasks support the container properties: auto sort (field 11), menu icons size (field 5), adaptive menu (field 8), reopen after launching item (field 37) and notes (field 40)
* A task has no custom icon: in menus, its icon is always the icon of its status (see [Statuses](#statuses))
* A task with no item is displayed disabled (grayed) in the menu
* Removing a task removes all its items (prompt `DialogFavoriteRemoveTaskPrompt`)

## Task properties
Saved in field 39 of the task favorite line, sub-values separated by ";" in a fixed order (future values will be added at the end):

`start date;due date;status;category;end date;launch all;pinned;no mark as done`

| # | Item property | Content |
|---|---|---|
| 1 | `strTaskStartDate` | start date-time `YYYYMMDDHH24MISS`, empty if none |
| 2 | `strTaskDueDate` | due date-time `YYYYMMDDHH24MISS`, empty if none |
| 3 | `strTaskStatus` | `Upcoming`, `InProgress`, `Overdue`, `Done` or `Abandoned` (empty when created by QAP, then computed) |
| 4 | `strTaskCategory` | free text, cannot contain "\|" or ";" (refused with the message `DialogTaskCategoryNoSeparator`) |
| 5 | `strTaskEndDate` | end date-time `YYYYMMDDHH24MISS`, set when the task is Done or Abandoned, else empty |
| 6 | `blnTaskLaunchAll` | 1 to add the "Launch all items" command to the task menu (see [Task menu](#task-menu)), else empty or 0 (added in v12.4.9.2) |
| 7 | `blnTaskPinned` | 1 to show the task at the top of the Main menu (see [Pinned tasks](#pinned-tasks)), else empty or 0 (added in v12.4.9.2); always empty for tasks in collaborative or centralized Shared menus, see [Pinned tasks in Shared menus](#pinned-tasks-in-shared-menus) (v12.4.9.3) |
| 8 | `blnTaskNoMarkDone` | 1 to remove the "✓ Mark as done" command from the task menu (see [Task menu](#task-menu)), else empty or 0 (added in v12.4.9.3; saved as the opposite of the Task Options checkbox so that tasks saved before this option keep the command) |

* Example: `Task|Discover QAP Tasks|> My Tasks > Discover QAP Tasks|...|20261202174638;20261209000000;InProgress;;;;|...` (pinned: `...;InProgress;;;;1|...`)
* Lines saved by older versions have fewer sub-values (5 before v12.4.9.2, 7 before v12.4.9.3): the missing values are empty
* No pipe escaping in field 39: "\|" and ";" are refused in the category, and the other values never contain them
* A time of `000000` means "no time": for a due date, it means the end of the due day (`235959`)
* Dates are AutoHotkey date-time stamps compared as strings with `A_Now`
* Task properties are changed only in the Add, Edit and Copy favorite dialog boxes (not when moving a task), by the "Mark as done" and "Pin to Main menu" / "Unpin from Main menu" commands of the task menu and in the [Manage tasks](#manage-tasks-dialog-box) dialog box

## Statuses
| Status | Set | Label | Menu icon |
|---|---|---|---|
| `Upcoming` | automatic: start date not reached | Upcoming | `iconTaskStatusUpcoming` |
| `InProgress` | automatic: start date reached (or empty) and due date not passed (or empty) | In progress | `iconTaskStatusInprogress` |
| `Overdue` | automatic: due date passed | Overdue | `iconTaskStatusOverdue` |
| `Done` | manual (Task Options tab or "Mark as done" command) | Done | `iconTaskStatusDone` |
| `Abandoned` | manual (Task Options tab) | Abandoned | `iconTaskStatusAbandoned` |

* `Done` and `Abandoned` are "completed" statuses; the other statuses are automatic
* Labels: `GetTaskStatusLabel(strStatus)` returns the language string `DialogTaskStatus` + status (like `DialogTaskStatusInProgress`)

### UpdateTaskStatus(strStatus, strStartDate, strDueDate)
Returns the status according to the current date-time:
1. `Done` or `Abandoned`: unchanged
2. `Overdue` if there is a due date and `A_Now` is after it (after `YYYYMMDD235959` if the due time is `000000`)
3. `Upcoming` if there is a start date and `A_Now` is before it
4. else `InProgress` (also when both dates are empty)

The status is updated:
* when the favorites are loaded (`Container.Item.__New()`)
* each time the menu is built (`Container.BuildMenu()`), for tasks that are not disabled, before checking if a completed task is hidden
* when saving the task in the Add, Edit or Copy dialog box

## Task Options tab
Tab `DialogAddFavoriteTabsTask` ("Task Options") of the Add, Edit and Copy favorite dialog boxes, right after the Menu Options tab (`GuiFavoriteTabTaskOptions`):
* **Start date** and **Due date**: a date and a time DateTime control for each, with a checkbox to leave the value empty (help text `DialogTaskDatesHelp`: "Uncheck a date or a time to leave it empty.")
  * `GetTaskDateTimeChooseOption(strDateTime, blnTimeControl)`: returns `ChooseNone` (unchecked) if the date is empty or, for the time control, if the time is `000000`
  * `GetTaskDateTimeFromControls(strDate, strTime)`: returns the date-time from the controls, empty without date, time `000000` without time (a time without a date is ignored)
  * When saving, the due date cannot be before the start date (`DialogTaskDueBeforeStart`), comparing a due time `000000` as `235959`
* **Status**: radio buttons
  * Automatic: label `DialogTaskStatusAutomatic` ("Automatic, according to dates (currently: ~1~)"), showing the status computed from the dates in the controls, refreshed when the dates change (`TaskDatesChanged`)
  * Done
  * Abandoned
* **End date**: read-only, formatted by `GetTaskEndDateLabel()` (long date and time), or "(set when the task is Done or Abandoned)" if empty; updated when the status changes (`TaskStatusChanged`) with `GetTaskEndDate(strStatus, strCurrentEndDate)`:
  * Done or Abandoned: keep the current end date (for example from Done to Abandoned), else now
  * Automatic: empty
* **Category**: ComboBox listing the existing categories (`GetTaskCategoriesList()`: categories of all tasks in all containers except Search results, without duplicates, sorted, case insensitive); a new category can be typed
* **Mark as done**: checkbox `DialogTaskMarkDone` ("Add "✓ Mark as done" to the task menu"), checked by default, saved in `blnTaskNoMarkDone` (opposite value)
* **Launch all items**: checkbox `DialogTaskLaunchAll` ("Add "Launch all items" to the task menu"), saved in `blnTaskLaunchAll`
* **Pin**: checkbox `DialogTaskPinned` ("Pin this task at the top of the Main menu"), saved in `blnTaskPinned`
* The "Edit this task" command of the task menu and the Edit button of the Manage tasks dialog box open the Edit dialog box on this tab (flag `g_blnEditTaskOptionsTab`, reset after showing the dialog box and in `GuiAddFavoriteCleanup`)
* The Menu Options tab of a task shows the menu icons size but no icon selection (see [Task container](#task-container))

## Task menu
At the bottom of a task submenu, after a separator, QAP adds (`Container.AddCustomizeThisMenu()`):

| Menu item | Language string | Label | Condition |
|---|---|---|---|
| Customize the items in this task | `MenuTaskMenuEditTaskItems` | `CustomizeThisMenuFromGeneratedItem` | if the option "Add Customize this menu" (`[Global] AddCustomizeThisMenu`) is on, followed by a separator |
| Launch all items | `MenuLaunchAllItems` | `TaskMenuLaunchAll` | if `blnTaskLaunchAll` is on; disabled if the task is empty |
| ✓ Mark as done | `MenuTaskMenuMarkAsDone` | `TaskMenuMarkDone` | unless `blnTaskNoMarkDone` is on |
| Edit this task | `MenuTaskMenuEditThisTask` | `TaskMenuEditTask` | always |
| Pin to Main menu / Unpin from Main menu | `MenuTaskMenuPin` / `MenuTaskMenuUnpin` | `TaskMenuPin` | always (label according to `blnTaskPinned`) |

* These generated items refuse the Alternative menu features, and are refused while the Manage tasks dialog box is open (`GeneratedMenuItemAlternativeRefused()`, message `DialogTasksManageOpen`)
* `TaskMenuLaunchAll`: launches all the task items as for a group (`LaunchAllTaskItems(oTaskItem)`, calling `Container.Item.OpenGroup()`)
* `TaskMenuMarkDone` and `TaskMenuPin`:
  * ask to save unsaved changes in the Customize window first
  * refuse if the task is in a read-only Shared menu (`DialogTaskMarkDoneReadOnly` or `DialogTaskReadOnly`), except Pin for tasks in collaborative or centralized Shared menus (see [Pinned tasks in Shared menus](#pinned-tasks-in-shared-menus))
  * if the task is in a Shared menu, reserve it (`ExternalMenuAvailableForLock(true)`, refused if reserved by another user) and flag it to be saved (`blnNeedSave`); get the task item again, in case the Shared menu was reloaded because it was modified by another user (not for Pin in collaborative or centralized Shared menus)
  * Mark as done: asks confirmation (`DialogTaskMarkDonePrompt`), then sets the status to `Done` and the end date (now, if none)
  * Pin or Unpin: toggles `blnTaskPinned`
  * then save the favorites, reload them and rebuild the menus (`GuiSaveAndDoNothing`), and refresh the Customize window if it is open
* `TaskMenuEditTask`: opens the Customize window on the task menu, then the Edit favorite dialog box for the task on the Task Options tab (`GuiEditMenuFromGui`)
* In the Customize window, the "Edit this..." item of the sort menus is named "Edit this task" when the displayed container is a task

## Task name in menus
`Container.TaskNameWithDates(strName, aaFavoriteTask)` adds the task dates to the menu item name. Arrows: → (U+1F872) before a start date, ← (U+1F870) after a due date, ⇔ (U+21D4) between the two dates. Completed tasks (Done or Abandoned) have no arrows.

Default (`[Global] TasksAddBothDates=0`): one date, the start date for upcoming tasks and the due date for the other tasks.

| Task | Menu item |
|---|---|
| not Upcoming, with a due date | `name - due ←` |
| Upcoming (or no due date), with a start date | `name - start →` |
| no date | `name` |

With `[Global] TasksAddBothDates=1`:

| Task | Menu item | Done or Abandoned |
|---|---|---|
| both dates | `name → start ⇔ due ←` | `name - start ⇔ due` |
| start date only | `name → start` | `name - start` |
| due date only | `name - due ←` | `name - due` |
| no date | `name` | `name` |

* `Container.FormatTaskDateTime(strDateTime, blnForList := false)` formats each date (for `blnForList`, see [Manage tasks](#list-columns)):
  * empty if the date is empty or if the option `TasksAddDate` is off (time requires date)
  * date format: `[Global] TasksDateFormat`
  * time added if `[Global] TasksAddTime` is on, with the format `[Global] TasksTimeFormat`; a time `000000` is displayed as 00:00 (or according to the custom format)
* Shortcut and hotstring reminders are added after the dates (see [Hotkeys](Object-Model---Hotkeys))

## Completed tasks
* If the option `TasksHideCompleted` is on (default), `Container.GetMenuItemDisplay()` skips the Done and Abandoned tasks when building the menu; their shortcuts and hotstrings are not enabled
* A separator following only hidden completed tasks is also skipped (avoid consecutive separators)
* In the Customize window, the type of hidden completed tasks is displayed between parentheses, as for disabled favorites (`Container.Item.GetItemTypeLabelForList()`)
* Quick Launch also skips hidden completed tasks and their items, as well as disabled favorites (`Container.LoadSearchResult()` with `blnMenuRulesOnly`, since v12.4.9.3); the Customize search still finds them
* `Container.Item.IsCompletedTaskHidden()`: true if the item is a Done or Abandoned task and the option `TasksHideCompleted` is on

## Pinned tasks
Tasks with `blnTaskPinned` are shown at the top of the Main menu, followed by a separator, in addition to their place in their parent menu (`Container.AddPinnedTasks()`, called by `BuildMenu()` for the Main menu):
* `Container.CollectPinnedTasks(saPinnedTasks)` collects the pinned tasks of all menus (recursive), in the order of the menus tree, with the same display rules as `BuildMenu()` (`GetMenuItemDisplay()`): disabled items, hidden completed tasks and items of adaptive menus whose conditions are not met are skipped
* The menu item name is the task name with the prefix `g_strPinnedTaskPrefix` ("📌 "), the numeric shortcut (numeric shortcuts start with the pinned tasks), the dates and the shortcut and hotstring reminders; a suffix is added if needed to keep names unique
* The item attaches the task's own submenu (same menu as in its parent menu, so the task menu commands work unchanged), with the task status icon; it is disabled if the task is empty
* `g_intPinnedTasksHeaderItems`: number of items inserted at the top of the Main menu (pinned tasks and separator); `GetMenuHeaderItems(strMenuPath)` returns it for the Main menu (0 for other menus) and it is subtracted from `A_ThisMenuItemPos` before getting the favorite at a menu position
* `g_blnHasPinnedTasks`: true if at least one task was pinned when loading favorites, or pinned since; avoids scanning the menus when no task is pinned (reset by `AddPinnedTasks()` if no pinned task is found)

### Pinned tasks in Shared menus
Since v12.4.9.3, in collaborative (`MenuType=2`) or centralized (`MenuType=3`) Shared menus, pinned tasks are specific to each user: the pinned state is saved in the user's settings file instead of the Shared menu settings file (in personal Shared menus, `MenuType=1`, and in the user's own menus, it is saved in field 39).
* `Container.AA.intMenuExternalType`: type of the Shared menu, read from `[Global] MenuType` of its settings file when the Shared menu is loaded (1 if empty), and updated when the type is changed in the Edit Favorite dialog box (since v12.4.9.4, see [Containers](Object-Model---Containers))
* `TaskPinnedLocalKey(oTask)`: returns the key of a task in a collaborative or centralized Shared menu, `settings file path|task path in the Shared menu` (for example `C:\Shared\Team.ini| > Projects > My task`), or empty for other tasks
* `[TasksPinned]` section of the user's settings file: one key per pinned task, in values `Pinned1`, `Pinned2`, etc. (numbered values because task names may contain `=`); see [Settings File](Settings-File)
* Loading: `TasksPinnedLocalLoad()` reads the section in `g_aaTasksPinnedLocal` before loading the favorites (`LoadFavoritesFromIni`); when a task is loaded (`Container.Item.__New()`), `blnTaskPinned` is set from `g_aaTasksPinnedLocal` and sub-value 7 of field 39 is ignored
* Saving: sub-value 7 is saved empty in the Shared menu settings file; after saving the favorites (`GuiSaveAndDoNothing`), `TasksPinnedLocalSave()` updates `g_aaTasksPinnedLocal` with the pinned state of the loaded tasks (`TasksPinnedLocalUpdate()`, recursive) and rewrites the section only if it changed; keys of tasks in Shared menus not loaded (unavailable) are kept
* Pinning or unpinning these tasks (task menu command, Task Options checkbox or Manage tasks button) does not reserve the Shared menu and is allowed in read-only Shared menus
* Limit: if a task is renamed or moved in the Shared menu, its key changes and it must be pinned again (the old key stays in the section, without effect)
* Changing the Shared menu type (since v12.4.9.4): from Personal to Collaborative/Centralized, the pinned state of the loaded tasks is copied to `[TasksPinned]` at the next save (`TasksPinnedLocalUpdate()`) and sub-value 7 in the Shared menu settings file is then ignored; from Collaborative/Centralized to Personal, the pinned state is kept only if the Shared menu settings file is saved (sub-value 7), else tasks must be pinned again

## Manage tasks dialog box
Global view of the tasks in all menus, opened from the Customize window "Tools" menu (`GuiTasksManage`) or with the QAP feature `{Tasks}` (`GuiTasksManageFromQAPFeature`, see [QAP Features](Object-Model---QAP-Features)). Modal dialog box (Gui 2, owned by the Customize window), resizable.

* Changes are made to the menus objects and saved (or cancelled) in the Customize window, as in the Manage hotkeys or Manage icons dialog boxes (`EnableSaveAndCancel`); for tasks in Shared menus, the menu is reserved and flagged to be saved (`TasksManageCanChange()`, calling `ReserveExternalMenuOfItem()`); if the Shared menu was modified by another user since it was loaded, it is reloaded when reserved: the change is cancelled (message `OopsErrorIniFileModified`), the loop on the selected tasks stops (`g_blnManageTasksMenuReloaded`) and the list is reloaded with the new objects
* `g_blnManageTasksOpen`: true while the dialog box is open; the generated task menu commands and the Alternative menu are refused (message `DialogTasksManageOpen`)
* Tasks are collected with `Container.CollectTasks(saTasks)` (recursive, in the menus order) in `g_saManageTasks`; their status is updated with `UpdateTaskStatus()` when the list is loaded

### Filters and sort order
* **Status**: Active (all except Done and Abandoned, default), one status or All
* **Category**: All (default), no category or one category (`GetTaskCategoriesList()`)
* **Search**: text included in the task name
* **Sort by**: Due date (default), Start date, End date, Status, Task name, Category or Menu order (`DialogTasksManageSortByList`)
  * the list is sorted with the keys returned by `TaskSortKey(oTask, intSortBy, intMenuOrder, blnDesc)`: dates are sorted on their `YYYYMMDDHH24MISS` values (not on the displayed dates), status in the order of `g_strTaskStatusCodes` then by due date, category then by due date; tasks without date (or without category) are at the end; ties are sorted by name, then by menu order
  * selecting the same choice again reverses the order (`g_intManageTasksSortBy`, `g_blnManageTasksSortDesc`); the reverse order keeps the tasks without date or category at the end; the current choice is followed by ▲ or ▼ (`TasksManageSortByList()`)
  * the column headers are not clickable (`NoSortHdr`)

### List columns
Status (with status icon), Task Name, Category, Start, Due, End, Menu (path of the parent menu), 📌 (pinned), Items (number of items, excluding separators, column breaks and text separators, `TaskItemsCount()`) and a hidden column with the index of the task in `g_saManageTasks`. Dates are formatted with `Container.FormatTaskDateTime(strDateTime, true)` (date format of the tasks options; time added only if it is not `000000`, regardless of the options to add date and time to menus).

### Buttons
Multiple selection is allowed; buttons are enabled according to the selected tasks (`TasksManageButtonsUpdate`):

| Button | Language string | Label | Enabled if |
|---|---|---|---|
| Edit | `DialogTasksManageButtonEdit` | `TasksManageEdit` | one task selected (also double-click): closes the dialog box, shows the task menu in the Customize window and edits the task on the Task Options tab |
| Items | `DialogTasksManageButtonItems` | `TasksManageItems` | one task selected: closes the dialog box and shows the task menu in the Customize window |
| Done | `DialogTasksManageButtonDone` | `TasksManageMarkDone` | at least one active task, none in a read-only Shared menu; asks confirmation |
| Pin / Unpin | `DialogTasksManageButtonPin` / `DialogTasksManageButtonUnpin` | `TasksManagePin` | all selected tasks have the same pinned state, none in a read-only Shared menu (except collaborative or centralized Shared menus, see [Pinned tasks in Shared menus](#pinned-tasks-in-shared-menus)) |
| Launch all | `DialogTasksManageButtonLaunchAll` | `TasksManageLaunchAll` | one task with items (`LaunchAllTaskItems()`) |
| Show menu | `DialogTasksManageButtonShowMenu` | `TasksManageShowMenu` | one task with items: shows a copy of the task menu in the "Container In Gui" menu (`LoadContainerInGuiCopy()`, which stores the source menu path in `.strSourceMenuPath`) at the position set in Options, Popup menu; the dialog box stays open; since v12.4.9.4, a QAP feature of this menu opening the Customize window (like "Add Favorite - ...") opens the task menu itself, not its copy (see `GuiShow`) |
| Remove | `DialogTasksManageButtonRemove` | `TasksManageRemove` | at least one task, none in a read-only Shared menu; removes the tasks and all their items after confirmation |
| Close | `GuiClose` | `GuiTasksManageClose` | always |

* Context menu: when one task is selected, a right-click in the list (or the Apps key) shows the menu `menuTasksManageContext` (`2GuiContextMenu` calls `TasksManageContextMenu`, the menu is rebuilt each time) with the commands of the buttons (except Close), calling the same labels:
  * Edit this task (default item, as double-click), Customize the items in this task, Launch all items, Show menu, ✓ Mark as done, Pin to Main menu / Unpin from Main menu and Remove
  * names from the task menu language strings (`MenuTaskMenuEditThisTask`, `MenuTaskMenuEditTaskItems`, `MenuLaunchAllItems`, `MenuTaskMenuMarkAsDone`, `MenuTaskMenuPin` / `MenuTaskMenuUnpin`), and from the buttons for Show menu and Remove
  * each item is enabled or disabled as its button
* Read-only status of Shared menus is cached while the dialog box is open (`TaskIsInReadOnlyMenu()`, `g_aaManageTasksReadOnlyByFile`)
* Removed task menus are kept in `g_aaManageTasksRemovedContainers` (skip tasks in a removed task menu, `TasksManageIsInRemovedContainer()`); when closing (`TasksManageAfterClose`), if the menu displayed in the Customize window was removed, its parent menu is displayed

## Options
In the `[Global]` section of the settings file (Options, Menu Appearance tab, "Tasks options"; see [Settings File](Settings-File)):

| Value name | Default | Options label | Content |
|---|---|---|---|
| TasksHideCompleted | 1 | Hide completed tasks in menus | 1 hide Done and Abandoned tasks in menus |
| TasksAddDate | 1 | Add date to menu labels | 1 add the date(s) to the task menu item |
| TasksDateFormat | ShortDate | Date format in menus | `ShortDate` or `LongDate` (locale formats) or a custom `FormatTime` format (dropdown codes `g_strTasksDateFormatCodes` "ShortDate\|LongDate\|Custom") |
| TasksAddTime | 0 | Add time to menu labels | 1 add the time after the date (requires TasksAddDate) |
| TasksTimeFormat | Time | Time format in menus | `Time` (locale short time) or a custom `FormatTime` format (dropdown codes `g_strTasksTimeFormatCodes` "Default\|Custom") |
| TasksAddBothDates | 0 | Add start and due dates to menu labels | 1 add both dates (see [Task name in menus](#task-name-in-menus)) |
| TasksDefaultMenuBuilt | 0 | (internal) | 1 when the default "My Tasks" menu was added |

* Empty or `0` (older beta versions) date or time formats are read as `ShortDate` and `Time`
* `GetTasksFormatIndex(strValue, strCodes, strDefaultCode)` returns the dropdown index of a format; a value not in the codes selects "Custom"

## Default "My Tasks" menu
At first launch, or at startup if `[Global] TasksDefaultMenuBuilt` is not 1 (upgrade from a version without tasks), QAP adds at the end of the main menu (`AddToIniTasksDefaultMenu` and `AddToIniTasksDefaultMenuFirstLaunch`) the menu "My Tasks" (`MenuMyTasksMenu`, with an instance number if the name exists) containing:
* the QAP feature `{Add Favorite - Task}` and a separator
* the example task "Discover QAP Tasks" (`MenuMyTasksExampleName`), starting now and due in 7 days (time `000000`), containing:
  * a Text separator inviting to add the favorites needed for the task (`MenuMyTasksExampleIntro`)
  * the URL "What are QAP Tasks?" (https://www.quickaccesspopup.com/what-are-tasks/)
  * a Text separator inviting to select "✓ Mark as done" when done (`MenuMyTasksExampleText`)

Then it writes `TasksDefaultMenuBuilt=1`.

## Functions
| Function | Purpose |
|---|---|
| `UpdateTaskStatus(strStatus, strStartDate, strDueDate)` | status according to the current date-time |
| `GetTaskStatusLabel(strStatus)` | localized status label |
| `GetTaskDateTimeFromControls(strDate, strTime)` | date-time from the dialog box controls |
| `GetTaskDateTimeChooseOption(strDateTime, blnTimeControl)` | init option of a date or time control |
| `GetTaskCategoriesList()` | sorted list of existing categories |
| `GetTaskEndDate(strStatus, strCurrentEndDate)` | end date according to the status |
| `GetTaskEndDateLabel(strEndDate)` | end date for display in the dialog box |
| `GetTasksFormatIndex(strValue, strCodes, strDefaultCode)` | dropdown index of a date or time format in Options |
| `Container.TaskNameWithDates(strName, aaFavoriteTask)` | menu item name with dates |
| `Container.FormatTaskDateTime(strDateTime, blnForList := false)` | date (and time) formatted for menus or for the Manage tasks list |
| `LaunchAllTaskItems(oTaskItem)` | launch all items of a task as for a group |
| `GetMenuHeaderItems(strMenuPath)` | number of pinned tasks items (and separator) at the top of the Main menu |
| `Container.AddPinnedTasks(blnMenuShortcutAlreadyInserted)` | add the pinned tasks at the top of the Main menu |
| `Container.CollectPinnedTasks(saPinnedTasks)` | collect the pinned tasks to display (recursive) |
| `Container.CollectTasks(saTasks)` | collect all tasks for Manage tasks (recursive) |
| `TasksManageGetSelected()` | tasks selected in the Manage tasks list |
| `TaskSortKey(oTask, intSortBy, intMenuOrder, blnDesc)` | sort key of a task in Manage tasks |
| `TasksManageSortByList(intSortBy, blnDesc)` | "Sort by" dropdown list with the sort order arrow |
| `TaskItemsCount(oTask)` | number of items in a task |
| `TaskIsInReadOnlyMenu(oTask)` | true if the task is in a read-only Shared menu |
| `TasksManageCanChange(oTask)` | reserve the Shared menu of a task before changing it (sets `g_blnManageTasksMenuReloaded` if the Shared menu was reloaded) |
| `ReserveExternalMenuOfItem(oItem, varOwner, ByRef blnReloaded)` | reserve the Shared menu of an item before changing it in a Manage dialog box (Tasks, Icons, Shortcuts/Hotstrings); returns false if refused or if the Shared menu was reloaded |
| `Container.Item.IsCompletedTaskHidden()` | true if the item is a completed task hidden in menus |
| `TaskPinnedLocalKey(oTask)` | key of a task in a collaborative or centralized Shared menu for the `[TasksPinned]` section, or empty |
| `TasksPinnedLocalLoad()` | load the `[TasksPinned]` section in `g_aaTasksPinnedLocal` |
| `TasksPinnedLocalSave()` | update `g_aaTasksPinnedLocal` and save the `[TasksPinned]` section if changed |
| `TasksPinnedLocalUpdate(oContainer)` | update `g_aaTasksPinnedLocal` with the pinned state of the loaded tasks (recursive) |
| `TasksPinnedLocalList()` | keys in `g_aaTasksPinnedLocal`, one per line |
| `TasksManageIsInRemovedContainer(oTask)` | true if the task is in a task menu removed in Manage tasks |
