## Introduction

**Evaluator** provides a list of algorithms for [**CollectiveQueryPlan**](Collective-Query-Plan) to evaluate groupers. 
A grouper is a node resolving the computation of a set of nodes in the collective query plan.
It is the mechanism in our framework to utilize shared computation and execute them efficiently and jointly.
While [**CollectiveQueryPlan**](Collective-Query-Plan) focuses on handling the massive graph structure and the complicated dependencies between spreadsheet formulae to form groupers,
**Evaluator** focuses on abstracted problems of how to evaluate a set of primitives of the same type most efficiently without worrying about their dependencies and relationships.

## Description

### Notation Map
Below is a map between a list of concepts(they are classes or important functions) we will introduce and their location in the system.
* **AddSheetPage** ([`src/components/AddSheetPage`][AddSheetPage])
* **App** ([`src/components/App`][App])
* **Cell** ([`src/components/Cell`][Cell])
* **ContextMenu** ([`src/components/ContextMenu`][ContextMenu])
* **DSPage** ([`src/components/DSPage`][DSPage])
* **FormPopup** ([`src/components/FormPopup`][FormPopup])
* **FieldWithError** ([`src/components/FormPopup/FieldWithError`][FieldWithError])
* **forms** ([`src/components/FormPopup/forms`][forms])
* **AddCredentialsForm** ([`src/components/FormPopup/forms/AddCredentialsForm`][AddCredentialsForm])
* **AddDataSpreadForm** ([`src/components/FormPopup/forms/AddDataSpreadForm`][AddDataSpreadForm])
* **AddSheetForm** ([`src/components/FormPopup/forms/AddSheetForm`][AddSheetForm])
* **InsertDataColumnForm** ([`src/components/FormPopup/forms/InsertDataColumnForm`][InsertDataColumnForm])
* **InsertDerivedColumnForm** ([`src/components/FormPopup/forms/InsertDerivedColumnForm`][InsertDerivedColumnForm])
* **SortRangeForm** ([`src/components/FormPopup/forms/SortRangeForm`][SortRangeForm])
* **FormulaBar** ([`src/components/FormulaBar`][FormulaBar])
* **HoverDropdown** ([`src/components/HoverDropdown`][HoverDropdown])
* **LoginPage** ([`src/components/LoginPage`][LoginPage])
* **NotificationManager** ([`src/components/NotificationManager`][NotificationManager])
* **OpenDataSpreadPage** ([`src/components/OpenDataSpreadPage`][OpenDataSpreadPage])
* **SqlGrid** ([`src/components/SqlGrid`][SqlGrid])
* **StyleBar** ([`src/components/StyleBar`][StyleBar])
* **TabBar** ([`src/components/TabBar`][TabBar])
* **ToolBar** ([`src/components/ToolBar`][ToolBar])


### Concepts and Detailed Description


[**AddSheetPage**][AddSheetPage] contains the specifications for the page for adding new sheet.
It is a wrapper and the major logic is located in the [**AddSheetForm**][AddSheetForm] under [**FormPopup**][FormPopup].

[**App**][App] contains the specifications for the home page component for the frontend page.

[**Cell**][Cell] contains the specifications for the cell component of the spreadsheet view.

[**ContextMenu**][ContextMenu] contains the specifications for the right click menu in the spreadsheet view.

[**DSPage**][DSPage] contains the specifications for a stale component that will be removed later.

[**FieldWithError**][FieldWithError] contains the specifications for the component including a field and a potential error message. 
For example, if you type an illegal sheet name on the add sheet page, you will see an error formed by [**FieldWithError**][FieldWithError].

[**forms**][forms] contains the detailed specifications for all the pop forms in the front end.

[**FormulaBar**][FormulaBar] contains the specifications for the formula bar in the spreadsheet view

[**HoverDropdown**][HoverDropdown] contains the specifications for all the drop-down menu from the top menu in the spreadsheet view

[**LoginPage**][LoginPage] contains the specifications for the login page.

[**NotificationManager**][NotificationManager] contains the specifications for all the error message poped in the front end.

[**OpenDataSpreadPage**][OpenDataSpreadPage] contains the specifications for the page for open DataSpread.
It is a wrapper and the major logic is located in the OpenDataSpreadForm under [**FormPopup**][FormPopup].

[**SqlGrid**][SqlGrid] contains the specifications for the container of the collection of cells.

[**StyleBar**][StyleBar] contains the specifications for the style bar in the spreadsheet view.

[**TabBar**][TabBar] contains the specifications for the bottom bar including sheets and add sheets in the spreadsheet view.

[**ToolBar**][ToolBar] contains the specifications for the very top menu bar in the spreadsheet view.

### File List

* [`src/components/AddSheetPage`][AddSheetPage]
* [`src/components/App`][App]
* [`src/components/Cell`][Cell]
* [`src/components/ContextMenu`][ContextMenu]
* [`src/components/DSPage`][DSPage]
* [`src/components/FormPopup`][FormPopup]
* [`src/components/FormPopup/FieldWithError`][FieldWithError]
* [`src/components/FormPopup/forms`][forms]
* [`src/components/FormPopup/forms/AddCredentialsForm`][AddCredentialsForm]
* [`src/components/FormPopup/forms/AddDataSpreadForm`][AddDataSpreadForm]
* [`src/components/FormPopup/forms/AddSheetForm`][AddSheetForm]
* [`src/components/FormPopup/forms/InsertDataColumnForm`][InsertDataColumnForm]
* [`src/components/FormPopup/forms/InsertDerivedColumnForm`][InsertDerivedColumnForm]
* [`src/components/FormPopup/forms/SortRangeForm`][SortRangeForm]
* [`src/components/FormulaBar`][FormulaBar]
* [`src/components/HoverDropdown`][HoverDropdown]
* [`src/components/LoginPage`][LoginPage]
* [`src/components/NotificationManager`][NotificationManager]
* [`src/components/OpenDataSpreadPage`][OpenDataSpreadPage]
* [`src/components/SqlGrid`][SqlGrid]
* [`src/components/StyleBar`][StyleBar]
* [`src/components/TabBar`][TabBar]
* [`src/components/ToolBar`][ToolBar]



### Dependencies


[AddSheetPage]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/AddSheetPage
[App]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/App
[Cell]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/Cell
[ContextMenu]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/ContextMenu
[DSPage]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/DSPage
[FormPopup]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/FormPopup
[FieldWithError]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/FormPopup/FieldWithError
[forms]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/FormPopup/forms
[AddCredentialsForm]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/FormPopup/forms/AddCredentialsForm
[AddDataSpreadForm]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/FormPopup/forms/AddDataSpreadForm
[AddSheetForm]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/FormPopup/forms/AddSheetForm
[InsertDataColumnForm]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/FormPopup/forms/InsertDataColumnForm
[InsertDerivedColumnForm]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/FormPopup/forms/InsertDerivedColumnForm
[SortRangeForm]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/FormPopup/forms/SortRangeForm
[FormulaBar]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/FormulaBar
[HoverDropdown]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/HoverDropdown
[LoginPage]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/LoginPage
[NotificationManager]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/NotificationManager
[OpenDataSpreadPage]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/OpenDataSpreadPage
[SqlGrid]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/SqlGrid
[StyleBar]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/StyleBar
[TabBar]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/TabBar
[ToolBar]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/ToolBar
