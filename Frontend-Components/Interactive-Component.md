## Introduction

The [**Interactive Component**](Interactive-Component) is the component that interacts with users directly.
Every element we can see on the website is a sub-component from [**Interactive Component**](Interactive-Component).
It is located in the `component` folder of the front-end repo with the specification for all the interactive elements in our front-end pages.

## Description

### Notation Map
Below is a map between a list of concepts we will introduce and their location in the system.
* **AddSheetPage** ([`src/components/AddSheetPage`][AddSheetPage])
* **App** ([`src/components/App`][App])
* **Cell** ([`src/components/Cell`][Cell])
* **ContextMenu** ([`src/components/ContextMenu`][ContextMenu])
* **DSPage** ([`src/components/DSPage`][DSPage])
* **FieldWithError** ([`src/components/FormPopup/FieldWithError`][FieldWithError])
* **forms** ([`src/components/FormPopup/forms`][forms])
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
 [**Interactive Component**](Interactive-Component) consists of a set of relatively independent sub-components.
 Each sub-component corresponds to a folder in the front end consist of two files `index.js` and `SubComponentName.css/scss`.
`index.js` defines how this component reacts to each interaction from users.
`SubComponentName.css/scss` describes how HTML elements are displayed on the screen.
Below is a walk-through of the functionality in each sub-component.

[**App**][App] contains the specifications for the home page component for the frontend page.

![](./Images/app.png)

A screenshot of the **App** component is shown above. The **App** is the blue part on the left half of the image, and its corresponding components are on the right half.

[**Cell**][Cell] contains the specifications for the cell component of the spreadsheet view.

![](./Images/cell.png)

A screenshot of the **Cell** component is shown above. The **Cell** is the blue part on the left half of the image and each cell in the spreadsheet are a cell component.

[**ContextMenu**][ContextMenu] contains the specifications for the right-click menu in the spreadsheet view.

![](./Images/contextmenu.png)

A screenshot of the **ContextMenu** component is shown above. The **ContextMenu** is the blue part on the left half of the image, and its corresponding components are on the right half.

[**DSPage**][DSPage] contains the specifications for a stale component that will be removed later.

[**FieldWithError**][FieldWithError] contains the specifications for the component including a field and a potential error message. 
For example, if you type an illegal sheet name on the add sheet page, you will see an error formed by [**FieldWithError**][FieldWithError].

![](./Images/fieldwitherror.png)

A screenshot of the **FieldWithError** component is shown above. The **FieldWithError** is the blue part on the left half of the image, and its corresponding components are on the right half.

[**forms**][forms] contains the detailed specifications for all the pop forms in the front end.

![](./Images/forms.png)

A screenshot of the **forms** component is shown above. The **forms** is the blue part on the left half of the image, and its corresponding components are on the right half.

[**FormulaBar**][FormulaBar] contains the specifications for the formula bar in the spreadsheet view

![](./Images/formulabar.png)

A screenshot of the **FormulaBar** component is shown above. The **FormulaBar** is the blue part on the top-left corner of the image, and its corresponding components are on the right half.

[**HoverDropdown**][HoverDropdown] contains the specifications for all the drop-down menu from the top menu in the spreadsheet view

![](./Images/hoverdropdown.png)

A screenshot of the **HoverDropdown** component is shown above. The **HoverDropdown** is the blue part on the top-left corner of the image, and its corresponding components are on the right half.

[**LoginPage**][LoginPage] contains the specifications for the login page.

![](./Images/loginpage.png)

A screenshot of the **LoginPage** component is shown above. The **LoginPage** is the blue part on the left half of the image, and its corresponding components are on the right half.

[**NotificationManager**][NotificationManager] contains the specifications for all the error messages popped in the front end.

![](./Images/notification.png)

A screenshot of the **NotificationManager** component is shown above. The **NotificationManager** is the blue part on the left half of the image, and its corresponding components are on the right half.

[**OpenDataSpreadPage**][OpenDataSpreadPage] contains the specifications for the page for open DataSpread.

![](./Images/opendataspreadpage.png)

A screenshot of the **OpenDataSpreadPage** component is shown above. The **OpenDataSpreadPage** is the blue part on the left half of the image, and its corresponding components are on the right half.

It is a wrapper and the major logic is located in the OpenDataSpreadForm under [**FormPopup**][FormPopup].

![](./Images/formpopup.png)

[**AddSheetPage**][AddSheetPage] contains the specifications for the page for adding new sheet.
It is a wrapper and the major logic is located in the [**AddSheetForm**][AddSheetForm] under [**FormPopup**][FormPopup].

[**SqlGrid**][SqlGrid] contains the specifications for the container of the collection of cells.

![](./Images/sqlgrid.png)

[**StyleBar**][StyleBar] contains the specifications for the style bar in the spreadsheet view.

![](./Images/stylebar.png)

A screenshot of the **StyleBar** component is shown above. The **StyleBar** is the blue part on the top of the image, and its corresponding components are on the right half.

[**TabBar**][TabBar] contains the specifications for the bottom bar including sheets and add sheets in the spreadsheet view.

![](./Images/tabbar.png)

A screenshot of the **TabBar** component is shown above. The **TabBar** is the blue part at the bottom of the image, and its corresponding components are on the right half.

[**ToolBar**][ToolBar] contains the specifications for the very top menu bar in the spreadsheet view.

![](./Images/toolbar.png)

A screenshot of the **ToolBar** component is shown above. The **ToolBar** is the blue part on the top of the image, and its corresponding components are on the right half.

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
[**Interactive Component**](Interactive-Component) communicates with our back-end through [**API**](API).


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
