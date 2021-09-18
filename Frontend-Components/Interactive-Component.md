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


[**AddSheetPage**][AddSheetPage] is the
 		page for adding new sheet.
 		it is a wrapper and the major logic is located in the addsheetform under FormPopup.

[**App**][App] is the
		home page components for the frontend page

[**Cell**][Cell] is the
		the cell component the datapread view

[**ContextMenu**][ContextMenu] is the
		the right click menu in the dataspread view

[**DSPage**][DSPage] is the
		stale component

[**FormPopup**][FormPopup] is the
		all the pop forms in the front end
	
[**FieldWithError**][FieldWithError] is the
			A component including a field and an potential error message.
			e.g. sheet name in the add sheet page.
	
[**forms**][forms] is the
			A children component of the pop up with a container of multiple fields including a submit button.
		
[**AddCredentialsForm**][AddCredentialsForm] is the
		
[**AddDataSpreadForm**][AddDataSpreadForm] is the
		
[**AddSheetForm**][AddSheetForm] is the
		
[**InsertDataColumnForm**][InsertDataColumnForm] is the
		
[**InsertDerivedColumnForm**][InsertDerivedColumnForm] is the
		
[**SortRangeForm**][SortRangeForm] is the
			Outdated components

[**FormulaBar**][FormulaBar] is the
		the formula bar in the dataspread view

[**HoverDropdown**][HoverDropdown] is the
		all the drop down manu from the top menu in the dataspread view

[**LoginPage**][LoginPage] is the
		the login page

[**NotificationManager**][NotificationManager] is the
		responsible for managing the error message poped in the front end

[**OpenDataSpreadPage**][OpenDataSpreadPage] is the
 		page for Open DataSpread Page.
 		it is a wrapper and the major logic is located in the OpenDataSpreadForm under FormPopup.

[**SqlGrid**][SqlGrid] is the
		The container of the collection of cells

[**StyleBar**][StyleBar] is the
		the style bar in the dataspread view

[**TabBar**][TabBar] is the
		the bottom bar including sheets and add sheet in the dataspread view

[**ToolBar**][ToolBar] is the
		the very top menu bar in the dataspread view


[**app**][app] is the
		read the url of the page and show the related component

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
