# Object Model - Tasks

(updated for QAP v12.4.9 — see `UpdateTaskStatus()`, `Container.TaskNameWithDates()` and `GuiFavoriteTabTaskOptions` in `QuickAccessPopup.ahk`)

A task is a container (like a menu) grouping the favorites (folders, documents, applications, URLs, etc.) needed to do a piece of work, with task properties: start date, due date, status, category and end date. The task menu item shows a status icon and the task dates, and its submenu ends with commands to mark the task as done or to edit it. User documentation: https://www.quickaccesspopup.com/what-are-tasks/

## Task container
* Favorite type `Task` (see [Favorites](Object-Model---Favorites)), container type `Task` (`Container.AA.strMenuType`, see [Containers](Object-Model---Containers))
* Like a menu, a task can contain any type of favorite and submenus (including other tasks); it cannot be added to a group
* Like menus, tasks support the container properties: auto sort (field 11), menu icons size (field 5), adaptive menu (field 8), reopen after launching item (field 37) and notes (field 40)
* A task has no custom icon: in menus, its icon is always the icon of its status (see [Statuses](#statuses))
* A task with no item is displayed disabled (grayed) in the menu
* Removing a task removes all its items (prompt `DialogFavoriteRemoveTaskPrompt`)

## Task properties
Saved in field 39 of the task favorite line, sub-values separated by ";" in a fixed order (future values will be added at the end):

`start date;due date;status;category;end date`

| # | Item property | Content |
|---|---|---|
| 1 | `strTaskStartDate` | start date-time `YYYYMMDDHH24MISS`, empty if none |
| 2 | `strTaskDueDate` | due date-time `YYYYMMDDHH24MISS`, empty if none |
| 3 | `strTaskStatus` | `Upcoming`, `InProgress`, `Overdue`, `Done` or `Abandoned` (empty when created by QAP, then computed) |
| 4 | `strTaskCategory` | free text, cannot contain "\|" or ";" (refused with the message `DialogTaskCategoryNoSeparator`) |
| 5 | `strTaskEndDate` | end date-time `YYYYMMDDHH24MISS`, set when the task is Done or Abandoned, else empty |

* Example: `Task|Discover QAP Tasks|> My Tasks > Discover QAP Tasks|...|20261202174638;20261209000000;InProgress;;|...`
* No pipe escaping in field 39: "\|" and ";" are refused in the category, and the other values never contain them
* A time of `000000` means "no time": for a due date, it means the end of the due day (`235959`)
* Dates are AutoHotkey date-time stamps compared as strings with `A_Now`
* Task properties are changed only in the Add, Edit and Copy favorite dialog boxes (not when moving a task) and by the "Mark as done" command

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
* The Menu Options tab of a task shows the menu icons size but no icon selection (see [Task container](#task-container))

## Task menu
At the bottom of a task submenu, after a separator, QAP adds (`Container.AddCustomizeThisMenu()`):

| Menu item | Language string | Label | Condition |
|---|---|---|---|
| Customize the items in this task | `MenuTaskMenuEditTaskItems` | `CustomizeThisMenuFromGeneratedItem` | if the option "Add Customize this menu" (`[Global] AddCustomizeThisMenu`) is on, followed by a separator |
| ✓ Mark as done | `MenuTaskMenuMarkAsDone` | `TaskMenuMarkDone` | always |
| Edit this task | `MenuTaskMenuEditThisTask` | `TaskMenuEditTask` | always |

* These generated items refuse the Alternative menu features (`GeneratedMenuItemAlternativeRefused()`)
* `TaskMenuMarkDone`:
  * asks to save unsaved changes in the Customize window first
  * refuses if the task is in a read-only Shared menu (`DialogTaskMarkDoneReadOnly`)
  * sets the status to `Done` and the end date (now, if none), saves the favorites, reloads them and rebuilds the menus (`GuiSaveAndDoNothing`), and refreshes the Customize window if it is open
* `TaskMenuEditTask`: opens the Customize window on the task menu, then the Edit favorite dialog box for the task (`GuiEditMenuFromGui`)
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

* `Container.FormatTaskDateTime(strDateTime)` formats each date:
  * empty if the date is empty or if the option `TasksAddDate` is off (time requires date)
  * date format: `[Global] TasksDateFormat`
  * time added if `[Global] TasksAddTime` is on, with the format `[Global] TasksTimeFormat`; a time `000000` is displayed as 00:00 (or according to the custom format)
* Shortcut and hotstring reminders are added after the dates (see [Hotkeys](Object-Model---Hotkeys))

## Completed tasks
* If the option `TasksHideCompleted` is on (default), `Container.GetMenuItemDisplay()` skips the Done and Abandoned tasks when building the menu; their shortcuts and hotstrings are not enabled
* A separator following only hidden completed tasks is also skipped (avoid consecutive separators)
* In the Customize window, the type of hidden completed tasks is displayed between parentheses, as for disabled favorites (`Container.Item.GetItemTypeLabelForList()`)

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
| `Container.FormatTaskDateTime(strDateTime)` | date (and time) formatted for menus |
